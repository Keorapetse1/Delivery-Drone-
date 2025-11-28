# Bill of Materials (BOM) – Delivery Drone Project

This Bill of Materials lists all hardware components used in the Delivery Drone system built around the **STM32 Black Pill** and **Raspberry Pi Zero 2 W**.

## Components List

| Item No. | Component | Description / Notes | Qty |
|---------:|-----------|---------------------|----:|
| 1 | Raspberry Pi Zero 2 W | Secondary onboard computer for camera processing and autonomy | 1 |
| 2 | STM32 Black Pill (F411) | Primary flight controller handling ESCs, sensors, stabilization | 1 |
| 3 | IMU – MPU6050 | Gyroscope + accelerometer sensor | 1 |
| 4 | Barometer – BMP180 / BMP280 | Altitude measurement and pressure sensing | 1 |
| 5 | Brushless Motors | Motors for propulsion (multirotor) | 4 |
| 6 | ESCs (Electronic Speed Controllers) | Controls brushless motors; receives PWM from STM32 | 4 |
| 7 | 4S LiPo Battery | Main battery for motors and electronics | 4 |
| 8 | Lazer cut Drone Frame | Custom frame for mounting all components | 1 |
| 9 | 3D printed Propellers  | Must match motor size; include pairs | 4  |
| 10 | Protoboard | For soldering SDA/SCL paths, power rails, and expansion modules | 2 |
| 11 | Radio Transmitter & Receiver | Manual control system for the drone | 1 set |
| 12 | HKD Raspberry Pi Camera Module (5 MP) | Vision input for autonomy and FPV | 1 |
| 13 | ST-Link V2 ARM Programmer | Programmer for flashing the STM32 | 1 |
| 14 | HKD UBLOX NEO GPS Module | Provides global positioning data | 1 |
| 15 | Servo Motor (Payload Release) | Payload drop mechanism | 1 |
| 16 | XT60 / RC Connector Pair | Battery and power distribution connector | 1 pair |
| 17 | Velcro Strap | Secures LiPo battery to frame | 1 |
| 18 | Joystick Module | For ground station or custom controller | 1 |
| 19 | Misc Cables, Jumpers, Screws, Grommets | Wiring + vibration isolation | As needed |
