# STM32F407 哨兵项目关键词路由说明（Skill 引用）

- 看到 `SHOOT_*`、`trigger_motor_turn_back`、`PRESS_LONG_TIME`、`BLOCK_TIME`：优先子弹发射排障。
- 看到 `USART3_IRQHandler`、`UART_FLAG_IDLE`、`DBUS_TOE`：必要时联动 `stm32-debugger`。
- 看到 `gimbal_cmd_to_shoot_stop()`、整机模式耦合、资源冲突：必要时联动 `embedded-architect`。
- 若用户问题是“不出弹、卡弹、误连发、摩擦轮不转”，优先触发本 skill。
