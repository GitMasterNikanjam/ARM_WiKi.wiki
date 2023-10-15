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