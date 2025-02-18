# Hardware Components

This section covers the hardware used in the Ultrasonic Security System.

## List of Components

- **[STM32F401RE](#stm32f401re)**
- **[HC-SR04 Ultrasonic Sensor](#hc-sr04-ultrasonic-sensor)**
- **[PIR Sensor](#pir-sensor)**
- **[28BYJ-48 Stepper Motor](#28byj-48-stepper-motor)**
- **[ULN2003 Stepper Driver](#uln2003-stepper-driver)**
- **[Power Supply](#power-supply)**

## STM32F401RE

The **[STM32F401RE](https://www.st.com/en/microcontrollers-microprocessors/stm32f401re.html)** is a microcontroller board based on the ARM Cortex-M4 architecture. It is used as the main controller for the Ultrasonic Security System.

### Features

- 32-bit ARM Cortex-M4 processor
- 84 MHz clock speed
- 512KB Flash memory
- 96KB RAM
- Up to 11 timers, up to six 16-bit and two 32-bit timers
- Up to 81 I/O pins
- Up to 12 communication interfaces

### Pinout Diagram

<!-- <img src="https://components101.com/sites/default/files/component_pin/STM32-Nucleo-F401RE-Pinout.png" alt="STM32F401RE Pinout" width="500"> -->

## HC-SR04 Ultrasonic Sensor

The **[HC-SR04 Ultrasonic Sensor](https://www.handsontec.com/dataspecs/HC-SR04-Ultrasonic.pdf)** is used for object detection in the Ultrasonic Security System. It uses ultrasonic waves to measure the distance between the sensor and an object.

### Pins

The HC-SR04 sensor has four pins. See details here: [HC-SR04 Tutorial](https://lastminuteengineers.com/arduino-sr04-ultrasonic-sensor-tutorial/)

- **VCC** - Power supply (5V)
- **Trig** - Trigger pin for sending ultrasonic waves. Send a 10μs pulse to start the detection
- **Echo** - Echo pin for receiving ultrasonic waves. The duration of the pulse indicates the distance
- **GND** - Ground

### Working Principle

The sensor sends a short ultrasonic pulse and then listens for the echo. The duration of the echo pulse is proportional to the distance between the sensor and the object. This sensor can measure distances from 2 cm to 400 cm with an accuracy of 3 mm.

To use it, you need to send a 10μs pulse to the trigger pin, and then measure the duration of the pulse on the echo pin. The formula to calculate the distance is:

```c
Distance = (Duration of the pulse * Speed of sound in air) / 2
```

## PIR Sensor

## 28BYJ-48 Stepper Motor

## ULN2003 Stepper Driver

## Power Supply
