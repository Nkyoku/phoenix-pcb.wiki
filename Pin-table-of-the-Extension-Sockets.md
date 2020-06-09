# Extension Socket 1
| Pin Number | Signal Name | Type   | Description             | Connected to     |
|------------|-------------|--------|-------------------------|------------------|
| 1          | GND         | Power  | Ground                  | GND              |
| 2          | +3V3        | Power  | 3.3V Power Supply       | +3V3             |
| 3          | +5V         | Power  | 5V Power Supply         | +5V              |
| 4          | VBAT        | Power  | Battery Power Supply    | VBAT             |
| 5          | SPI_SCLK    | Output | SPI 0 Clock             | SO-DIMM Pin #91  |
| 6          | SPI_MOSI    | Output | SPI 0 MOSI              | SO-DIMM Pin #89  |
| 7          | ~SPI_CS0    | Output | SPI 0 Chip Select 0     | SO-DIMM Pin #95  |
| 8          | SPI_MISO    | Input  | SPI 0 MISO              | SO-DIMM Pin #93  |
| 9          | UART_TX     | Output | UART #0 Transmit        | SO-DIMM Pin #99  |
| 10         | ~SPI_CS1    | Output | SPI 0 Chip Select 1     | SO-DIMM Pin #97  |
| 11         | ~UART_RTS   | Output | UART #0 Request To Send | SO-DIMM Pin #103 |
| 12         | UART_RX     | Input  | UART #0 Receive         | SO-DIMM Pin #101 |
| 13         | GPIO01      | Bidir  | GPIO #01                | SO-DIMM Pin #118 |
| 14         | ~UART_CTS   | Input  | UART #0 Clear To Send   | SO-DIMM Pin #105 |
| 15         | GPIO02      | Bidir  | GPIO #02                | SO-DIMM Pin #124 |
| 16         | GPIO10      | Bidir  | GPIO #10                | SO-DIMM Pin #212 |
| 17         | I2C0_SDA    | Bidir  | I2C 0 Data              | SO-DIMM Pin #187 |
| 18         | ~MOD_SLEEP  | Output | Module Sleep            | SO-DIMM Pin #178 |
| 19         | I2C0_SCL    | Bidir  | I2C0 Clock              | SO-DIMM Pin #185 |
| 20         | GND         | Power  | Ground                  | GND              |

# Extension Socket 2
| Pin Number | Signal Name | Type   | Description                       | Connected to     |
|------------|-------------|--------|-----------------------------------|------------------|
| 1          | GND         | Power  | Ground                            | GND              |
| 2          | +1V8        | Power  | 1.8V Power Supply                 | +1V8             |
| 3          | I2S_FS      | Output | I2S Audio Port 0 LR Clock         | SO-DIMM Pin #197 |
| 4          | I2S_DOUT    | Output | I2S Audio Port 0 Data Out         | SO-DIMM Pin #193 |
| 5          | I2S_SCLK    | Output | I2S Audio Port 0 Clock            | SO-DIMM Pin #199 |
| 6          | I2S_DIN     | Input  | I2S Audio Port 0 Data In          | SO-DIMM Pin #195 |
| 7          | I2S_MCLK    | Output | GPIO #09 / I2S Audio Master Clock | SO-DIMM Pin #211 |
| 8          | I2C1_SDA    | Bidir  | I2C 1 Data                        | SO-DIMM Pin #191 |
| 9          | GPIO13_PWM  | Bidir  | GPIO #13 / PWM                    | SO-DIMM Pin #228 |
| 10         | I2C1_SCL    | Bidir  | I2C 1 Clock                       | SO-DIMM Pin #189 |
| 11         | GPIO07_PWM  | Bidir  | GPIO #07 / PWM                    | SO-DIMM Pin #206 |
| 12         | GND         | Power  | Ground                            | GND              |
