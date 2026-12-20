# Chip

ESP32

## Modelo

C3

## Memoria Flash

Hasta 16MB mediante QSPI

## Puerto

USB C

USB Serial/JTAG Controller integrado

## Pines

22 pines programables en total

![Diagrama de conexiones](esp32-c3.avif)

| Pin | Nombre     | Funciones                                                                       | Uso         |
| --- | ---------- | ------------------------------------------------------------------------------- | ----------- |
| 1   | LNA_IN     | Entrada y salida de señales de RF (Wi-Fi y Bluetooth) para la antena            | Restringido |
| 2   | VDD3P3     | Entrada de alimentación del dominio analógico                                   | Restringido |
| 3   | VDD3P3     | Entrada de alimentación del dominio analógico                                   | Restringido |
| 4   | XTAL_32K_P | GPIO0, XTAL_32K_P, ADC1_CH0                                                     | Libre       |
| 5   | XTAL_32K_N | GPIO1, XTAL_32K_N, ADC1_CH1                                                     | Libre       |
| 6   | GPIO2      | GPIO2, ADC1_CH2, FSPIQ                                                          | Restringido |
| 7   | CHIP_EN    | Habilitar el chip                                                               | Restringido |
| 8   | GPIO3      | GPIO3, ADC1_CH3                                                                 | Restringido |
| 9   | MTMS       | GPIO4, ADC1_CH4, FSPIHD, MTMS                                                   | Restringido |
| 10  | MTDI       | GPIO5, ADC2_CH0, FSPIWP, MTDI                                                   | Restringido |
| 11  | VDD3P3_RTC | Entrada de alimentación del dominio de bajo consumo y parte del dominio digital | Restringido |
| 12  | MTCK       | GPIO6, FSPICLK, MTCK                                                            | Restringido |
| 13  | MTDO       | GPIO7, FSPID, MTDO                                                              | Restringido |
| 14  | GPIO8      | GPIO8                                                                           | Restringido |
| 15  | GPIO9      | GPIO9                                                                           | Restringido |
| 16  | GPIO10     | GPIO10, FSPICS0                                                                 | Restringido |
| 17  | VDD3P3_CPU | Entrada de alimentación del dominio digital                                     | Restringido |
| 18  | VDD_SPI    | Entrada/salida de la alimentación de la flash interna/externa, GPIO11           | Restringido |
| 19  | SPIHD      | GPIO12, SPIHD                                                                   | Restringido |
| 20  | SPIWP      | GPIO13, SPIWP                                                                   | Restringido |
| 21  | SPICS0     | GPIO14, SPICS0                                                                  | Restringido |
| 22  | SPICLK     | GPIO15, SPICLK                                                                  | Restringido |
| 23  | SPID       | GPIO16, SPID                                                                    | Restringido |
| 24  | SPIQ       | GPIO17, SPIQ                                                                    | Restringido |
| 25  | GPIO18     | GPIO18, USB_D-                                                                  | Restringido |
| 26  | GPIO19     | GPIO19, USB_D+                                                                  | Restringido |
| 27  | U0RXD      | GPIO20, U0RXD                                                                   | Restringido |
| 28  | U0TXD      | GPIO21, U0TXD                                                                   | Restringido |
| 29  | XTAL_N     | Entrada/Salida negativa de reloj                                                | Restringido |
| 30  | XTAL_P     | Entrada/Salida positiva de reloj                                                | Restringido |
| 31  | VDDA       | Entrada de alimentación del dominio analógico                                   | Restringido |
| 32  | VDDA       | Entrada de alimentación del dominio analógico                                   | Restringido |
| 33  | GND        | Referencia eléctrica del circuito (tierra)                                      | Libre       |

## Energía

3,3 V y 25 °C aprox

| Estado                   | Valor    |
| ------------------------ | -------- |
| Activo (CPU 160MHz)      | 20 mA    |
| Activo (Wi-Fi TX Pico)   | 335 mA   |
| Modem Sleep (CPU 160MHz) | 16-28 mA |
| Light Sleep              | 130 µA   |
| Deep Sleep               | 5 µA     |
