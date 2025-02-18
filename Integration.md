# Integration

## HC-SR04 Ultrasonic Sensor

Connect the HC-SR04 Ultrasonic Sensor to the STM32F401RE microcontroller as follows:

- **VCC** to 5V
- **Trig** to  PA8 (D7) Pin (timer 1 - one pulse mode PWM generation)
- **Echo** to PC1 (A1) Pin (timer 5- input capture time) 
- **GND** to GND

Then you can use the ultrasonic.h library to interface with it.