# TM4C123GH6PM Pinout Reference (EK-TM4C123GXL LaunchPad)

## Memory Map

| Component | Base Address | Size |
|-----------|--------------|------|
| Flash    | 0x00000000  | 256 KB (0x00040000) |
| SRAM     | 0x20000000  | 32 KB (0x00008000) |

## Clock Configuration

- **Maximum System Clock**: 80 MHz

## Peripheral Pin Multiplexing (GPIOPCTL)

### UART0 (GPIO Port A)

| GPIO Pin | Function | GPIOPCTL Mux | Mux Bits [n:m] |
|----------|----------|---------------|-----------------|
| PA0      | U0RX     | PMC0          | 1 ([3:0])       |
| PA1      | U0TX     | PMC1          | 1 ([7:4])       |

### I2C0 (GPIO Port B)

| GPIO Pin | Function | GPIOPCTL Mux | Mux Bits [n:m] | Notes |
|----------|----------|---------------|-----------------|-------|
| PB2      | I2C0SCL  | PMC2          | 3 ([11:8])      |      |
| PB3      | I2C0SDA  | PMC3          | 3 ([15:12])      | Open-drain (enable via GPIOODR) |

### On-Board RGB LED (GPIO Port F, Active-High)

| GPIO Pin | LED Color | GPIOPCTL Mux | Mux Bits [n:m] | Notes |
|----------|-----------|---------------|-----------------|-------|
| PF1      | Red       | PMC1          | 0 for GPIO      | Optional: M1PWM5=5, T0CCP1=7 |
| PF2      | Blue      | PMC2          | 0 for GPIO      | Optional: M1PWM6=5, T1CCP0=7 |
| PF3      | Green     | PMC3          | 0 for GPIO      | Optional: M1PWM7=5, T1CCP1=7 |
