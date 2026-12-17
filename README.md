# STM32F103C8 Custom Bootloader with OTA Update

Custom bootloader for the STM32F103C8 (STM32CubeIDE, HAL). It runs first after
every reset, validates the application (magic number, size, CRC32), jumps to it,
and can replace it with a new image when the application requests an update.



## Features
-  Separate bootloader and application projects with a shared flash layout
- Jump from the bootloader to the application
-  Application validation with a magic number
-  CRC32 and size validation
-  OTA request flag set by the application (button trigger)
-  OTA image flashed by the bootloader with CRC check

## Flash memory layout (64 KB)
| Region | Start | End | Size |
|---|---|---|---|
| Bootloader | 0x08000000 | 0x08003FFF | 16 KB |
| Application header | 0x08004000 | 0x080043FF | 1 KB |
| Application | 0x08004400 | 0x0800FFFF | 47 KB |

Both projects use the same `flash_layout.h`, so keep the two copies identical.
Each linker script is limited to its own region, so the build fails on overflow.
The F103 erases flash in 1 KB pages, and every boundary above is page-aligned.

## Boot flow
```
Reset
  |
  v
Bootloader (0x08000000)
  |
  |-- OTA flag == 1 ?
  |     yes -> read OTA image header, check magic and size
  |         -> erase application area
  |         -> program image in chunks, running CRC32
  |         -> CRC ok?  no  -> stay in bootloader (red LED, slow blink)
  |                     yes -> write application header, clear OTA flag
  |
  |-- validate application: magic, reset handler, size, CRC32
  |     invalid -> stay in bootloader (red LED, fast blink)
  |     valid   -> JumpToApplication()
  v
Application: set VTOR, enable interrupts, run
```
Update request: button (PA8 interrupt) -> application sets the OTA flag in
the header page -> `NVIC_SystemReset()` -> bootloader sees the flag.

## Application header (0x08004000, 5 words)
| Offset | Field | Meaning |
|---|---|---|
| 0 | ota_flag | 1 = update requested, 0 = none |
| 4 | magic | Marks a valid application |
| 8 | size | Application size in bytes |
| 12 | crc | CRC32 of the application |
| 16 | version | Firmware version |

## OTA image format
16-byte metadata header (magic, size, CRC32, version) followed by the
application binary.

## Jump to application
The bootloader reads the stack pointer and reset handler from the first two
words of the application, checks the stack pointer points into RAM, disables
interrupts, stops SysTick, clears the NVIC, then loads MSP and branches in
one assembly block. The application sets `SCB->VTOR` to its own vector table
and re-enables interrupts.

## Hardware
| Item | Detail |
|---|---|
| Board | STM32F103C8T6 [custom KiCad board / Blue Pill] |
| OTA button | [PA8, external interrupt, internal pull-up] |
| Bootloader LED (red) | [PA4] |
| Application LED (green) | [PA1] |
| Logs | [USART1 via USB-UART adapter] |
| Programmer | [ST-Link] |

## Project structure
- `bootloader/`: bootloader CubeIDE project
- `application/`: test application CubeIDE project
- `tools/`: [CRC and image-building script, bin-to-C script, UART sender]
- `docs/`: memory map, serial logs, photos

## Build and flash
1. Build both projects in STM32CubeIDE with post-build binary output enabled.
2. Run `tools/[script]` on the application binary to get the CRC, size and `ota_image.bin`.
3. [Convert it to `ota_image.h` and add it to the bootloader project / or send it over UART.]
4. Flash the bootloader at 0x08000000 with STM32CubeProgrammer. Do not use full chip erase, or the application and header are erased.
5. Flash the first application as [ELF/HEX or BIN at 0x08004400], so it has the button code and a valid header.

## Test procedure
1. Reset the board. Serial log shows the bootloader message, then the application message, and the green LED blinks.
2. Press the button. The bootloader reports the OTA request and flashes the new image.
3. The new application starts: [new serial message, LED blink rate changes].
4. In STM32CubeProgrammer, the header shows the new version.
