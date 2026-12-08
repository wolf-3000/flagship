# flagship

> 🚧 **Work in progress.** Nothing here is finished yet. The commit history is the build log.

My larger projects, the ones that pull together everything I've learned. Smaller, single-concept projects and experiments live in the repos listed at the bottom.

## Projects

| Project | Platform | What it is | Status |
|---|---|---|---|
| [line-follower](atmega328p/line-follower) | ATmega328P (Arduino Nano) | Bare-metal C line-following robot with PID control | 🚧 In progress |
| [c-programming](c-programming) | Linux (gcc) | Larger C projects from my [c-journey](https://github.com/wolf-3000/c-journey) study | Planned |

## How this repo grows

Each subsystem is learned and tested on its own first, as a small project in [microprocessor_101](https://github.com/wolf-3000/microprocessor_101). Once it works, the reusable part goes into [avr-drivers](https://github.com/wolf-3000/avr-drivers) and then into the robot here. So the line-follower firmware builds up one subsystem at a time, and each commit adds the thing I most recently learned.

```
microprocessor_101   →   avr-drivers   →   flagship
(learn + test one       (clean, reusable    (integrate into
 concept standalone)     driver)             the real project)
```

## Layout

```
flagship/
├── atmega328p/
│   └── line-follower/     # PID line-follower robot firmware
└── c-programming/         # bigger C projects (non-embedded)
```

## Related repos

- [microprocessor_101](https://github.com/wolf-3000/microprocessor_101): small embedded projects, Arduino and register-level
- [avr-drivers](https://github.com/wolf-3000/avr-drivers): reusable bare-metal AVR drivers (UART, I2C, SSD1306, PID)
- [c-journey](https://github.com/wolf-3000/c-journey): C language exercises, unit by unit
