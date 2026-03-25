# STM32F407 哨兵项目总览（Skill 引用）

- 发射主链重点文件：`application/shoot.c`、`application/shoot.h`、`application/remote_control.c`、`application/gimbal_behaviour.c`、`application/CAN_receive.c`。
- 热量和裁判系统：`application/referee.c`、`application/referee_usart_task.c`。
- 中断和遥控输入入口：`application/remote_control.c`、`Src/stm32f4xx_it.c`。
- 排障时优先梳理“输入 → 状态机 → 电机输出 → 禁射条件”。
