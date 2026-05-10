# Hey, I'm Navid

I build things that sit between hardware and the cloud — firmware that talks to sensors, services that crunch data at the edge, and the glue that ties it all together. With 7+ years shipping embedded products in medical, industrial, and mining, I've taken more than 10 products from "what if" to production.

Currently at **Sandvik**, designing distributed services in Rust and maintaining Yocto-based Linux across embedded platforms. Previously at **MY01**, where I built firmware for medical-grade IoT devices with secure BLE and LTE-M connectivity under IEC 62304.

---

## What I Work With

```
Languages       Rust · C/C++ · Python · C# · Bash
Embedded        Zephyr · FreeRTOS · TI-RTOS · Embedded Linux · ESP-IDF
Hardware        nRF51/52/53/91 · STM32 · TI CC26x2 · ESP32 · Raspberry Pi
Connectivity    BLE · LTE-M · Wi-Fi · Sub-GHz · MQTT · UART
Tooling         CMake · Yocto · west · Docker · GitLab CI/CD · Altium Designer
Serialization   Protobuf (prost, nanopb) · D-Bus · JSON
```

---

## Featured Projects

### Vibration Sensor — Full-Stack IoT from Silicon to Cloud

What started as sensor research during my M.Sc. evolved into a complete industrial monitoring platform:

- **Custom hardware** — Designed a PCB in Altium with an IIS3DWB accelerometer, nRF52840, NAND flash, magnetometer, and microphone.
- **Firmware** — Zephyr RTOS running three concurrent threads: sampling at high frequency, storing to on-board flash, and streaming over BLE 5.0 on wake-up cycles.
- **Edge gateway** — A Rust async workspace deployed on a Robustel industrial gateway (ARM Cortex-A7). Scans for BLE sensors, streams FIFO data, runs FFT analysis, and pushes results over MQTT.
- **Host tools** — A Rust serial parser capturing 3-axis acceleration data at 2 Mbaud, with a Telegram bot for remote device control.
- **Protocol** — Protobuf all the way down, from sensor to cloud.

### ESP32 Mouse & Keyboard Share — Wireless HID Bridge

A hobby project that turns an ESP32 into a Bluetooth HID device, letting you share your mouse and keyboard wirelessly to another machine.

- ESP32 firmware implements a BLE HID profile with FreeRTOS, decoding protobuf-serialized input events over UART.
- Desktop event listeners for macOS (CoreGraphics) and Windows (low-level hooks), written in both C++ and Rust.
- Compact protobuf protocol handles mouse deltas and keypress events with minimal latency.

---

## Education

**M.Sc. Electrical & Computer Engineering** — Concordia University
*Thesis: Vibration Sensors with Application in Structural Health Monitoring*

**M.Sc. Electrical Engineering** — Sharif University of Technology
*Thesis: Hardware Implementation of ANFIS-based Equalizer*

**B.Sc. Electrical Engineering** — Shahid Bahonar University of Kerman

---

## Let's Connect

[Email](mailto:navid.h307@gmail.com) · [LinkedIn](https://www.linkedin.com/in/navid-hakimitoroghi) · [GitHub](https://github.com/Navid307)
