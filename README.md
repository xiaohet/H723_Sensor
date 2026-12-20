# STM32H723 Sensor Project

This project contains the firmware code for the sensor project implemented on STM32H723 platform. The sensors and other components in use currently include:

(1) BME280 temperature/humidity/pressure sensor: it communicates with H723 via I2C1. The temperature/humidity/pressure data are read and printed through default FreeRTOS task thread by polling.
(2) LIS3DH accelerometer: it communicates with H723 via SPI2 and external interrupt, configured on PC4 pin. The x/y/z position data are read and printed through Lis3dh task thread by interrupt.
(3) Photoresistor: it generates a voltage level read and converted into digital signal by ADC1 of H723. The analog voltage and digital value data are read and printed through default FreeRTOS task thread by polling.
(4) Encoder-based timer: a rotary encoder is used to control the TIM3 timer of H723. This component currently has no printed outputs or interacts with other components.
(5) UART-to-USB debugger: USART1 of H723 is configured for UART debugger to output log messages to PC. 

## Note

This firmware code is for the specific STM32-based embedded system design of xiaohet. In case the user's STM32 design is different, try configuring with STM32CubeMX in accordance with the exact STM32 model, pin layout, peripheral components, etc. 
