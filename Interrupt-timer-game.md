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
7. Activate Timer **TIM14** with these parameters: _Prescaler_ = **4800-1**, _Counter mode_ **Up**, _Counter period_ **65536-1**, _Internal clock division_ **no division**, _auto-reload period_ **disable** . Let the **Chanel 1 Disabled**


 
