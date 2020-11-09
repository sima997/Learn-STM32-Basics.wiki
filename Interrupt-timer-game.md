This task is about using external interrupts, timers and generating random numbers.

Clock setup for this task is very important!!!

Task has 2 parts.
1. Measure, how accurate HAL_Delay() function is with TIMER
2. Make a simple game with interrupt, timer and random number generator

# Setup in CubeMX
1. Enable **External ceramic resonator** for **High Speed Clock.**
2. In _Clock configuration_ set **Input frequency** to 8 MHz, **enable HSE** and set **HCKL**(main frequency) to 48 Mhz.
3. Enable **USART3**  as **Asynchronous** and set pin **PD9 to USART_RX** and **PD8 to USART_TX.**
4. Set **PB0** and **PB7** as **GPIO_Output** (Green and Blue LEDs).
5. Set pin **PC13 as GPIO_EXTI13**. This enables external interrupt, which is triggered by the blue user BTN.
6. In **System Core -> NVIC** find line **EXTI line[15:10] interrupts** and **enable it.**
7. Activate Timer **TIM14** with these parameters: _Prescaler_ = **4800-1**, _Counter mode_ **Up**, _Counter period_ **65536-1**, _Internal clock division_ **no division**, _auto-reload period_ **disable** . Let the **Chanel 1 Disabled**. This setup will produce 1 tick every 1ms.

# 1. Delay measure
Include necessary libraries
```C
#include <math.h>
#include <string.h>
```
Set variables

 ```C
char uart_bufer[20];
int uart_bufer_len;
uint16_t timer_val;
```
then add timer startup in you main function (above while(1))

```C
HAL_TIM_Base_Start(&htim14);
```
This function will start counting of TIM14.

To measure execution of HAL_Delay() use this code in your while loop.
```C
timer_val = __HAL_TIM_GET_COUNTER(&htim14);
HAL_Delay(5000);
timer_val = __HAL_TIM_GET_COUNTER(&htim14) - timer_val;
uart_bufer_len = sprintf(uart_bufer,"%u us\r\n",timer_val);
HAL_UART_Transmit(&huart3,(uint8_t*)uart_bufer,uart_bufer_len,100);
HAL_Delay(1000);
```
This code takes timer value as **timer_val** and execute **HAL_Delay(5000)**. Then timer_val reads timer counter again and substract prevous value.
**Code sends final value over serial port USART3** (RealTerm,Putty etc.)

# 2. Simple game
Description of the game:
1. External interrupt (BTN) starts the game (green LED turn ON)
2. Function **rand()%8 + 1** generates random number from 1 to 8
3. HAL_Delay() is triggered with random delay
4. After delay expires blue LED turns ON and timer counter starts
5. If blue LED is ON, user must press BTN (trigger interrupt)
6. Time diference from turning on the blue LED to BTN press is send over serial port.
7. Game ends and is ready for the next round.

**For best results comment or delete prevous code from task 1**

Add new variables:
```C
int gameRDY = 0;
uint16_t gameTime = 0;
uint8_t rndDelay;
char uart_game_buf[20];
int uart_game_buf_len;
```
Then put this code in your while(1) loop. TIM14 must be started 

```C
if(gameRDY == 1){

  HAL_GPIO_WritePin(GPIOB,GPIO_PIN_0,1);
  rndDelay = (rand()%8) + 1;
  HAL_Delay(rndDelay*1000);
  HAL_GPIO_WritePin(GPIOB,GPIO_PIN_7,1);
  gameTime = __HAL_TIM_GET_COUNTER(&htim14);


}else{
  HAL_GPIO_WritePin(GPIOB,GPIO_PIN_0,0);
  HAL_GPIO_WritePin(GPIOB,GPIO_PIN_7,0);
}
```
Now is time to set the externel interrupt. This is done outside main() (In case of STM32CubeIDE in /* USER CODE 4 */)

```C
/* USER CODE BEGIN 4 */
void HAL_GPIO_EXTI_Callback(uint16_t GPIO_Pin)
{
  /* Prevent unused argument(s) compilation warning */
  UNUSED(GPIO_Pin);
  if(gameRDY == 0){
	  gameRDY = 1;
	  for(int i = 0;i<10000;i++); //delay for interrupt

  }else{
	  gameTime = __HAL_TIM_GET_COUNTER(&htim14) - gameTime;
	  uart_game_buf_len = sprintf(uart_game_buf,"%u us\r\n",gameTime);
	  HAL_UART_Transmit(&huart3,(uint8_t*)uart_game_buf,uart_game_buf_len,100);
	  gameRDY = 0;
	  HAL_GPIO_WritePin(GPIOB,GPIO_PIN_7,0);
	  HAL_GPIO_WritePin(GPIOB,GPIO_PIN_0,0);
	  for(int i = 0;i<10000;i++); //delay for interrupt

  }

}
/* USER CODE END 4 */
```

I hope you notice this wierd thing. 
```C
for(int i = 0;i<10000;i++); //delay for interrupt
```
You can't use HAL_Delay in interrupts!!! This for cycle adds delay to debounce button (Use Google if you don't know what it is)

# 3. Challenge

Try to program one of the hardest program in the universe "Led blink", bud try to do delay with timer insted of using HAL_Delay().

HINT: Timer is counting +1 every 1ms.





 
