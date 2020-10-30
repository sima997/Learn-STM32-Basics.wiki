This task is about using UART comunication on Nucleo F767ZI board. In this example I use USART3 which could be connected to usb on debugger side.

At first check the "Basic setup" wiki page to setup your board correctly.

This task is divided into 3 parts
1. Sending data to serial port
2. Receiving data from serial port and turning ON/OFF green LED diode (LD1)
3. Turning ON/OFF all 3 LEDs with one command with serial port comunication 

## Setup UART in CubeMX


1. Set USART3 comunication to **Asynchronous**, baud rate will be automaticaly set to 115200
2. In NVIC settings enable **USART3 global interrupt**
3. In DMA settings click **Add** and add **USART3_RX**
4. Click on **USART3_RX** and set mode to **Circular** and make sure, that **Memory** chceck box is checked
5. Set pin **PD9 to USART_RX** and  **PD8 to USART_TX**
6. Set pins **PB0, PB7, PB14 as GPIO_Output"**
7. Set pin **PC13 as GPIO_Input** and configure it as **Pull-down**
8. Generate code

## 1. Sending data to serial port
For monitoring UART comunication i use **Realterm**.  
Define your output string as global variable:
```c
uint8_t output[13] = "Hello World\r\n";
```
in **while(1)** loop add this code:
```c
if(HAL_GPIO_ReadPin(GPIOC,GPIO_PIN_13) == 1){ `
  HAL_UART_Transmit(&huart3,output,13,10);  `
  HAL_Delay(1000); 
	 }
```
This code will send your **output** to serial port, when the button is pressed.

## 2. Receiving data from serial port and turn ON/OFF green LED diode (LD1)##
Receiving of data from serial port is done with **DMA (Direct Memory Access)**, which allows you to store data in buffers.  
At first, you need to define your input global variable. Set the size of this input to 1, because you don't need to store more data.
```c
uint8_t input[1];
```
Then you must allow DMA to store data. In ```int main(void){``` type
```c
HAL_UART_Receive_DMA(&huart3,input,1);
```

and to your ```while(1)``` add this.  
```c
 if(input[0] == 10){
		  HAL_GPIO_WritePin(GPIOB,GPIO_PIN_0,1);
	  }else{
		  HAL_GPIO_WritePin(GPIOB,GPIO_PIN_0,0);
	  }
```
This code takes first element of an input buffer (C language couts fron 0 :)) and compares it with the the if statement condition.  

## 3. Turning ON/OFF all 3 LEDs with one command with serial port comunication

This is challenge for you. You need to create program, that takes input from serial port and turns ON/OFF the 3 LEDs of the Nucleo board. For example: I want to turn on the blue and green LEDs and turn the red LED off. You need to figure out all possible states and assign different numbers to different states, for example (green,blue) ON and (red) OFF == 10, so if you send number 10 to the serial port blue and green leds will be ON.  
This could be done in severals ways (switch cas, if statement, etc.)  

My solution for this task can be found in the source code in the folder **USB_DebuggerLog**


