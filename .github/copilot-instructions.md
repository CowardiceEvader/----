# Project Guidelines

## Architecture

- 这是一个 STM32F407 机器人固件工程，主分层为：`application/`、`bsp/`、`components/`、`Src/`、`Inc/`。
- 任务与业务逻辑主要在 `application/`；HAL 初始化和中断入口主要在 `Src/`；硬件抽象在 `bsp/`；算法与设备驱动在 `components/`。
- 处理问题时，优先梳理“输入 → 状态机/控制 → 输出”的链路，不要只盯单点函数。

## Agent Routing

- 当问题涉及模块边界、初始化顺序、任务优先级、外设冲突时，优先使用 `embedded-architect`。
- 当问题涉及时钟、串口、CAN、DMA、EXTI、中断、HardFault、死循环时，优先使用 `stm32-debugger`。
- 当问题涉及云台回中、标定、yaw/pitch 限位、IMU 与编码器关系时，优先使用 `gimbal-tuning`。
- 当问题涉及发射流程、遥控输入、摩擦轮、拨弹、热量限制时，优先使用 `shoot-remote`。
- 当不确定该切哪个 agent 时，优先使用 `project-keyword-routing` 做分诊。

## Skill Routing

- 当问题明确是“云台标定检查 / 双 GM6020 标定可行性 / GIMBAL*CALI*\* / 需要输出应改文件与函数列表”时，优先使用 `gimbal-calibration-check` skill。
- 当问题明确是“子弹发射 / 卡弹 / 误连发 / 摩擦轮 / 拨弹 / 热量限制 / SHOOT\_\* 状态机”时，优先使用 `shoot-bullet-diagnosis` skill。
- 当问题提到 genuine GM6020、第二组云台 CAN ID、`0x1FE/0x2FE`、`0x209/0x20A/0x20B`、CAN 重复 ID、云台 genuine 文档对照时，也优先触发 `gimbal-calibration-check`，并联动 `gimbal-tuning` 或 `stm32-debugger`。
- skill 需要与 agent 配合时，优先组合：
  - `gimbal-calibration-check` + `gimbal-tuning`
  - `gimbal-calibration-check` + `stm32-debugger`
  - `shoot-bullet-diagnosis` + `shoot-remote`
  - `shoot-bullet-diagnosis` + `stm32-debugger`

## Real-time Context Sync

- 每次调用 agent 或分析问题时，都以当前工作区的最新代码为准，不依赖旧结论。
- 每次调用 skill 时，也必须先读取当前工作区最新代码，再执行 skill 内的检查流程。
- 优先读取用户当前正在编辑的文件、用户明确提到的文件，以及与问题最直接相关的链路文件。
- 如果发现当前实现与历史索引、注释、已有路由说明不一致，要明确指出“当前代码已变化”。
- 默认不要自动改写 agent 定义文件；只有用户明确要求维护这些自定义文件时才更新它们。

## Conventions

- 回答嵌入式问题时尽量引用真实文件路径、函数名、宏名。
- 对 STM32 问题优先排查：初始化顺序、NVIC 优先级、DMA 状态、回调是否闭环、状态机切换条件。
- 对控制问题优先排查：输入来源、模式切换、反馈更新、限位/符号、PID 输出链。
- 对发射问题优先排查：禁射条件、热量限制、遥控触发、微动开关、拨弹堵转反转策略。
