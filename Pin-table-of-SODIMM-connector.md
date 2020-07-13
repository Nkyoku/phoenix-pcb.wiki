# Table of the odd pins
| Pin Number | Signal Name     | Type     | Description                                                   | Connected to                     |
|------------|-----------------|----------|---------------------------------------------------------------|----------------------------------|
| 1          | GND             | Power    |                                                               |                                  |
| 3          | CSI1_D0_N       | Input    | MIPI CSI 1 Data 0-                                            |                                  |
| 5          | CSI1_D0_P       | Input    | MIPI CSI 1 Data 0+                                            |                                  |
| 7          | GND             | Power    |                                                               |                                  |
| 9          | RSVD            | Reserved | (MIPI CSI 1 Clock-)<sup><a href="#note1">[1]</a></sup>        |                                  |
| 11         | RSVD            | Reserved | (MIPI CSI 1 Clock+)<sup><a href="#note1">[1]</a></sup>        |                                  |
| 13         | GND             | Power    |                                                               |                                  |
| 15         | CSI1_D1_N       | Input    | MIPI CSI 1 Data 1-                                            |                                  |
| 17         | CSI1_D1_P       | Input    | MIPI CSI 1 Data 1+                                            |                                  |
| 19         | GND             | Power    |                                                               |                                  |
| 21         | CSI3_D0_N       | Input    | MIPI CSI 3 Data 0-                                            |                                  |
| 23         | CSI3_D0_P       | Input    | MIPI CSI 3 Data 0+                                            |                                  |
| 25         | GND             | Power    |                                                               |                                  |
| 27         | CSI3_CLK_N      | Input    | MIPI CSI 3 Clock-                                             |                                  |
| 29         | CSI3_CLK_P      | Input    | MIPI CSI 3 Clock+                                             |                                  |
| 31         | GND             | Power    |                                                               |                                  |
| 33         | CSI3_D1_N       | Input    | MIPI CSI 3 Data 1-                                            |                                  |
| 35         | CSI3_D1_P       | Input    | MIPI CSI 3 Data 1+                                            |                                  |
| 37         | GND             | Power    |                                                               |                                  |
| 39         | DP0_TXD0_N      | Output   | DisplayPort 0 Data Lane 0-                                    | USB-C 2 DP ML0-                  |
| 41         | DP0_TXD0_P      | Output   | DisplayPort 0 Data Lane 0+                                    | USB-C 2 DP ML0-                  |
| 43         | GND             | Power    |                                                               |                                  |
| 45         | DP0_TXD1_N      | Output   | DisplayPort 0 Data Lane 1-                                    | USB-C 2 DP ML1-                  |
| 47         | DP0_TXD1_P      | Output   | DisplayPort 0 Data Lane 1+                                    | USB-C 2 DP ML1+                  |
| 49         | GND             | Power    |                                                               |                                  |
| 51         | DP0_TXD2_N      | Output   | DisplayPort 0 Data Lane 2-                                    | USB-C 2 DP ML2-                  |
| 53         | DP0_TXD2_P      | Output   | DisplayPort 0 Data Lane 2+                                    | USB-C 2 DP ML2+                  |
| 55         | GND             | Power    |                                                               |                                  |
| 57         | DP0_TXD3_N      | Output   | DisplayPort 0 Data Lane 3-                                    | USB-C 2 DP ML3-                  |
| 59         | DP0_TXD3_P      | Output   | DisplayPort 0 Data Lane 3+                                    | USB-C 2 DP ML3+                  |
| 61         | GND             | Power    |                                                               |                                  |
| 63         | DP1_TXD0_N      | Output   | DisplayPort 1 Data Lane 0-                                    |                                  |
| 65         | DP1_TXD0_P      | Output   | DisplayPort 1 Data Lane 0+                                    |                                  |
| 67         | GND             | Power    |                                                               |                                  |
| 69         | DP1_TXD1_N      | Output   | DisplayPort 1 Data Lane 1-                                    |                                  |
| 71         | DP1_TXD1_P      | Output   | DisplayPort 1 Data Lane 1+                                    |                                  |
| 73         | GND             | Power    |                                                               |                                  |
| 75         | DP1_TXD2_N      | Output   | DisplayPort 1 Data Lane 2-                                    |                                  |
| 77         | DP1_TXD2_P      | Output   | DisplayPort 1 Data Lane 2+                                    |                                  |
| 79         | GND             | Power    |                                                               |                                  |
| 81         | DP1_TXD3_N      | Output   | DisplayPort 1 Data Lane 3-                                    |                                  |
| 83         | DP1_TXD3_P      | Output   | DisplayPort 1 Data Lane 3+                                    |                                  |
| 85         | GND             | Power    |                                                               |                                  |
| 87         | GPIO00/USB_VBUS | Bidir    | GPIO #00                                                      | USB-C 1 VBUS Detect              |
| 89         | SPI0_MOSI       | Bidir    | SPI 0 MOSI                                                    | Extension 1 Pin #6               |
| 91         | SPI0_SCK        | Bidir    | SPI 0 Clock                                                   | Extension 1 Pin #5               |
| 93         | SPI0_MISO       | Bidir    | SPI 0 MISO                                                    | Extension 1 Pin #8               |
| 95         | ~SPI0_CS0       | Bidir    | SPI 0 Chip Select 0                                           | Extension 1 Pin #7               |
| 97         | ~SPI0_CS1       | Bidir    | SPI 0 Chip Select 1                                           | Extension 1 Pin #10              |
| 99         | UART0_TXD       | Output   | UART #0 Transmit                                              | Extension 1 Pin #9               |
| 101        | UART0_RXD       | Input    | UART #0 Receive                                               | Extension 1 Pin #12              |
| 103        | ~UART0_RTS      | Output   | UART #0 Request To Send                                       |                                  |
| 105        | ~UART0_CTS      | Input    | UART #0 Clear To Send                                         |                                  |
| 107        | GND             | Power    |                                                               |                                  |
| 109        | USB0_D_N        | Bidir    | USB 2.0 Port 0 D-                                             | USB-C 1 D-                       |
| 111        | USB0_D_P        | Bidir    | USB 2.0 Port 0 D+                                             | USB-C 1 D+                       |
| 113        | GND             | Power    |                                                               |                                  |
| 115        | USB1_D_N        | Bidir    | USB 2.0 Port 1 D-                                             | USB-C 2 D-                       |
| 117        | USB1_D_P        | Bidir    | USB 2.0 Port 1 D+                                             | USB-C 2 D+                       |
| 119        | GND             | Power    |                                                               |                                  |
| 121        | USB2_D_N        | Bidir    | USB 2.0 Port 2 D-                                             | M.2 USB D-                       |
| 123        | USB2_D_P        | Bidir    | USB 2.0 Port 2 D+                                             | M.2 USB D+                       |
| 125        | GND             | Power    |                                                               |                                  |
| 127        | GPIO04          | Bidir    | GPIO #04                                                      | Power LED                        |
| 129        | GND             | Power    |                                                               |                                  |
| 131        | PCIE0_RX0_N     | Input    | PCIe #0 Receive 0-                                            | M.2 PCIe RX0-                    |
| 133        | PCIE0_RX0_P     | Input    | PCIe #0 Receive 0+                                            | M.2 PCIe RX0+                    |
| 135        | GND             | Power    |                                                               |                                  |
| 137        | PCIE0_RX1_N     | Input    | PCIe #0 Receive 1-                                            |                                  |
| 139        | PCIE0_RX1_P     | Input    | PCIe #0 Receive 1+                                            |                                  |
| 141        | GND             | Power    |                                                               |                                  |
| 143        | RSVD            | Reserved | (CAN Receive)<sup><a href="#note1">[1]</a></sup>              |                                  |
| 145        | RSVD            | Reserved | (CAN Transmit)<sup><a href="#note1">[1]</a></sup>             |                                  |
| 147        | GND             | Power    |                                                               |                                  |
| 149        | PCIE0_RX2_N     | Input    | PCIe #0 Receive 2-                                            |                                  |
| 151        | PCIE0_RX2_P     | Input    | PCIe #0 Receive 2+                                            |                                  |
| 153        | GND             | Power    |                                                               |                                  |
| 155        | PCIE0_RX3_N     | Input    | PCIe #0 Receive 3-                                            |                                  |
| 157        | PCIE0_RX3_P     | Input    | PCIe #0 Receive 3+                                            |                                  |
| 159        | GND             | Power    |                                                               |                                  |
| 161        | USBSS_RX_N      | Input    | USB SS Receive-                                               | USB-C 2 RX-                      |
| 163        | USBSS_RX_P      | Input    | USB SS Receive+                                               | USB-C 2 RX+                      |
| 165        | GND             | Power    |                                                               |                                  |
| 167        | RSVD            | Reserved | (PCIe #1 Receive 0-)<sup><a href="#note1">[1]</a></sup>       |                                  |
| 169        | RSVD            | Reserved | (PCIe #1 Receive 0+)<sup><a href="#note1">[1]</a></sup>       |                                  |
| 171        | GND             | Power    |                                                               |                                  |
| 173        | RSVD            | Reserved | (PCIe #1 Reference Clock-)<sup><a href="#note1">[1]</a></sup> |                                  |
| 175        | RSVD            | Reserved | (PCIe #1 Reference Clock+)<sup><a href="#note1">[1]</a></sup> |                                  |
| 177        | GND             | Power    |                                                               |                                  |
| 179        | ~PCIE_WAKE      | Input    | PCIe Wake                                                     | M.2 PEWAKE0                      |
| 181        | ~PCIE0_RST      | Bidir    | PCIe #0 Reset                                                 | M.2 PERST0                       |
| 183        | RSVD            | Reserved | (PCIe #1 Reset)<sup><a href="#note1">[1]</a></sup>            |                                  |
| 185        | I2C0_SCL        | Bidir    | I2C 0 Clock                                                   | Extension 1 Pin #19              |
| 187        | I2C0_SDA        | Bidir    | I2C 0 Data                                                    | Extension 1 Pin #17              |
| 189        | I2C1_SCL        | Bidir    | I2C 1 Clock                                                   | ADC 3 SCL<br>Extension 2 Pin #10 |
| 191        | I2C1_SDA        | Bidir    | I2C 1 Data                                                    | ADC 3 SDA<br>Extension 2 Pin #8  |
| 193        | I2S0_DOUT       | Output   | I2S Audio Port 0 Data Out                                     | Extension 2 Pin #4               |
| 195        | I2S0_DIN        | Input    | I2S Audio Port 0 Data In                                      | Extension 2 Pin #6               |
| 197        | I2S0_FS         | Bidir    | I2S Audio Port 0 LR Clock                                     | Extension 2 Pin #3               |
| 199        | I2S0_SCLK       | Bidir    | I2C Audio Port 0 Clock                                        | Extension 2 Pin #5               |
| 201        | GND             | Power    |                                                               |                                  |
| 203        | UART1_TXD       | Output   | UART #1 Transmit                                              | FPGA Pin #N2                     |
| 205        | UART1_RXD       | Input    | UART #1 Receive                                               | FPGA Pin #N1                     |
| 207        | ~UART1_RTS      | Output   | UART #1 Request To Send                                       |                                  |
| 209        | ~UART1_CTS      | Input    | UART #1 Clear To Send                                         |                                  |
| 211        | GPIO09/AUD_MCLK | Bidir    | GPIO #09                                                      | Extension 2 Pin #7               |
| 213        | CAM_I2C_SCL     | Bidir    | Camera I2C Clock                                              | Camera 0/1 SCL                   |
| 215        | CAM_I2C_SDA     | Bidir    | Camera I2C Data                                               | Camera 0/1 SDA                   |
| 217        | GND             | Power    |                                                               |                                  |
| 219        | SDMMC_DAT0      | Bidir    | SDIO Data 0                                                   |                                  |
| 221        | SDMMC_DAT1      | Bidir    | SDIO Data 1                                                   |                                  |
| 223        | SDMMC_DAT2      | Bidir    | SDIO Data 2                                                   |                                  |
| 225        | SDMMC_DAT3      | Bidir    | SDIO Data 3                                                   |                                  |
| 227        | SDMMC_CMD       | Bidir    | SDIO Command                                                  |                                  |
| 229        | SDMMC_CLK       | Output   | SDIO Clock                                                    |                                  |
| 231        | GND             | Power    |                                                               |                                  |
| 233        | ~SHUTDOWN_REQ   | Output   | Shutdown from Module                                          | GreenPAK Pin #17                 |
| 235        | PMIC_BBAT       | Bidir    | Battery Backup Power                                          |                                  |
| 237        | POWER_EN        | Input    | Power ON/OFF                                                  | GreenPAK Pin #18                 |
| 239        | ~SYS_RESET      | Bidir    | Module Reset                                                  | GreenPAK Pin #15                 |
| 241        | GND             | Power    |                                                               |                                  |
| 243        | GND             | Power    |                                                               |                                  |
| 245        | GND             | Power    |                                                               |                                  |
| 247        | GND             | Power    |                                                               |                                  |
| 249        | GND             | Power    |                                                               |                                  |
| 251        | VDD_IN          | Power    |                                                               | 5V                               |
| 253        | VDD_IN          | Power    |                                                               | 5V                               |
| 255        | VDD_IN          | Power    |                                                               | 5V                               |
| 257        | VDD_IN          | Power    |                                                               | 5V                               |
| 259        | VDD_IN          | Power    |                                                               | 5V                               |

# Table of the even pins
| Pin Number | Signal Name      | Type     | Description                                                | Connected to                        |
|------------|------------------|----------|------------------------------------------------------------|-------------------------------------|
| 2          | GND              | Power    |                                                            |                                     |
| 4          | CSI0_D0_N        | Input    | MIPI CSI 0 Data 0-                                         | Camera 0 Data 0-                    |
| 6          | CSI0_D0_P        | Input    | MIPI CSI 0 Data 0+                                         | Camera 0 Data 0+                    |
| 8          | GND              | Power    |                                                            |                                     |
| 10         | CSI0_CLK_N       | Input    | MIPI CSI 0 Clock-                                          | Camera 0 Clock-                     |
| 12         | CSI0_CLK_P       | Input    | MIPI CSI 0 Clock+                                          | Camera 0 Clock+                     |
| 14         | GND              | Power    |                                                            |                                     |
| 16         | CSI0_D1_N        | Input    | MIPI CSI 0 Data 1-                                         | Camera 0 Data 1-                    |
| 18         | CSI0_D1_P        | Input    | MIPI CSI 0 Data 1+                                         | Camera 0 Data 1+                    |
| 20         | GND              | Power    |                                                            |                                     |
| 22         | CSI2_D0_N        | Input    | MIPI CSI 2 Data 0-                                         | Camera 1 Data 0-                    |
| 24         | CSI2_D0_P        | Input    | MIPI CSI 2 Data 0+                                         | Camera 1 Data 0+                    |
| 26         | GND              | Power    |                                                            |                                     |
| 28         | CSI2_CLK_N       | Input    | MIPI CSI 2 Clock-                                          | Camera 1 Clock-                     |
| 30         | CSI2_CLK_P       | Input    | MIPI CSI 2 Clock+                                          | Camera 1 Clock+                     |
| 32         | GND              | Power    |                                                            |                                     |
| 34         | CSI2_D1_N        | Input    | MIPI CSI 2 Data 1-                                         | Camera 1 Data 1-                    |
| 36         | CSI2_D1_P        | Input    | MIPI CSI 2 Data 1+                                         | Camera 1 Data 1+                    |
| 38         | GND              | Power    |                                                            |                                     |
| 40         | CSI4_D2_N        | Input    | MIPI CSI4 Data 2-                                          |                                     |
| 42         | CSI4_D2_P        | Input    | MIPI CSI4 Data 2+                                          |                                     |
| 44         | GND              | Power    |                                                            |                                     |
| 46         | CSI4_D0_N        | Input    | MIPI CSI4 Data 0-                                          |                                     |
| 48         | CSI4_D0_P        | Input    | MIPI CSI4 Data 0+                                          |                                     |
| 50         | GND              | Power    |                                                            |                                     |
| 52         | CSI4_CLK_N       | Input    | MIPI CSI 4 Clock-                                          |                                     |
| 54         | CSI4_CLK_P       | Input    | MIPI CSI 4 Clock+                                          |                                     |
| 56         | GND              | Power    |                                                            |                                     |
| 58         | CSI4_D1_N        | Input    | MIPI CSI 4 Data 1-                                         |                                     |
| 60         | CSI4_D1_P        | Input    | MIPI CSI 4 Data 1+                                         |                                     |
| 62         | GND              | Power    |                                                            |                                     |
| 64         | CSI4_D3_N        | Input    | MIPI CSI 4 Data 3-                                         |                                     |
| 66         | CSI4_D3_P        | Input    | MIPI CSI 4 Data 3+                                         |                                     |
| 68         | GND              | Power    |                                                            |                                     |
| 70         | DSI_D0_N         | Bidir    | MIPI DSI Data 0-                                           |                                     |
| 72         | DSI_D0_P         | Bidir    | MIPI DSI Data 0+                                           |                                     |
| 74         | GND              | Power    |                                                            |                                     |
| 76         | DSI_CLK_N        | Output   | MIPI DSI Clock-                                            |                                     |
| 78         | DSI_CLK_P        | Output   | MIPI DSI Clock+                                            |                                     |
| 80         | GND              | Power    |                                                            |                                     |
| 82         | DSI_D1_N         | Output   | MIPI DSI Data 1-                                           |                                     |
| 84         | DSI_D1_P         | Output   | MIPI DSI Data 1+                                           |                                     |
| 86         | GND              | Power    |                                                            |                                     |
| 88         | DP0_HPD          | Input    | DisplayPort 0 Hot Plug Detect                              | USB-C 2 HPD                         |
| 90         | DP0_AUX_N        | Bidir    | DisplayPort 0 Auxiliary Channel-                           | USB-C 2 AUX-                        |
| 92         | DP0_AUX_P        | Bidir    | DisplayPort 0 Auxiliary Channel+                           | USB-C 2 AUX+                        |
| 94         | HDMI_CEC         | Bidir    | HDMI CEC                                                   |                                     |
| 96         | DP1_HPD          | Input    | DisplayPort 1 Hot Plug Detect                              |                                     |
| 98         | DP1_AUX_N        | Bidir    | DisplayPort 1 Auxiliary Channel-                           |                                     |
| 100        | DP1_AUX_P        | Bidir    | DisplayPort 1 Auxiliary Channel+                           |                                     |
| 102        | GND              | Power    |                                                            |                                     |
| 104        | SPI1_MOSI        | Bidir    | SPI #1 MOSI                                                | FPGA Pin #B1                        |
| 106        | SPI1_SCK         | Bidir    | SPI #1 Clock                                               | FPGA Pin #C2                        |
| 108        | SPI1_MISO        | Bidir    | SPI #1 MISO                                                | FPGA Pin #D1                        |
| 110        | ~SPI1_CS0        | Bidir    | SPI #1 Chip Select 0                                       | FPGA Pin #E1                        |
| 112        | ~SPI1_CS1        | Bidir    | SPI #1 Chip Select 1                                       |                                     |
| 114        | CAM0_PWDN        | Output   | Camera 0 Power-down                                        | Camera 0 Power-down                 |
| 116        | CAM0_MCLK        | Output   | Camera 0 Reference Clock                                   | Camera 0 Reference Clock            |
| 118        | GPIO01/CAM2_MCLK | Output   | GPIO #01                                                   | Extension 1 Pin #13                 |
| 120        | CAM1_PWDN        | Output   | Camera 1 Power-down                                        | Camera 1 Power-down                 |
| 122        | CAM1_MCLK        | Output   | Camera 1 Reference Clock                                   | Camera 1 Reference Clock            |
| 124        | GPIO02           | Bidir    | GPIO #02                                                   | Extension 1 Pin #15                 |
| 126        | GPIO03           | Bidir    | GPIO #03                                                   | M.2 W_DISABLE2                      |
| 128        | GPIO05           | Bidir    | GPIO #05                                                   | M.2 W_DISABLE1                      |
| 130        | GPIO06           | Bidir    | GPIO #06                                                   | Camera I2C Multiplexer              |
| 132        | GND              | Power    |                                                            |                                     |
| 134        | PCIE0_TX0_N      | Output   | PCIe #0 Transmit 0-                                        | M.2 PCIe TX0-                       |
| 136        | PCIE0_TX0_P      | Output   | PCIe #0 Transmit 0+                                        | M.2 PCIe TX0+                       |
| 138        | GND              | Power    |                                                            |                                     |
| 140        | PCIE0_TX1_N      | Output   | PCIe #0 Transmit 1-                                        |                                     |
| 142        | PCIE0_TX1_P      | Output   | PCIe #0 Transmit 1+                                        |                                     |
| 144        | GND              | Power    |                                                            |                                     |
| 146        | GND              | Power    |                                                            |                                     |
| 148        | PCIE0_TX2_N      | Output   | PCIe #0 Transmit 2-                                        |                                     |
| 150        | PCIE0_TX2_P      | Output   | PCIe #0 Transmit 2+                                        |                                     |
| 152        | GND              | Power    |                                                            |                                     |
| 154        | PCIE0_TX3_N      | Output   | PCIe #0 Transmit 3-                                        |                                     |
| 156        | PCIE0_TX3_P      | Output   | PCIe #0 Transmit 3+                                        |                                     |
| 158        | GND              | Power    |                                                            |                                     |
| 160        | PCIE0_CLK_N      | Output   | PCIe #0 Clock-                                             | M.2 REFCLK-                         |
| 162        | PCIE0_CLK_P      | Output   | PCIe #0 Clock+                                             | M.2 REFCLK+                         |
| 164        | GND              | Power    |                                                            |                                     |
| 166        | USBSS_TX_N       | Output   | USB SS Transmit-                                           | USB-C 2 TX-                         |
| 168        | USBSS_TX_P       | Output   | USB SS Transmit+                                           | USB-C 2 TX+                         |
| 170        | GND              | Power    |                                                            |                                     |
| 172        | RSVD             | Reserved | (PCIe #1 Transmit 0-)<sup><a href="#note1">[1]</a></sup>   |                                     |
| 174        | RSVD             | Reserved | (PCIe #1 Transmit 0+)<sup><a href="#note1">[1]</a></sup>   |                                     |
| 176        | GND              | Power    |                                                            |                                     |
| 178        | ~MOD_SLEEP       | Output   | Module Sleep                                               | FPGA Pin #J2<br>Extension 1 Pin #18 |
| 180        | ~PCIE0_CLKREQ    | Bidir    | PCIe #0 Clock Request                                      | M.2 CLKREQ0                         |
| 182        | RSVD             | Reserved | (PCIe #1 Clock Request)<sup><a href="#note1">[1]</a></sup> |                                     |
| 184        | GBE_MDI0_N       | Bidir    | GbE Transformer Data 0-                                    |                                     |
| 186        | GBE_MDI0_P       | Bidir    | GbE Transformer Data 0+                                    |                                     |
| 188        | GBE_LED_LINK     | Output   | Ethernet Link LED                                          |                                     |
| 190        | GBE_MDI1_N       | Bidir    | GbE Transformer Data 1-                                    |                                     |
| 192        | GBE_MDI1_P       | Bidir    | GbE Transformer Data 1+                                    |                                     |
| 194        | GBE_LED_ACT      | Output   | Ethernet Activity LED                                      |                                     |
| 196        | GBE_MDI2_N       | Bidir    | GbE Transformer Data 2-                                    |                                     |
| 198        | GBE_MDI2_P       | Bidir    | GbE Transformer Data 2+                                    |                                     |
| 200        | GND              | Power    |                                                            |                                     |
| 202        | GBE_MDI3_N       | Bidir    | GbE Transformer Data 3-                                    |                                     |
| 204        | GBE_MDI3_P       | Bidir    | GbE Transformer Data 3+                                    |                                     |
| 206        | GPIO07/PWM       | Bidir    | GPIO #07                                                   | Extension 2 Pin #11                 |
| 208        | GPIO08/SDMMC_CD  | Bidir    | GPIO #08                                                   |                                     |
| 210        | CLK_32K_OUT      | Output   | Sleep/Suspend Clock                                        | M.2 SUSCLK                          |
| 212        | GPIO10           | Bidir    | GPIO #10                                                   | Extension 1 Pin #16                 |
| 214        | ~FORCE_RECOVERY  | Input    | Force Recovery Strap Pin                                   | Recovery Button                     |
| 216        | GPIO11/CAM3_MCLK | Bidir    | GPIO #11                                                   | FPGA Pin #H5                        |
| 218        | GPIO12           | Bidir    | GPIO #12                                                   | FPGA Pin #K1                        |
| 220        | I2S1_DOUT        | Output   | I2S Audio Port 1 Data Out                                  |                                     |
| 222        | I2S1_DIN         | Input    | I2S Audio Port 1 Data In                                   |                                     |
| 224        | I2S1_FS          | Bidir    | I2S Audio Port 1 LR Clock                                  |                                     |
| 226        | I2S1_SCLK        | Bidir    | I2S Audio Port 1 Clock                                     |                                     |
| 228        | GPIO13/PWM       | Bidir    | GPIO #13                                                   | Extension 2 Pin #9                  |
| 230        | GPIO14/FAN_PWM   | Bidir    | GPIO #14                                                   |                                     |
| 232        | I2C2_SCL         | Bidir    | I2C 2 Clock                                                | EEPRO                               |
| 234        | I2C2_SDA         | Bidir    | I2C 2 Data                                                 | EEPROM                              |
| 236        | UART2_TXD        | Output   | UART #2 Transmit                                           |                                     |
| 238        | UART2_RXD        | Input    | UART #2 Receive                                            |                                     |
| 240        | SLEEP/~WAKE      | Input    | Sleep/Wake                                                 | Shutdown Button<br>GreenPAK Pin #14 |
| 242        | GND              | Power    |                                                            |                                     |
| 244        | GND              | Power    |                                                            |                                     |
| 246        | GND              | Power    |                                                            |                                     |
| 248        | GND              | Power    |                                                            |                                     |
| 250        | GND              | Power    |                                                            |                                     |
| 252        | VDD_IN           | Power    |                                                            | 5V                                  |
| 254        | VDD_IN           | Power    |                                                            | 5V                                  |
| 256        | VDD_IN           | Power    |                                                            | 5V                                  |
| 258        | VDD_IN           | Power    |                                                            | 5V                                  |
| 260        | VDD_IN           | Power    |                                                            | 5V                                  |

[1] : These pins only exist on Jetson Xavier NX module.<a name="note1"></a>  
