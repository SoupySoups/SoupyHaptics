# SoupyHaptics

Experimental USB transport and packet-processing code for a haptics prototype.

The repository contains two related components:

- `firmware/`: RP2040 firmware built with the Pico SDK and TinyUSB. The current firmware exposes a vendor USB interface and echoes received packets while toggling the onboard LED.
- `middleware/`: C++ host-side transport, framing, ring-buffer, and packet-parser code. It supports a simulated transport for development and a USB transport for hardware testing.

## Status

Work in progress. The transport and parser are under active development; there is no stable protocol or end-user application yet.

## Firmware build

Install the [Raspberry Pi Pico SDK](https://github.com/raspberrypi/pico-sdk), then:

```sh
cmake -S firmware -B firmware/build
cmake --build firmware/build
```

## Middleware build

The middleware uses the Makefile in `middleware/`. Build the simulated transport first so development does not require attached hardware:

```sh
make -C middleware
```

See the Makefile for the available transport flags and platform-specific USB dependencies.
