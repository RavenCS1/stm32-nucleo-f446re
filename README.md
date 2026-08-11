# STM32 Playground

Bare-metal and RTOS experiments on the **Nucleo-F446RE** (STM32F446RET6, ARM Cortex-M4).

## Projects

| Project | Description |
|---------|-------------|
| `nucleo-f446re-blink` | GPIO blinky — the "hello world" of embedded |
| `nucleo-f446re-hello` | UART serial output |
| `nucleo-f446re-adc-test` | ADC reading & conversion |
| `nucleo-f446re-timer-demo` | Hardware timer with UART logging |
| `nucleo-f446re-dma-uart-test` | DMA-driven UART transmission |
| `nucleo-f446re-freertos-blinky` | FreeRTOS task toggling an LED |

## Toolchain

- **IDE**: STM32CubeIDE
- **HAL**: STM32Cube HAL (generated via `.ioc` files)
- **Board**: [NUCLEO-F446RE](https://www.st.com/en/evaluation-tools/nucleo-f446re.html)

## Building

1. Open STM32CubeIDE
2. `File → Import → Existing Projects into Workspace`
3. Select any project directory
4. Build & flash

> **Note**: `Drivers/` are gitignored — open the `.ioc` file in STM32CubeMX and click "Generate Code" to regenerate them.

## License

MIT
