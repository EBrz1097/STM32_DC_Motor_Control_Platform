# Phase 1 - DC Motor PWM Direction Control with STM32F103 and L298N

## Project Title
Embedded Motor Control Platform using STM32 for Robotic Actuation

## Phase Objective
The objective of this phase is to drive a 12V DC gear motor using an STM32F103C8T6 microcontroller and an L298N motor driver.  
This phase includes:

- PWM generation
- Motor direction control
- Practical duty cycle testing
- Initial validation of motor actuation platform

---

## Hardware Used

- STM32F103C8T6 (Blue Pill)
- ST-Link V2
- 12V DC gear motor with quadrature encoder
- L298N motor driver
- 4S Li-ion battery pack
- Windows PC
- STM32CubeMX
- Keil MDK-ARM

---

## Pin Configuration

| Function | STM32 Pin | Driver Pin |
|----------|-----------|------------|
| PWM Output | PA8 (TIM1_CH1) | ENA |
| Direction 1 | PB0 | IN1 |
| Direction 2 | PB1 | IN2 |
| Ground | GND | GND |

---

## Power Connections

| Source | Destination |
|--------|-------------|
| Battery + | L298N +12V / Vs |
| Battery - | L298N GND |
| STM32 GND | L298N GND |
| Motor terminal 1 | L298N OUT1 |
| Motor terminal 2 | L298N OUT2 |

---

## Important Notes

- The ENA jumper on L298N must be removed for PWM control from STM32.
- All grounds must be common.
- Initial PWM frequency of 10kHz was tested, but the motor showed weak startup behavior.
- Practical testing showed better performance at 1kHz PWM frequency.
- This project will continue using the experimentally validated 1kHz PWM setting.

---

## Clock Configuration

- External crystal: 8 MHz
- System clock: 72 MHz

---

## PWM Configuration

### Final selected PWM settings
- Timer: TIM1 Channel 1
- PWM pin: PA8
- Prescaler: 71
- ARR: 999
- PWM frequency: 1 kHz

### Duty scale
- 200 = 20%
- 400 = 40%
- 600 = 60%

---

## Direction Logic

### Forward
- IN1 = 1
- IN2 = 0

### Reverse
- IN1 = 0
- IN2 = 1

### Stop
- IN1 = 0
- IN2 = 0
- PWM = 0

---

## Main Functions
```c
void Motor_Set(int16_t val)
{
	if(val>1000) val=1000;
	
	if(val>=0)
	{
		HAL_GPIO_WritePin(IN1_GPIO_Port, IN1_Pin, GPIO_PIN_SET);
		HAL_GPIO_WritePin(IN2_GPIO_Port, IN2_Pin, GPIO_PIN_RESET);
	}else
	{
		HAL_GPIO_WritePin(IN1_GPIO_Port, IN1_Pin, GPIO_PIN_RESET);
		HAL_GPIO_WritePin(IN2_GPIO_Port, IN2_Pin, GPIO_PIN_SET);
		val = -val;
	}
	__HAL_TIM_SET_COMPARE(&htim1, TIM_CHANNEL_1, val);
}

---

## Test Procedure

The following sequence was used for validation:

1. Rotate motor forward with duty = 200
2. Increase duty to 400
3. Increase duty to 600
4. Stop motor
5. Rotate motor in reverse
6. Repeat duty variation
7. Stop motor again

---

## Test Results

### Observations
- At 10kHz PWM, the motor had weak startup torque.
- At low duty cycles (20% and 40%) the motor did not start properly.
- At 60% duty, the motor rotated slowly and with difficulty.
- After reducing PWM frequency to 1kHz, the motor operated correctly.
- Motor direction control worked correctly.
- Duty variation produced visible speed changes.

### Conclusion
Phase 1 was successfully completed.  
The motor drive platform is functional and ready for encoder integration in Phase 2.

---

## Engineering Notes

L298N is not an ideal modern motor driver due to voltage drop and losses, but it is acceptable for educational and prototyping purposes.  
The selected PWM frequency was based on practical motor behavior rather than theoretical assumption, which is the correct engineering approach.

---

## Next Phase

Phase 2: Encoder Reading and Speed/Position Measurement using STM32 Timer Encoder Mode