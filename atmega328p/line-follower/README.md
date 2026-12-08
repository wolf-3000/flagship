# Line-Follower Robot (ATmega328P, bare-metal C)

> 🚧 **Work in progress.** The drivers are being written and tested one at a time; integration into the robot happens here as each one is ready.

## Goal

A two-wheel robot that follows a black line using a PID controller, written in bare-metal C on an ATmega328P (Arduino Nano), with no Arduino framework. The control loop runs on a fixed timer tick, and the tuning is made visible with live telemetry instead of guesswork.

## Hardware

| Part | Role |
|---|---|
| Arduino Nano (ATmega328P, 16 MHz) | Controller |
| Pololu QTR-8A reflectance sensor array | Line sensing (8 analog outputs → ADC) |
| TB6612FNG dual motor driver | Drives both motors (Timer0 PWM for speed) |
| 2 × 6 V yellow DC gear motors with wheels | Drive |
| Pololu ball caster | Third contact point |
| 2S LiPo (7.4 V) | Motor supply |
| Universal robot chassis | Frame |
| SSD1306 OLED (optional) | On-board status display |

## Progress

Each subsystem is first built and tested standalone, then integrated here.

| Subsystem | Tested standalone | Integrated here |
|---|---|---|
| UART (debug output) | ✅ [avr-drivers/uart](https://github.com/wolf-3000/avr-drivers/tree/main/uart) | ⬜ |
| ADC | ✅ [adc-polling-driver](https://github.com/wolf-3000/microprocessor_101/tree/main/arduino/register_level/adc-polling-driver) | ⬜ |
| Timer0 PWM + TB6612FNG motor driver | ✅ [motors](https://github.com/wolf-3000/microprocessor_101/tree/main/arduino/register_level/motors) | ⬜ |
| I2C + SSD1306 display | ✅ [avr-drivers](https://github.com/wolf-3000/avr-drivers) | ⬜ |
| QTR-8A sensor read + calibration | ⬜ | ⬜ |
| Line position from the sensor array | ⬜ | ⬜ |
| Fixed-rate control loop (timer tick) | ✅ Timer1 CTC, 10 ms tick, verified on the logic analyzer | ⬜ |
| PID controller | ✅ [avr-drivers/pid](https://github.com/wolf-3000/avr-drivers/tree/main/pid) (anti-windup, filtered D, kick protection) | ⬜ |
| Telemetry over UART → live plot on PC for tuning | ⬜ | ⬜ |

**Later:** a second mode where the robot is remote-controlled instead of following the line.

## Pin map

To be decided. The motor driver pins from the [motors](https://github.com/wolf-3000/microprocessor_101/tree/main/arduino/register_level/motors) project are the starting point.

## Planned layout

```
line-follower/
├── src/
│   └── main.c        # control loop
├── lib/              # drivers (uart, adc, motor, qtr, ...)
├── images/           # photos, logic-analyzer captures, plots
└── Makefile          # avr-gcc + avrdude
```

## Building

Not buildable yet. Once code lands it will use the same `avr-gcc` / `avrdude` Makefile setup as my other AVR projects:

```bash
make          # build main.hex
make flash    # upload with avrdude
```
