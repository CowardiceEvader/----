# STM32F407 哨兵项目总览（Skill 引用）

- 工程主分层：`application/`、`bsp/`、`components/`、`Src/`、`Inc/`。
- 云台主链重点文件：`application/gimbal_task.c`、`application/gimbal_behaviour.c`、`application/calibrate_task.c`、`application/CAN_receive.c`、`application/INS_task.c`。
- 初始化入口：`Src/main.c`、`Src/freertos.c`。
- 中断入口：`Src/stm32f4xx_it.c`。
- 处理问题时，优先梳理“输入 → 状态机/控制 → 输出”的链路。
