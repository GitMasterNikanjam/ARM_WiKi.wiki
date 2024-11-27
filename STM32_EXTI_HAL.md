## Configuration:
```
GPIO mode:                Rising edge/Falling edge/Change
GPIO Pull-up/Pull-down:   Nothing/Pull-up/Pull-down
```

## Important Defines and Functions

```c++
//IO operation functions *****************************************************/
void HAL_GPIO_EXTI_IRQHandler(uint16_t GPIO_Pin);
void HAL_GPIO_EXTI_Callback(uint16_t GPIO_Pin);

//brief  This function handles EXTI interrupt request.
//param  GPIO_Pin Specifies the pins connected EXTI line
//retval None
void HAL_GPIO_EXTI_IRQHandler(uint16_t GPIO_Pin)
{
  /* EXTI line interrupt detected */
  if(__HAL_GPIO_EXTI_GET_IT(GPIO_Pin) != RESET)
  {
    __HAL_GPIO_EXTI_CLEAR_IT(GPIO_Pin);
    HAL_GPIO_EXTI_Callback(GPIO_Pin);
  }
}

void HAL_GPIO_EXTI_Callback(uint16_t GPIO_Pin)
{
	
	switch(GPIO_Pin)
	{
		case GPIO_PIN_0:
                 // Do somthing
		break;
		case GPIO_PIN_1:
			
		break;
		case GPIO_PIN_2:
			
		break;
		case GPIO_PIN_3:
			
		break;
		case GPIO_PIN_4:
			
		break;
		case GPIO_PIN_5:
			
		break;
		case GPIO_PIN_6:
			
		break;
		case GPIO_PIN_7:
			
		break;
		case GPIO_PIN_8:
			
		break;
		case GPIO_PIN_9:
			
		break;
		case GPIO_PIN_10:
			
		break;
		case GPIO_PIN_11:
			
		break;
		case GPIO_PIN_12:
			
		break;
		case GPIO_PIN_13:
			
		break;
		case GPIO_PIN_14:
			
		break;
		case GPIO_PIN_15:

		break;
			
	}	
}

```

-----------------------------------

The **STM32F407VGT6** microcontroller supports multiple external interrupts through its GPIO pins and EXTI (External Interrupt) peripheral. Here's a breakdown:

### 1. **EXTI Lines:**
   - The STM32F407VGT6 has **16 EXTI lines** (EXTI0 to EXTI15).
   - Each EXTI line can be mapped to one GPIO pin from any GPIO port (e.g., PA0, PB0, PC0 for EXTI0).

### 2. **GPIO Pins as Interrupt Sources:**
   - All GPIO pins can potentially be configured as external interrupt sources, but they need to share the EXTI lines.
   - For example, if EXTI0 is assigned to PA0, it cannot simultaneously be used for PB0 or PC0.

### 3. **Special EXTI Lines:**
   - EXTI16: Connected to the **PVD (Programmable Voltage Detector)**.
   - EXTI17: Connected to the **RTC Alarm**.
   - EXTI18: Connected to the **USB OTG FS Wakeup**.
   - EXTI19: Connected to the **Ethernet Wakeup**.
   - EXTI20: Connected to the **USB OTG HS Wakeup**.

### 4. **Interrupt Priorities:**
   - The NVIC (Nested Vector Interrupt Controller) allows you to configure the priority of these interrupts.
   - You can define priorities for efficient handling in applications with multiple concurrent interrupts.

### Summary:
The STM32F407VGT6 can use **16 EXTI lines** for GPIO-based external interrupts, plus additional lines for specialized peripherals (like PVD, RTC, USB, etc.). If more interrupt sources are needed, techniques like **pin sharing** or using **timer/counter capture inputs** can be employed.

------------------------------

In STM32 microcontrollers, the **preemption priority** and **sub-priority** are used to manage the **Nested Vector Interrupt Controller (NVIC)** priorities for interrupt handling. These concepts determine how interrupts are prioritized and resolved when multiple interrupts occur simultaneously or when an interrupt occurs during the execution of another.

### 1. **Preemption Priority:**
   - **Definition**: Preemption priority defines the **interrupt priority level** that determines if one interrupt can interrupt (preempt) another.
   - **Behavior**: 
     - A lower numerical value indicates a **higher priority**.
     - If an interrupt with a higher preemption priority occurs while a lower priority interrupt is being executed, the higher-priority interrupt will preempt the lower one.
   - **Example**:
     - Interrupt A: Preemption priority 1.
     - Interrupt B: Preemption priority 2.
     - If both interrupts are triggered, Interrupt A will preempt Interrupt B.

### 2. **Sub-Priority:**
   - **Definition**: Sub-priority determines the order of execution **within the same preemption priority level** if multiple interrupts are pending.
   - **Behavior**:
     - If two interrupts have the same preemption priority, the one with the lower sub-priority value will be handled first.
     - Sub-priority **does not affect preemption**; it only resolves priority conflicts at the same preemption level.
   - **Example**:
     - Interrupt A: Preemption priority 1, Sub-priority 0.
     - Interrupt B: Preemption priority 1, Sub-priority 1.
     - Both have the same preemption priority, but Interrupt A will execute first due to its lower sub-priority.

### 3. **Priority Grouping:**
   - The NVIC uses a **priority grouping** scheme to divide the priority levels between preemption priority and sub-priority.
   - Priority grouping determines how many bits are assigned to each type of priority:
     - **Group 0**: All bits for sub-priority, no preemption priority.
     - **Group 4**: Equal bits for preemption and sub-priority.
     - **Group 7**: All bits for preemption priority, no sub-priority.
   - In STM32CubeMX, this can be configured using the **NVIC Priority Group** option.

### 4. **Configuration in STM32CubeMX:**
   - In STM32CubeMX, you can set the **preemption priority** and **sub-priority** for each interrupt in the **NVIC Configuration** section.
   - Example:
     - TIM1 Update Interrupt: Preemption Priority = 0, Sub-priority = 1.
     - USART1 Interrupt: Preemption Priority = 1, Sub-priority = 0.
     - This means the TIM1 interrupt has higher preemption priority and can interrupt the USART1 interrupt.

### 5. **Summary of Effects:**
   - **Preemption Priority**:
     - Controls if an interrupt can interrupt another currently executing interrupt.
   - **Sub-Priority**:
     - Resolves conflicts when two interrupts with the same preemption priority are pending.

By carefully managing these priorities, you can ensure that critical interrupts are handled promptly while maintaining control over the interrupt system's behavior.

-----------------------

In **STM32CubeMX**, the **"Enabled" checkbox** in the NVIC configuration section is used to enable or disable the initialization of interrupt settings for a specific peripheral. 

### What It Does:
When the **Enabled** checkbox for NVIC is selected:
1. **Interrupt Activation**: The interrupt for the selected peripheral is enabled in the **NVIC (Nested Vector Interrupt Controller)**.
2. **Priority Configuration**: STM32CubeMX generates code to configure the preemption priority and sub-priority for the interrupt.
3. **Interrupt Vector**: The interrupt handler function for the peripheral is included in the generated code, making it ready to handle interrupts triggered by the peripheral.

When the **Enabled** checkbox is not selected:
1. The interrupt for that peripheral will **not be enabled in the NVIC**.
2. No priority configuration or interrupt initialization code will be generated for that peripheral.
3. The interrupt handler function for the peripheral will **not be generated**, meaning interrupts from the peripheral won't trigger any response unless manually configured later.

---

### When to Enable NVIC for a Peripheral:
- **Enable** it when:
  - The peripheral needs to generate interrupts, such as a **timer**, **UART**, **ADC**, or **external GPIO interrupts**.
  - You want the interrupt to be handled by an ISR (Interrupt Service Routine).
- **Disable** it when:
  - The peripheral will be polled instead of using interrupts (e.g., manually checking flags in the program).
  - You don't want the peripheral to trigger any interrupt.

---

### Example:

#### Peripheral Configuration: Timer (TIM2)
1. NVIC "Enabled" is **checked**:
   - STM32CubeMX generates:
     - Initialization code for TIM2 in `HAL_TIM_Base_MspInit()`.
     - Configures the interrupt in NVIC (priority and sub-priority).
     - Adds the **TIM2_IRQHandler()** function to handle interrupts.
   - TIM2 can generate interrupts, and the handler will execute when the interrupt is triggered.

2. NVIC "Enabled" is **unchecked**:
   - No code is generated to configure NVIC for TIM2.
   - You can still use TIM2 in **polling mode**, but its interrupts won't work unless you manually configure the NVIC later.

---

### In Summary:
The **Enabled** checkbox in STM32CubeMX for NVIC determines whether the software will configure and handle interrupts for a given peripheral. It ensures that the NVIC is correctly set up for peripherals requiring interrupt-based operation.

--------------------

