This task is about using interrupt and timer for PWM signal generation for controling LED brightness.

Clock setup for this task is very important!!!

# Setup in CubeMX
1. Enable **External ceramic resonator** for **High Speed Clock.**
2. In _Clock configuration_ set **Input frequency** to 8 MHz, **enable HSE** and set **HCKL**(main frequency) to 32 Mhz.
3. Set **PB0** as **TIM3_CH3** and **PB7** as **TIM4_CH2** (Green and Blue LEDs). Pin color should be orange, because timers are not activated yet.
4. In **Timers** tab chose **TIM3** and set: _Clock Source_ - **Internal Clock**, _Channel3_ - **PWM Generation CH3**.
5. In _Parameter Settings_ tab of Timer 3 set: _Prescaler_ = **32**, _Counter Mode_ = **Up**, _Counter Period_ = **100**, _Pulse_ = **100**, others default!
6. Do same for **TIM4 Channel2**.
7. Set pin **PC13 as GPIO_EXTI13**. This enables the external interrupt, which is triggered by the blue user BTN.
8. In **System Core -> NVIC** find line **EXTI line[15:10] interrupts** and **enable it.**

# PWM frequency

Pwm frequency is estimated from the main clock frequency HCLK, prescaler and counter period with equation:

PWM_freq = HCLK/(psc*cp) = 32MHz/(32*100)= 10 kHz PWM signal.

# Start timer

Inside main, but above while(1) type this code. This function starts both timers on selected channels.

 ```C
 HAL_TIM_PWM_Start(&htim3,TIM_CHANNEL_3);
 HAL_TIM_PWM_Start(&htim4,TIM_CHANNEL_2);

 ```
# Change duty cycle of timers

To change PWM duty cycle it is necessary to write directly to the coresponding timer register as shown below. Max duty cycle (100%) corresponds to **pulse** settings in Timers. In this case 100 correspond to 100% and 0 to 0%.

```C
htim4.Instance->CCR2 = 10;
htim3.Instance->CCR3 = 90;
```
This code changes duty cycle of TIM4_CH2 to 10% and TIM3_CH3 to 90%.

For example change the brightnes periodicaly every 5 seconds.

```C
htim4.Instance->CCR2 = 10;
htim3.Instance->CCR3 = 90;
HAL_Delay(5000);
htim4.Instance->CCR2 = 90;
htim3.Instance->CCR3 = 20;
HAL_Delay(5000);
```
# Brightness of blue led with _for_, brightness of green led with user button

Make a variable for the duty cycle.

```C
int duty_cycle = 0;

````

Set a for cycle to count up from 0 to 100 with a reset statement.

```C
for(int i =0;i<100;i++){
 htim4.Instance ->CCR2 = i;
  htim3.Instance->CCR3 = duty_cycle;
  HAL_Delay(50);
  if(i>=100) i=0;
}
```
To change the value of the variable **duty_cycle** use an interrupt function triggered by pin PC_13 (user blue BTN).

```C
/* USER CODE BEGIN 4 */
void HAL_GPIO_EXTI_Callback(uint16_t GPIO_Pin)
{
  /* Prevent unused argument(s) compilation warning */
  UNUSED(GPIO_Pin);

  /* NOTE: This function Should not be modified, when the callback is needed,
           the HAL_GPIO_EXTI_Callback could be implemented in the user file

   */

	  duty_cycle = duty_cycle+5;
	  if(duty_cycle >= 100){
		  duty_cycle = 0;

	  for(int i = 0;i<10000;i++); //interrupt delay
  }



}
/* USER CODE END 4 */

```


