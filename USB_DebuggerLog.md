This task is about using UART comunication on Nucleo F767ZI board. In this example i´ve used USART3 which could be connected to usb on debugger side.

At first check the "Basic setup" wiki page to setup your board correctly.

This task is divided into 3 parts
1. Sending data thru serial port
2. Receiving data thru serial port and turn ON/OFF green led diode (LD1)
3. Turning ON/OFF all 3 leds with one commant with serial port comunication 

## Setup UART in CubeMX
1. Set USART3 comunication to **Asynchronous**
2. In NVIC settings enable **USART3 global interrupt**
3. In DMA settings click **Add** and add **USART3_RX**
5. Click on **USART3_RX** and set mode to **Circular** and make sure, that **Memory** chceck box is checked
6. Set pin **PD9 to USART_RX** and  **PD8 to USART_TX**
7. Set pins **PB0, PB7, PB14 as GPIO_Output"**
8. Set pin **PC13 as GPIO_Input** and configure it as **Pull-down**
9. Generate code
