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
