# Embeded-Rust

Aprendizaje y trabajo de dispositivos embedidos mediante Rust

## Objetivo

Contruir desde 0 un dispositivo que muestre por pantalla un personaje pixel art entregando un girasol junto a un texto, además de un indicador de si es de día o de noche.

Obtejivos Mínimos:

- Arrancar solo con un cable de alimentación
- Mostrar un texto, un personaje y un girasol en bucle
- Mostrar un icono de sol o luna según una hora configurada
- Animación sencilla de entregar girasol (o)

## Componentes

- Microcontrolador ESP32 - C3
- Cable USB C
- Pantalla

## Recursos

[Guía Iniciación Orientada a Programación](https://docs.espressif.com/projects/esp-idf/en/latest/esp32c3/get-started/index.html)

[Resumen Especificaciones](https://espdocs.cienciaembarcada.com.br/es/series/ESP32-C3)

## Estructura del Proyecto

```bash
Embeded-Rust/
├── Documentacion
│   ├── ESP32-C3
│   │   ├── chip.md
│   │   ├── esp32-c3.avif
│   │   └── ESP32-C3-datasheet.pdf
│   └── Pantalla
│       ├── esquema-pantalla.avif
│       └── pantalla.md
├── .gitignore
└── README.md
```
