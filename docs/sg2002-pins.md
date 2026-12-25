# SG2002 QFN-88 pins

Pin numbers and names agree across four sources: the datasheet's pin drawing
(figure 2-3), the reference manual's pin table (signal pins only), Sophgo's
QFN-88 reference schematic, and the kernel's `pinctrl-sg2002.h` (65 pins). Compared by script,
2026-12-25.

- Functions and select values: Sophgo's `cv181x_pinlist_swconfig.h`. The
  reference schematic lists the same ones, apart from naming.
- Reset states: the reference schematic (`PD`/`PU` pull, `DRV` driven, `HIZ`).
- In JTAG names `CV_` is the Cortex-A53 and `CR_` is RISC-V; `2W`/`4W` is the
  number of wires.
- ADC inputs are not in the function list: `ADC1` is pin 59, `ADC2` is on pin
  60 (`USB_VBUS_DET`, as the Duo 256M uses it). The always-on domain has its
  own ADC on pins 49 (VIN1), 48 (VIN2) and 38 (VIN3).
- `IIC0_SCL`/`IIC0_SDA` have no I2C0 function for Linux on this package; the
  reference schematic says so.

| Pin | Name | Domain | At reset | Functions (mux select: name) |
| --- | --- | --- | --- | --- |
| 1 | `VSS18A_AUD` | VDD18A_AUD |  |  |
| 2 | `PAD_AUD_AINL_MIC` | VDD18A_AUD | HIZ | 3: `XGPIOC_23`, 4: `IIS1_BCLK`, 5: `IIS2_BCLK` |
| 3 | `PAD_AUD_AVREF` | VDD18A_AUD |  |  |
| 4 | `PAD_AUD_AOUTR` | VDD18A_AUD | HIZ | 3: `XGPIOC_24`, 4: `IIS1_DI`, 5: `IIS2_DO`, 6: `IIS1_DO` |
| 5 | `VDD18A_AUD` | VDD18A_AUD |  |  |
| 6 | `SD0_CLK` | VDDIO_SD0_EMMC | PD then DRV_LO+PD | 0: `SDIO0_CLK`, 1: `IIC1_SDA`, 2: `SPI0_SCK`, 3: `XGPIOA_7`, 5: `PWM_15`, 6: `EPHY_LNK_LED`, 7: `DBG_0` |
| 7 | `SD0_CMD` | VDDIO_SD0_EMMC | PD | 0: `SDIO0_CMD`, 1: `IIC1_SCL`, 2: `SPI0_SDO`, 3: `XGPIOA_8`, 5: `PWM_14`, 6: `EPHY_SPD_LED`, 7: `DBG_1` |
| 8 | `SD0_D0` | VDDIO_SD0_EMMC | PD | 0: `SDIO0_D_0`, 1: `CAM_MCLK1`, 2: `SPI0_SDI`, 3: `XGPIOA_9`, 4: `UART3_TX`, 5: `PWM_13`, 6: `WG0_D0`, 7: `DBG_2` |
| 9 | `VDDC` | core |  |  |
| 10 | `SD0_D1` | VDDIO_SD0_EMMC | PD | 0: `SDIO0_D_1`, 1: `IIC1_SDA`, 2: `AUX0`, 3: `XGPIOA_10`, 4: `UART1_TX`, 5: `PWM_12`, 6: `WG0_D1`, 7: `DBG_3` |
| 11 | `SD0_D2` | VDDIO_SD0_EMMC | PD | 0: `SDIO0_D_2`, 1: `IIC1_SCL`, 2: `AUX1`, 3: `XGPIOA_11`, 4: `UART1_RX`, 5: `PWM_11`, 6: `WG1_D0`, 7: `DBG_4` |
| 12 | `SD0_D3` | VDDIO_SD0_EMMC | PD | 0: `SDIO0_D_3`, 1: `CAM_MCLK0`, 2: `SPI0_CS_X`, 3: `XGPIOA_12`, 4: `UART3_RX`, 5: `PWM_10`, 6: `WG1_D1`, 7: `DBG_5` |
| 13 | `VDDIO_SD0_EMMC` | VDDIO_SD0_EMMC |  |  |
| 14 | `SD0_CD` | VDDIO_SD0_EMMC | PU | 0: `SDIO0_CD`, 3: `XGPIOA_13` |
| 15 | `SD0_PWR_EN` | VDDIO_SD0_EMMC | PD then DRV_HI/LO+PD | 0: `SDIO0_PWR_EN`, 3: `XGPIOA_14` |
| 16 | `VDDC` | core |  |  |
| 17 | `SPK_EN` | VDDIO_SD0_EMMC | PD | 3: `XGPIOA_15` |
| 18 | `UART0_TX` | VDDIO_SD0_EMMC | PU then DRV_HI+PU | 0: `UART0_TX`, 1: `CAM_MCLK1`, 2: `PWM_4`, 3: `XGPIOA_16`, 4: `UART1_TX`, 5: `AUX1`, 7: `DBG_6` |
| 19 | `UART0_RX` | VDDIO_SD0_EMMC | PU | 0: `UART0_RX`, 1: `CAM_MCLK0`, 2: `PWM_5`, 3: `XGPIOA_17`, 4: `UART1_RX`, 5: `AUX0`, 7: `DBG_7` |
| 20 | `EMMC_DAT2` | VDDIO_SD0_EMMC | PD then DRV_HI+PD | 0: `EMMC_DAT_2`, 1: `SPINOR_HOLD_X`, 2: `SPINAND_HOLD`, 3: `XGPIOA_26` |
| 21 | `EMMC_CLK` | VDDIO_SD0_EMMC | DRV_LO+PD | 0: `EMMC_CLK`, 1: `SPINOR_SCK`, 2: `SPINAND_CLK`, 3: `XGPIOA_22` |
| 22 | `EMMC_DAT0` | VDDIO_SD0_EMMC | PU | 0: `EMMC_DAT_0`, 1: `SPINOR_MOSI`, 2: `SPINAND_MOSI`, 3: `XGPIOA_25` |
| 23 | `EMMC_DAT3` | VDDIO_SD0_EMMC | PU then DRV_HI+PU | 0: `EMMC_DAT_3`, 1: `SPINOR_WP_X`, 2: `SPINAND_WP`, 3: `XGPIOA_27` |
| 24 | `EMMC_CMD` | VDDIO_SD0_EMMC | PU | 0: `EMMC_CMD`, 1: `SPINOR_MISO`, 2: `SPINAND_MISO`, 3: `XGPIOA_23` |
| 25 | `EMMC_DAT1` | VDDIO_SD0_EMMC | DRV_HI+PD | 0: `EMMC_DAT_1`, 1: `SPINOR_CS_X`, 2: `SPINAND_CS`, 3: `XGPIOA_24` |
| 26 | `JTAG_CPU_TMS` | VDDIO_SD0_EMMC | PD | 0: `CV_2WTMS_CR_4WTMS`, 1: `CAM_MCLK0`, 2: `PWM_7`, 3: `XGPIOA_19`, 4: `UART1_RTS`, 5: `AUX0`, 6: `UART1_TX`, 7: `VO_D_28` |
| 27 | `JTAG_CPU_TCK` | VDDIO_SD0_EMMC | PD | 0: `CV_2WTCK_CR_4WTCK`, 1: `CAM_MCLK1`, 2: `PWM_6`, 3: `XGPIOA_18`, 4: `UART1_CTS`, 5: `AUX1`, 6: `UART1_RX`, 7: `VO_D_29` |
| 28 | `IIC0_SCL` | VDDIO_SD0_EMMC | PU | 0: `CV_SCL0__CR_4WTDI`, 1: `UART1_TX`, 2: `UART2_TX`, 3: `XGPIOA_28`, 5: `WG0_D0`, 7: `DBG_10` |
| 29 | `IIC0_SDA` | VDDIO_SD0_EMMC | PU | 0: `CV_SDA0__CR_4WTDO`, 1: `UART1_RX`, 2: `UART2_RX`, 3: `XGPIOA_29`, 5: `WG0_D1`, 6: `WG1_D0`, 7: `DBG_11` |
| 30 | `AUX0` | VDDIO_SD0_EMMC | PD | 0: `AUX0`, 3: `XGPIOA_30`, 4: `IIS1_MCLK`, 5: `VO_D_31`, 6: `WG1_D1`, 7: `DBG_12` |
| 31 | `VDDQ_DRAM` | core |  |  |
| 32 | `VDDQ` | core |  |  |
| 33 | `VDDQ` | core |  |  |
| 34 | `VDDQ_DRAM` | core |  |  |
| 35 | `GPIO_ZQ` | VDDIO_RTC | PD | 3: `PWR_GPIO_24`, 4: `PWM_2` |
| 36 | `VDDIO_RTC` | VDDIO_RTC |  |  |
| 37 | `VDDC_RTC` | VDDIO_RTC |  |  |
| 38 | `PWR_VBAT_DET` | VDDIO_RTC | HIZ | 0: `PWR_VBAT_DET` |
| 39 | `PWR_RSTN` | VDDIO_RTC | PU | 0: `PWR_RSTN` |
| 40 | `PWR_SEQ1` | VDDIO_RTC | PD then DRV+PD | 0: `PWR_SEQ1`, 3: `PWR_GPIO_3` |
| 41 | `PWR_SEQ2` | VDDIO_RTC | PD then DRV+PD | 0: `PWR_SEQ2`, 3: `PWR_GPIO_4` |
| 42 | `PTEST` | VDDIO_RTC | PD | 0: `PWR_PTEST` |
| 43 | `PWR_WAKEUP0` | VDDIO_RTC | PD | 0: `PWR_WAKEUP0`, 1: `PWR_IR0`, 2: `PWR_UART0_TX`, 3: `PWR_GPIO_6`, 4: `UART1_TX`, 5: `IIC4_SCL`, 6: `EPHY_LNK_LED`, 7: `WG2_D0` |
| 44 | `PWR_BUTTON1` | VDDIO_RTC | PU | 0: `PWR_BUTTON1`, 3: `PWR_GPIO_8`, 4: `UART1_RX`, 5: `IIC4_SDA`, 6: `EPHY_SPD_LED`, 7: `WG2_D1` |
| 45 | `XTAL_XIN` | VDDIO_RTC |  | 0: `PWR_XTAL_CLKIN` |
| 46 | `XTAL_XOUT` | VDDIO_RTC |  |  |
| 47 | `PWR_GPIO0` | VDDIO_RTC | PD | 0: `PWR_GPIO_0`, 1: `UART2_TX`, 2: `PWR_UART0_RX`, 4: `PWM_8` |
| 48 | `PWR_GPIO1` | VDDIO_RTC | PD | 0: `PWR_GPIO_1`, 1: `UART2_RX`, 3: `EPHY_LNK_LED`, 4: `PWM_9`, 5: `PWR_IIC_SCL`, 6: `IIC2_SCL`, 7: `CV_4WTMS_CR_SDA0` |
| 49 | `PWR_GPIO2` | VDDIO_RTC | PD | 0: `PWR_GPIO_2`, 2: `PWR_SECTICK`, 3: `EPHY_SPD_LED`, 4: `PWM_10`, 5: `PWR_IIC_SDA`, 6: `IIC2_SDA`, 7: `CV_4WTCK_CR_2WTCK` |
| 50 | `VDDC` | core |  |  |
| 51 | `SD1_D3` | VDDIO_SD1 | DRV_HI+PD | 0: `PWR_SD1_D3_VO32`, 1: `SPI2_CS_X`, 2: `IIC1_SCL`, 3: `PWR_GPIO_18`, 4: `CAM_MCLK0`, 5: `UART3_CTS`, 6: `PWR_SPINOR1_CS_X`, 7: `PWM_4` |
| 52 | `SD1_D2` | VDDIO_SD1 | PD then DRV_HI+PD | 0: `PWR_SD1_D2_VO33`, 1: `IIC1_SCL`, 2: `UART2_TX`, 3: `PWR_GPIO_19`, 4: `CAM_MCLK0`, 5: `UART3_TX`, 6: `PWR_SPINOR1_HOLD_X`, 7: `PWM_5` |
| 53 | `SD1_D1` | VDDIO_SD1 | PD then DRV_HI+PD | 0: `PWR_SD1_D1_VO34`, 1: `IIC1_SDA`, 2: `UART2_RX`, 3: `PWR_GPIO_20`, 4: `CAM_MCLK1`, 5: `UART3_RX`, 6: `PWR_SPINOR1_WP_X`, 7: `PWM_6` |
| 54 | `SD1_D0` | VDDIO_SD1 | PD | 0: `PWR_SD1_D0_VO35`, 1: `SPI2_SDI`, 2: `IIC1_SDA`, 3: `PWR_GPIO_21`, 4: `CAM_MCLK1`, 5: `UART3_RTS`, 6: `PWR_SPINOR1_MISO`, 7: `PWM_7` |
| 55 | `SD1_CMD` | VDDIO_SD1 | PD | 0: `PWR_SD1_CMD_VO36`, 1: `SPI2_SDO`, 2: `IIC3_SCL`, 3: `PWR_GPIO_22`, 4: `CAM_VS0`, 5: `EPHY_LNK_LED`, 6: `PWR_SPINOR1_MOSI`, 7: `PWM_8` |
| 56 | `SD1_CLK` | VDDIO_SD1 | DRV_LO+PD | 0: `PWR_SD1_CLK_VO37`, 1: `SPI2_SCK`, 2: `IIC3_SDA`, 3: `PWR_GPIO_23`, 4: `CAM_HS0`, 5: `EPHY_SPD_LED`, 6: `PWR_SPINOR1_SCK`, 7: `PWM_9` |
| 57 | `VDDIO_SD1` | VDDIO_SD1 |  |  |
| 58 | `PWM0_BUCK` | USB/ETH (1.8 V) | HIZ | 0: `PWM_0`, 3: `XGPIOB_0` |
| 59 | `ADC1` | USB/ETH (1.8 V) | PD | 3: `XGPIOB_3`, 4: `KEY_COL2` |
| 60 | `USB_VBUS_DET` | USB/ETH (1.8 V) | HIZ | 0: `USB_VBUS_DET`, 3: `XGPIOB_6`, 4: `CAM_MCLK0`, 5: `CAM_MCLK1` |
| 61 | `VDDC` | core |  |  |
| 62 | `PAD_ETH_TXP` | USB/ETH (1.8 V) | HIZ | 1: `UART3_RX`, 2: `IIC1_SCL`, 3: `XGPIOB_25`, 4: `PWM_13`, 5: `CAM_MCLK0`, 6: `SPI1_SDO`, 7: `IIS2_LRCK` |
| 63 | `PAD_ETH_TXM` | USB/ETH (1.8 V) | HIZ | 1: `UART3_RTS`, 2: `IIC1_SDA`, 3: `XGPIOB_24`, 4: `PWM_12`, 5: `CAM_MCLK1`, 6: `SPI1_SDI`, 7: `IIS2_BCLK` |
| 64 | `PAD_ETH_RXP` | USB/ETH (1.8 V) | HIZ | 1: `UART3_TX`, 2: `CAM_MCLK1`, 3: `XGPIOB_27`, 4: `PWM_15`, 5: `CAM_HS0`, 6: `SPI1_SCK`, 7: `IIS2_DO` |
| 65 | `PAD_ETH_RXM` | USB/ETH (1.8 V) | HIZ | 1: `UART3_CTS`, 2: `CAM_MCLK0`, 3: `XGPIOB_26`, 4: `PWM_14`, 5: `CAM_VS0`, 6: `SPI1_CS_X`, 7: `IIS2_DI` |
| 66 | `VDD33A_ETH_USB` | USB/ETH (1.8 V) |  |  |
| 67 | `GPIO_RTX` | USB/ETH (1.8 V) | PD | 3: `XGPIOB_23`, 4: `PWM_1`, 5: `CAM_MCLK0` |
| 68 | `VDD18A_USB_PLL_ETH` | USB/ETH (1.8 V) |  |  |
| 69 | `USB_DP` | USB/ETH (1.8 V) |  |  |
| 70 | `USB_DM` | USB/ETH (1.8 V) |  |  |
| 71 | `VDDC` | core |  |  |
| 72 | `PAD_MIPIRX4N` | VDD18A_MIPI | PD | 0: `CV_4WTDI_CR_SCL0`, 1: `VI0_CLK`, 2: `VI1_D_13`, 3: `XGPIOC_2`, 4: `IIC1_SDA`, 5: `CAM_MCLK0`, 6: `KEY_ROW0`, 7: `MUX_SPI1_SCK` |
| 73 | `PAD_MIPIRX4P` | VDD18A_MIPI | PD | 0: `CV_4WTMS_CR_SDA0`, 1: `VI0_D_0`, 2: `VI1_D_14`, 3: `XGPIOC_3`, 4: `IIC1_SCL`, 5: `CAM_MCLK1`, 6: `KEY_ROW1`, 7: `MUX_SPI1_CS` |
| 74 | `PAD_MIPIRX3N` | VDD18A_MIPI | PD | 0: `CV_4WTDO_CR_2WTMS`, 1: `VI0_D_1`, 2: `VI1_D_15`, 3: `XGPIOC_4`, 4: `CAM_MCLK0`, 7: `MUX_SPI1_MISO` |
| 75 | `PAD_MIPIRX3P` | VDD18A_MIPI | PD | 0: `CV_4WTCK_CR_2WTCK`, 1: `VI0_D_2`, 2: `VI1_D_16`, 3: `XGPIOC_5`, 7: `MUX_SPI1_MOSI` |
| 76 | `PAD_MIPIRX2N` | VDD18A_MIPI | PD | 1: `VI0_D_3`, 2: `VO_D_10`, 3: `XGPIOC_6`, 4: `VI1_D_17`, 5: `IIC4_SCL`, 7: `DBG_6` |
| 77 | `PAD_MIPIRX2P` | VDD18A_MIPI | PD | 1: `VI0_D_4`, 2: `VO_D_9`, 3: `XGPIOC_7`, 4: `VI1_D_18`, 5: `IIC4_SDA`, 7: `DBG_7` |
| 78 | `PAD_MIPIRX1N` | VDD18A_MIPI | PD | 1: `VI0_D_5`, 2: `VO_D_8`, 3: `XGPIOC_8`, 6: `KEY_ROW3`, 7: `DBG_8` |
| 79 | `PAD_MIPIRX1P` | VDD18A_MIPI | PD | 1: `VI0_D_6`, 2: `VO_D_7`, 3: `XGPIOC_9`, 4: `IIC1_SDA`, 6: `KEY_ROW2`, 7: `DBG_9` |
| 80 | `PAD_MIPIRX0N` | VDD18A_MIPI | PD | 1: `VI0_D_7`, 2: `VO_D_6`, 3: `XGPIOC_10`, 4: `IIC1_SCL`, 5: `CAM_MCLK1`, 7: `DBG_10` |
| 81 | `PAD_MIPIRX0P` | VDD18A_MIPI | PD | 1: `VI0_D_8`, 2: `VO_D_5`, 3: `XGPIOC_11`, 4: `CAM_MCLK0`, 7: `DBG_11` |
| 82 | `VDD18A_MIPI` | VDD18A_MIPI |  |  |
| 83 | `PAD_MIPI_TXM2` | VDD18A_MIPI | PD | 0: `CV_4WTMS_CR_SDA0`, 1: `VI0_D_13`, 2: `VO_D_0`, 3: `XGPIOC_16`, 4: `IIC1_SDA`, 5: `PWM_8`, 6: `SPI0_SCK`, 7: `SD1_D2` |
| 84 | `PAD_MIPI_TXP2` | VDD18A_MIPI | PD | 0: `CV_4WTDI_CR_SCL0`, 1: `VI0_D_14`, 2: `VO_CLK0`, 3: `XGPIOC_17`, 4: `IIC1_SCL`, 5: `PWM_9`, 6: `SPI0_CS_X`, 7: `SD1_D3` |
| 85 | `PAD_MIPI_TXM1` | VDD18A_MIPI | PD | 0: `CV_4WTDO_CR_2WTMS`, 1: `VI0_D_11`, 2: `VO_D_2`, 3: `XGPIOC_14`, 4: `IIC2_SDA`, 5: `PWM_10`, 6: `SPI0_SDO`, 7: `DBG_14` |
| 86 | `PAD_MIPI_TXP1` | VDD18A_MIPI | PD | 0: `CV_4WTCK_CR_2WTCK`, 1: `VI0_D_12`, 2: `VO_D_1`, 3: `XGPIOC_15`, 4: `IIC2_SCL`, 5: `PWM_11`, 6: `SPI0_SDI`, 7: `DBG_15` |
| 87 | `PAD_MIPI_TXM0` | VDD18A_MIPI | PD | 1: `VI0_D_9`, 2: `VO_D_4`, 3: `XGPIOC_12`, 4: `CAM_MCLK1`, 5: `PWM_14`, 6: `CAM_VS0`, 7: `DBG_12` |
| 88 | `PAD_MIPI_TXP0` | VDD18A_MIPI | PD | 1: `VI0_D_10`, 2: `VO_D_3`, 3: `XGPIOC_13`, 4: `CAM_MCLK0`, 5: `PWM_15`, 6: `CAM_HS0`, 7: `DBG_13` |
| 89 | `VSSC_EPAD` | core |  |  |
