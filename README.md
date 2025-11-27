# Delivery-Drone-
Delivers medicines to people in the nearby neighborhood.

This repository documents the wiring, sensor integration, electronics layout, and firmware setup of a **custom Delivery Drone** using the **STM32F411 Black Pill** flight controller.  
The drone includes the **MPU6050 IMU**, **BMP180 barometer**, and various additional modules mounted on a **protoboard** with INAV firmware.
The system also includes a **Raspberry Pi Zero 2 W** for camera processing and higher-level mission tasks, and an **Arduino Nano** for secondary control functions.

## Full Component List (Based on Project)
### **Flight Controller**
- STM32F411 Black Pill (main flight controller)
- ST-Link V2 programmer
- Micro-USB cable

### **Sensors**
- MPU6050 (IMU: accelerometer + gyro)
- BMP180 (barometer)
- HKD U-Blox NEO GPS module
- Current sensor
- MPU6050 rubber damper mount (grommets/shocks)

### **Processing / Secondary Controllers**
- Raspberry Pi Zero 2 W  
  - Runs camera logic & mission planning  
- Arduino Nano  
  - Secondary microcontroller for auxiliary functions

### **Camera**
- HKD Raspberry Pi Camera Module

### **Power**
- DRN-XP 4S LiPo battery
- XT60 connector pair
- Voltage/current sensor module
- Buck converter (if powering 5V devices)

### **Actuators**
- Brushless motors
- ESCs
- HKD servo (payload release mechanism)

### **Mechanical**
- SHR-1.6 BLK shock absorbers
- Rubber screw grommets
- Velcro straps (battery securing)
- Protoboard (×2)

## STM32F411 Pin Mapping Overview

| Pin | Label | Function |
|-----|--------|----------|
| PB8 | B8 | I2C SCL (IMU + Barometer) |
| PB9 | B9 | I2C SDA (IMU + Barometer) |
| 3.3V | 3V | Sensor power |
| GND | G | Ground |
| PA0 | A0 | Optional IMU interrupt |
| PA2 / PA3 | A2 / A3 | UART2 (GPS) |
| PB6 / PB7 | B6 / B7 | UART1 (optional peripherals) |
| PA8–PA11 | A8–A11 | Motor PWM outputs |
| PB1 | B1 | Current sensor ADC input |
| VBAT | VB | Battery voltage monitoring |

## Shared I2C Wiring (MPU6050 + BMP180)

Both sensors share the **same I2C bus**, which is fully supported by INAV.

### **I2C Wiring**

| Line | STM32 Pin | MPU6050 | BMP180 |
|------|-----------|---------|--------|
| SDA | PB9 | SDA | SDA |
| SCL | PB8 | SCL | SCL |
| VCC | 3.3V | VCC | VIN |
| GND | GND | GND | GND |

Both modules have unique I2C addresses:
- **MPU6050 → 0x68**  
- **BMP180 → 0x77**

## GPS Wiring (U-Blox NEO)

| GPS Pin | STM32 Pin |
|---------|-----------|
| TX | PA3 (RX) |
| RX | PA2 (TX) |
| VCC | 5V or 3.3V (depending on module) |
| GND | GND |

## Raspberry Pi Zero 2 W Integration

The Raspberry Pi Zero 2 W handles:
- Camera data (HKD Raspberry Pi Camera Module)
- Object tracking / mission handling (future)
- High-level delivery logic  
- communication to STM32 (UART)

### **Pi Zero Connections**
- Camera ribbon → Pi Zero CSI port  
- UART (optional):  
  - Pi TX → STM32 RX (PB7 or PA3)  
  - Pi RX → STM32 TX (PB6 or PA2)

The Pi is **not part of the flight stabilization**, only mission support.

## Protoboard Layout Strategy

### **Power Rails**
- 3.3V rail for sensors  
- GND common rail  
- 5V rail for GPS / Camera (if needed)

### **Signal Routing**
- PB8 & PB9 run along the protoboard to feed both sensors  
- GPS uses dedicated UART lines  
- Current sensor routes to PB1  
- Remaining pads left for:  
  - Servo system  
  - Additional sensors  
  - Telemetry (future)

### **Noise Protection**
- Short I2C wires  
- Capacitors near sensors (recommended):
  - 10µF near MPU6050  
  - 10µF near BMP180  
- ESC wires kept away from signal traces

## Power Distribution Strategy

### **5V Systems**
- GPS
- Raspberry Pi Zero 2 W
- Servo
- Arduino Nano
- STM32

### **3.3V Systems**
- MPU6050
- BMP180

### **Battery Path**
- 4S LiPo → XT60 → Power distribution  
- ESCs draw full battery voltage  
- Buck converters supply 5V for Pi and servos  
- STM32 must *never* be directly powered from LiPo

## Flashing STM32 with ST-Link V2

### **Connections**

| ST-Link Pin | STM32 Pin |
|-------------|-----------|
| SWDIO | SWDIO |
| SWCLK | SWCLK |
| 3.3V | 3.3V |
| GND | GND |

### **Steps**
1. Open **INAV Configurator**  
2. Select firmware target:  
   **MatekF411 (or matching F411 target)**  
3. Flash using ST-Link  
4. Reboot STM32  
5. Connect via USB for configuration

## 🚀 INAV Configuration Steps

### **1. Sensor Detection**
INAV will auto-detect:
- MPU6050 (gyro + acc)
- BMP180 (barometer)

### **2. Port Setup**
- Enable I2C1  
- Set UART2 for GPS  
- UART1 available for Raspberry Pi or debugging

### **3. Mixer Setup**
This is where you calibrate the YAW, Throttle, Pitch and Roll.

### **4. Calibrations**
- Accelerometer → Level   
- Gyro → Automatic  
- Barometer → Enable smoothing

### **5. Optional**
- Magnetometer OFF (until added)  
- Servo enabled for payload release

## Planned Future Enhancements

- Full delivery automation via Pi Zero 2 W  
- Payload release logic (servo via PWM)  
- GPS waypoint navigation  
- Fail-safe return logic  
- Current sensor telemetry  
- Long-range radio control / telemetry  
- FPV or downward camera stabilization

## Safety Notes

- Do not power STM32 directly from LiPo  
- Keep ESCs away from I2C wires  
- Always secure wiring with grommets & straps  
- Verify polarity before powering  
- Perform first test with props *removed*

## Some Images while working on it

<img width="1823" height="882" alt="Screenshot 2025-11-07 090601" src="https://github.com/user-attachments/assets/efd62c90-7382-4d30-b0ec-39a0733133c4" />

<img width="1919" height="842" alt="Screenshot 2025-11-21 123352" src="https://github.com/user-attachments/assets/de2ac7fd-f746-4ef3-af3b-75340c082fe4" />

<img width="1666" height="687" alt="Screenshot 2025-11-12 092600" src="https://github.com/user-attachments/assets/12924183-2f57-4e39-a620-286161e23804" />

![IMG_20251127_135957](https://github.com/user-attachments/assets/2f669bae-cdf7-4701-bc5e-f44bb02f1704)

![IMG_20251127_113723](https://github.com/user-attachments/assets/25c73853-5a75-437b-a1d5-a989a6c87adf)

![IMG_20251114_091804](https://github.com/user-attachments/assets/9cf9014c-53ad-48fa-9b69-812e30cf563e)

![IMG_20251121_101426](https://github.com/user-attachments/assets/59fb8746-e4e1-4aff-8d8d-2db06a47c389)

![IMG_20251121_101430](https://github.com/user-attachments/assets/6e658473-c962-4aa4-9ca4-3e95cade5ffb)
![IMG_20251126_110322](https://github.com/user-attachments/assets/efad9420-43c8-4f66-a0cb-39c25c3ff281)

![IMG_20251126_110409](https://github.com/user-attachments/assets/6562482e-9ba3-4c3d-95d0-850b2981a36e)
![IMG_20251126_114659](https://github.com/user-attachments/assets/d13daf4b-5761-4b1f-abae-6e58b6f8f08b)

![IMG_20251126_114808](https://github.com/user-attachments/assets/10ff7652-c1df-48f3-a002-daba12b61e8e)
![IMG_20251127_105852](https://github.com/user-attachments/assets/7a6db9a6-8982-48b0-9d05-2eb9207cb7e3)
