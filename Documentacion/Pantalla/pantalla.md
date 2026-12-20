# Pantalla

## Fabricante

GERUI (Amazon)

## Controlador

ST7789V2

## Tipo Pantalla

TFT a Color

## Tamaño y Resolución

Tamaño: 1,69"

Resolución: 240 x 280

## Pines

[Esquema de Pines](./esquema-pantalla.avif)

| Pin en el módulo | Función          | Descripción                                                       |
| :--------------- | :--------------- | :---------------------------------------------------------------- |
| GND              | Tierra           | Masa (0 V)                                                        |
| VCC              | Alimentación     | Entrada positiva de 3,3 V                                         |
| SCL (o CLK)      | Reloj SPI        | Señal de reloj del bus SPI                                        |
| SDA (o DIN)      | Datos SPI        | Entrada de datos hacia la pantalla (MOSI)                         |
| RES (o RST)      | Reset            | Reinicio del controlador (activo a nivel bajo)                    |
| DC               | Datos / Comando  | Selección entre registro de comando (bajo) o datos (alto)         |
| CS               | Chip Select      | Selección de dispositivo SPI (activo a nivel bajo)                |
| BLK (o BL)       | Retroiluminación | Control del brillo por PWM o conectar a 3,3 V para encendido fijo |

## Tensión de Funcionamiento

3,3V

## Interfaz

SPI de 4 líneas

## Batería

No incluida ni necesaria

## Táctil

No
