UART 0 and 1 are 32-bit, 8250-style UARTs.

They have the same [quirks](https://elixir.bootlin.com/linux/latest/source/drivers/tty/serial/8250/8250_port.c#L2496) as newer Nuvoton UARTs, including a different forula for the baud rate divisor.

[Physical address](./Memory-map) | [IRQ](./Interrupts) | Description
---------------------------------|---------------------|----------------
 0xb8000000                      |           7         | UART 0
 0xb8000100                      |           8         | UART 1