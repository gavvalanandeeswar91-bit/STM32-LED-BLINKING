# STM32-LED-BLINKING
 # Bare-Metal STM32 Nucleo-C031C6 LED Blink  Zero-dependency C firmware blinking **PA5** via direct register access (no HAL/CMSIS), verified in Wokwi.  - **RCC_IOPENR (`0x40021034`)**: Enables GPIOA bus clock. - **GPIOA_MODER (`0x50000000`)**: Sets PA5 as push-pull output. - **GPIOA_BSRR (`0x50000018`)**: Executes atomic pin toggling.
