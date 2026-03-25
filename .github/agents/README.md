# STM32F407 哨兵项目 Agents 总览

这份文档是 `.github/agents/` 的总入口，帮助你快速决定当前问题该找哪个 agent。

## 先看谁

| 问题类型                             | 推荐 agent                | 典型关键词                                                   |
| ------------------------------------ | ------------------------- | ------------------------------------------------------------ |
| 工程结构、任务耦合、资源分配         | `embedded-architect`      | `toe_is_error`、`MX_FREERTOS_Init`、任务优先级、资源冲突     |
| 启动卡死、中断/DMA/CAN/UART 异常     | `stm32-debugger`          | `USART3_IRQHandler`、`HardFault_Handler`、`HAL_CAN_*`        |
| 云台回中、漂移、标定、yaw/pitch 方向 | `gimbal-tuning`           | `GIMBAL_CALI_*`、`motor_ecd_to_angle_change`、`INIT_YAW_SET` |
| 发射、拨弹、摩擦轮、遥控触发         | `shoot-remote`            | `SHOOT_*`、`trigger_motor_turn_back`、`shoot_set_mode`       |
| 不确定该找谁                         | `project-keyword-routing` | 关键词分诊、当前文件路由、跨模块问题                         |

## Agents 列表

### `embedded-architect`

- 关注：模块边界、初始化顺序、任务与中断资源映射。
- 常看文件：`Src/main.c`、`Src/freertos.c`、`Src/stm32f4xx_it.c`、`application/CAN_receive.c`。

### `stm32-debugger`

- 关注：时钟、CAN、串口、DMA、EXTI、优先级、死循环。
- 常看文件：`Src/can.c`、`Src/usart.c`、`Src/stm32f4xx_it.c`、`application/remote_control.c`、`application/INS_task.c`。

### `gimbal-tuning`

- 关注：云台零位、标定、限位、IMU/编码器一致性、控制模式切换。
- 常看文件：`application/gimbal_task.c`、`application/gimbal_behaviour.c`、`application/calibrate_task.c`、`application/INS_task.c`。

### `shoot-remote`

- 关注：摩擦轮、拨弹电机、热量限制、鼠标/遥控触发链路。
- 常看文件：`application/shoot.c`、`application/remote_control.c`、`application/gimbal_behaviour.c`、`application/referee.c`。

### `project-keyword-routing`

- 关注：根据当前问题、当前文件、当前关键词，把问题路由到最适合的 agent。
- 适合：你只知道“哪里不对”，但还没确定应该找谁的时候。

## 使用建议

- 如果你已经知道问题域，直接切到对应 agent。
- 如果问题跨越多个模块，先用 `project-keyword-routing` 分诊，再深入专项 agent。
- 如果当前代码刚改过，优先让 agent 重新读取当前文件，而不是依赖之前的上下文。

## 相关文件

- 路由规则：`project-keyword-routing.md`
- 各 agent 定义：`*.agent.md`

## 配套 Skills

- `.github/skills/gimbal-calibration-check/SKILL.md`
  - 适合：云台标定失败、双 GM6020 可行性判断、输出需改文件/函数列表
- `.github/skills/shoot-bullet-diagnosis/SKILL.md`
  - 适合：子弹发射、卡弹、误连发、摩擦轮与拨弹排障

推荐组合：

- 云台标定问题：先 `gimbal-calibration-check`，再深入 `gimbal-tuning`
- 发射问题：先 `shoot-bullet-diagnosis`，再深入 `shoot-remote`
- 若怀疑中断/DMA/CAN 链路异常：联动 `stm32-debugger`
