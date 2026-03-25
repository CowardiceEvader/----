# STM32F407 哨兵项目关键词路由说明（Skill 引用）

- 看到 `GIMBAL_CALI_*`、`INIT_YAW_SET`、`motor_ecd_to_angle_change`、`absolute_angle_set`：优先云台标定检查。
- 看到 `USART3_IRQHandler`、`HAL_CAN_RxFifo0MsgPendingCallback`、`DMA2_Stream2_IRQHandler`：必要时联动 `stm32-debugger`。
- 看到模块边界、任务优先级、双云台结构不完整：必要时联动 `embedded-architect`。
- 若用户问题是“标定失败、回中异常、双 GM6020 能不能标定”，优先触发本 skill。
