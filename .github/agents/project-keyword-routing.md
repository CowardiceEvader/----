# STM32F407 哨兵项目关键词路由说明

这份说明用于日常排障时快速判断应该切到哪个 custom agent。

## 快速路由

### 切到 `embedded-architect`

适用场景：工程结构、任务拆分、模块耦合、外设资源冲突、初始化路径梳理。

高频关键词：

- `toe_is_error`
- `detect_hook`
- `MX_FREERTOS_Init`
- `osThreadDef`
- `osThreadCreate`
- `SystemClock_Config`
- `MX_CAN1_Init` / `MX_CAN2_Init`
- `DMA` / `EXTI` / `NVIC`
- “模块边界” / “资源冲突” / “任务优先级” / “初始化顺序”

### 切到 `stm32-debugger`

适用场景：硬件无响应、中断不进、DMA 不工作、串口/CAN 故障、HardFault。

高频关键词：

- `USART3_IRQHandler`
- `UART_FLAG_IDLE`
- `HAL_CAN_RxFifo0MsgPendingCallback`
- `HAL_CAN_AddTxMessage`
- `HAL_GPIO_EXTI_Callback`
- `DMA2_Stream2_IRQHandler`
- `HardFault_Handler`
- `BusFault_Handler`
- `UsageFault_Handler`
- “启动卡死” / “中断不进” / “CAN 无反馈” / “串口异常” / “死循环”

### 切到 `gimbal-tuning`

适用场景：云台回中、零位、偏置、限位、标定、方向和 PID 行为异常。

高频关键词：

- `GIMBAL_CALI_START_STEP`
- `GIMBAL_CALI_END_STEP`
- `INIT_YAW_SET`
- `INIT_PITCH_SET`
- `gimbal_behaviour_mode_set`
- `gimbal_feedback_update`
- `motor_ecd_to_angle_change`
- `absolute_angle_set`
- `relative_angle_set`
- `YAW_TURN` / `PITCH_TURN`
- “回中异常” / “漂移” / “抖动” / “标定失败” / “yaw反向” / “pitch限位”

对应 skill：`gimbal-calibration-check`

### 切到 `shoot-remote`

适用场景：不出弹、连发异常、摩擦轮、拨弹、遥控/鼠标触发、热量限制。

高频关键词：

- `SHOOT_STOP`
- `SHOOT_READY_FRIC`
- `SHOOT_READY_BULLET`
- `SHOOT_BULLET`
- `SHOOT_CONTINUE_BULLET`
- `PRESS_LONG_TIME`
- `BLOCK_TIME`
- `trigger_motor_turn_back`
- `shoot_set_mode`
- `get_shoot_heat0_limit_and_heat0`
- “不出弹” / “卡弹” / “误连发” / “摩擦轮不转” / “鼠标左键无效” / “热量限制”

对应 skill：`shoot-bullet-diagnosis`

## 常见二义性处理

- 如果看到 `toe_is_error(DBUS_TOE)`：
  - 先看是否是遥控掉线导致的业务停机；发射问题优先 `shoot-remote`，系统性掉线排查优先 `stm32-debugger`。
- 如果看到 `GIMBAL_CALI_*` 同时伴随 IMU 不更新：
  - 主分析用 `gimbal-calibration-check` 或 `gimbal-tuning`，底层中断/DMA 辅助用 `stm32-debugger`。
- 如果看到 `CAN_cmd_gimbal()` 但问题是整机结构与消息分配：
  - 优先 `embedded-architect`。
- 如果看到 `SHOOT_*` 和 `USART3_IRQHandler` 同时出现：
  - 先 `shoot-bullet-diagnosis` 或 `shoot-remote` 判断状态机，再 `stm32-debugger` 检查遥控输入链。

## 文件级速查

- 云台主线：`application/gimbal_task.c`、`application/gimbal_behaviour.c`
- 发射主线：`application/shoot.c`、`application/remote_control.c`
- CAN 主线：`application/CAN_receive.c`、`bsp/boards/bsp_can.c`
- IMU 主线：`application/INS_task.c`
- 中断入口：`Src/stm32f4xx_it.c`
- 系统初始化：`Src/main.c`、`Src/freertos.c`
