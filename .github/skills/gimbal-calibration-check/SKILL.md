---
name: gimbal-calibration-check
description: "专门检查 STM32F407 哨兵项目的云台标定、云台回中、GIMBAL_CALI_*、GM6020、yaw/pitch 标定失败、双 GM6020 标定可行性。适用于输入云台报错现象、GM6020 电调/CAN ID 信息，并输出需要修改的文件列表、函数列表，以及当前代码下 2 个 GM6020 是否能成功标定。"
argument-hint: "输入云台标定现象、报错日志、2个GM6020的CAN/电调ID，以及你怀疑的相关文件"
user-invocable: true
---

# 云台标定检查 Skill

## 何时使用

- 云台无法回中、回中方向错、标定卡住、标定后角度漂移。
- 看到 `GIMBAL_CALI_START_STEP`、`GIMBAL_CALI_END_STEP`、`cmd_cali_gimbal_hook`、`set_cali_gimbal_hook`、`motor_ecd_to_angle_change`。
- 需要判断 **当前 2 个 GM6020 是否能在现有代码下完成成功标定**。
- 需要输出“应该改哪些文件、哪些函数”。

## 调用前先同步项目背景

先阅读以下参考资料：

- [项目总览](./references/README.md)
- [关键词路由说明](./references/project-keyword-routing.md)

如果问题明显偏底层中断/DMA/CAN，不要硬扛，优先配合 `stm32-debugger`；如果偏结构设计和双云台模块边界，配合 `embedded-architect`。

## 输入要求

尽量从用户输入中提取：

- 云台标定报错信息或现象描述
- 当前编辑文件 / 最近修改文件
- 2 个 GM6020 的 CAN ID / 电调 ID / 接线信息
- 是否是单云台还是双云台 / 双轴双 GM6020 方案

## 检查流程

1. **确认当前代码版本**
   - 以当前工作区最新代码为准。
   - 优先读取：`application/gimbal_task.c`、`application/gimbal_behaviour.c`、`application/calibrate_task.c`、`application/CAN_receive.c`、`application/gimbal_task.h`。
   - 如果现状与参考说明不一致，明确说明“当前代码已变化”。

2. **确认标定主链是否闭环**
   - 检查 `calibrate_task.c` 中是否能触发 `cali_gimbal_hook()`。
   - 检查 `cmd_cali_gimbal_hook()` 是否真的推进 `gimbal_control.gimbal_cali.step`。
   - 检查 `gimbal_behaviour.c` 中 `GIMBAL_CALI` 分支是否激活，并能驱动 `gimbal_cali_control()`。
   - 检查 `gimbal_task.c` 中反馈是否来自 IMU + 电机编码器，且 `CAN_cmd_gimbal()` 真实输出。

3. **检查 GM6020 反馈与 ID 映射**
   - 核对 `CAN_receive.h` / `CAN_receive.c` 中主云台和第二组云台的 CAN ID。
   - 对照 genuine GM6020 文档核对以下规则：
   - 反馈 ID：`0x205 ~ 0x20B`（对应电机 ID 1~7）
   - 电压控制组 ID：`0x1FF`（ID1~4）、`0x2FF`（ID5~7）
   - 电流控制组 ID：`0x1FE`（ID1~4）、`0x2FE`（ID5~7）
   - 反馈帧格式：`0x204 + 驱动器 ID`，数据域包含机械角度、转速、实际转矩电流、温度
   - 如果用户现场实测与文档不一致（例如当前电机/固件只对 `0x2FF` 有响应），优先以**当前电机真实行为**为准，并把主云台 active ID 改到正在使用的那一组，而不是继续折腾未接入主循环的 dual 结构。
   - 确认电机反馈是否被正确写入对应 `motor_measure_t` 槽位。
   - 如果是 2 个 GM6020 方案，确认是否是“单云台 yaw+pitch”还是“额外一套 dual yaw/pitch”。
   - 如果 `HAL_CAN_RxFifo0MsgPendingCallback()` 仍使用 `StdId - 0x201` 这种线性偏移映射，要特别警惕 second-gimbal 的语义 ID 和实际槽位错位。

4. **专门判断双 GM6020 标定是否可行**
   - 必查这些信号：
     - `get_yaw_gimbal_dual_motor_measure_point()`
     - `get_pitch_gimbal_dual_motor_measure_point()`
     - `set_cali_gimbal_dual_hook()`
     - `cmd_cali_gimbal_dual_hook()`
     - 双云台 `gimbal_dual_*` 控制环和行为状态机是否仍被注释
   - 如果双云台标定结构、校准字段或控制分支被注释/未接入主循环，应直接判定：
     - **当前代码下 2 个 GM6020 不能完整成功标定**
   - 如果只是单云台的 2 个 GM6020（yaw + pitch），则继续判断主链是否完整。

5. **输出修改点**
   - 给出需要修改的文件列表。
   - 给出需要修改的函数列表。
   - 给出“最小可行改法”和“为什么必须改”。

## 当前仓库的默认判定规则

若当前代码仍保持以下特征，应优先给出负面结论：

- `gimbal_cali_t` 里双云台校准字段被注释。
- `cmd_cali_gimbal_dual_hook()` 被注释或未接入。
- `gimbal_behaviour.c` 中双云台模式切换/控制逻辑被注释。
- `gimbal_task.c` 中双云台反馈/控制链没有真正进入主控制循环。
- `set_cali_gimbal_dual_hook()` 错误写回主云台结构而不是 dual 结构。
- genuine GM6020 second-gimbal 发送函数仍沿用错误的组 ID（`0x2FF` 电压控制）或错误的发送 header/data buffer。

只要命中以上任意关键断点，就应明确说明：

> 当前工程虽然保留了双云台/第二组 GM6020 的部分 CAN ID 和结构体痕迹，但**还没有形成完整可标定闭环**。

## genuine GM6020 文档速查（仅保留和本仓库最相关的 CAN 信息）

- 反馈 ID 与驱动器 ID 对应：
  - ID1~ID4 → `0x205 ~ 0x208`
  - ID5~ID7 → `0x209 ~ 0x20B`
- 电流控制时：
  - 第一组使用 `0x1FE`
  - 第二组使用 `0x2FE`
- 电压控制时：
  - 第一组使用 `0x1FF`
  - 第二组使用 `0x2FF`
- 反馈数据域：
  - `DATA[0:1]` 机械角度 `ecd`
  - `DATA[2:3]` 转速 `rpm`
  - `DATA[4:5]` 实际转矩电流
  - `DATA[6]` 温度
  - `DATA[7]` 空
- 文档里明确提示：橙灯每隔 1 秒闪 2 次表示 **CAN 总线上存在重复 ID**。
- 若当前工程已经去掉第一套云台、只保留一套主云台，而主控制链仍调用 `get_yaw_gimbal_motor_measure_point()` / `get_pitch_gimbal_motor_measure_point()` / `CAN_cmd_gimbal()`，那么**最小可行改法通常是直接改主云台 ID 与主发送组号**，而不是去补 dual 标定流程。

## 输出格式

请严格按以下格式输出：

### 1. 现象判断

- 用一句话概括问题属于：标定入口问题 / 反馈问题 / 控制输出问题 / 双 GM6020 结构不完整。

### 2. 需要检查或修改的文件

- 列出文件路径
- 每个文件一句用途说明

### 3. 需要检查或修改的函数

- 列出函数名
- 每个函数一句为什么相关

### 4. 当前 2 个 GM6020 能否成功标定

- 只输出：`能` / `不能` / `条件性可行`
- 然后给出 2~5 条依据

### 5. 最小修改建议

- 按优先级列出 1、2、3

### 6. 推荐联动 agent

- 如果偏底层：`stm32-debugger`
- 如果偏结构：`embedded-architect`
- 如果确认是云台参数/标定：`gimbal-tuning`
