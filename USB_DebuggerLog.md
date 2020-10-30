This task is about using UART comunication on Nucleo F767ZI board. In this example i´ve used USART3 which could be connected to usb on debugger side.

At first check the "Basic setup" wiki page to setup your board correctly.

This task is divided into 3 parts
1. Sending data to serial port
2. Receiving data from serial port and turn ON/OFF green led diode (LD1)
3. Turning ON/OFF all 3 leds with one command with serial port comunication 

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
For monitoring UART comunication i've used **Realterm**.  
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
This code will send your **output** to serial port, when button is pressed.

## 2. Receiving data from serial port and turn ON/OFF green led diode (LD1)##
Receiving of data from serial port was done with **DMA (Direct Memory Access)**, which allows you to store data in buffers.  
At first, you need to define your input global variable. I've set size of this input 1, because i don't need to store more data.
```c
uint8_t input[1];
```
Then you must allow DMA to store data. In ```int main(void){``` type
```c
HAL_UART_Receive_DMA(&huart3,input,1);
```

and your ```while(1)``` will be this.  
```c
 if(input[0] == 10){
		  HAL_GPIO_WritePin(GPIOB,GPIO_PIN_0,1);
	  }else{
		  HAL_GPIO_WritePin(GPIOB,GPIO_PIN_0,0);
	  }
```
This code takes first element of input buffer (C language couts fron 0 :)) and compares it with if statement condition.  

## 3. Turning ON/OFF all 3 leds with one command with serial port comunication##
This is challenge for you. You need to create program, that takes input from serial port and turn ON/OFF 3 leds of Nucleo board. For example: I want to turn on blue and green leds and red led off. You need to figure out all possible states and assign different number to different states, for example (green,blue) ON and (red) OFF == 10, so if you send number 10 to serial port blue and green leds will be ON.  
This could be done in severals ways (switch cas, if statement, etc.)  

My solution for this task could be found in source code in folder **USB_DebuggerLog**


