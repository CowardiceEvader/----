---
name: shoot-bullet-diagnosis
description: "专注 STM32F407 哨兵项目的子弹发射、摩擦轮、拨弹电机、热量限制、遥控/鼠标触发、SHOOT_* 状态机、卡弹与误连发排查。适用于输入发射现象后，输出相关文件、关键函数、状态机断点和建议排查路径。"
argument-hint: "输入不出弹/卡弹/误连发/摩擦轮不转/鼠标或遥控触发异常等现象"
user-invocable: true
---

# 子弹发射排障 Skill

## 何时使用

- 不出弹、卡弹、误连发、摩擦轮不转、遥控下拨无效、鼠标左键无效。
- 看到 `SHOOT_STOP`、`SHOOT_READY_FRIC`、`SHOOT_BULLET`、`trigger_motor_turn_back`、`get_shoot_heat0_limit_and_heat0`。
- 需要快速判断发射问题出在：输入、状态机、微动开关、热量限制、拨弹电机、还是禁射条件。

## 调用前先同步项目背景

先阅读以下参考资料：

- [项目总览](./references/README.md)
- [关键词路由说明](./references/project-keyword-routing.md)

如果更像遥控 DMA / UART 空闲中断问题，联动 `stm32-debugger`；如果涉及整机模式与禁射耦合，联动 `embedded-architect` 或 `shoot-remote` agent。

## 输入要求

尽量提取以下信息：

- 发射现象描述（单发失败 / 连发异常 / 摩擦轮不启动 / 卡弹）
- 遥控开关位置、鼠标左右键是否有效
- 当前编辑文件 / 最近改动文件
- 裁判系统是否在线、热量是否超限
- 是否伴随 `DBUS_TOE`、`REFEREE_TOE`、云台无力等状态

## 检查流程

1. **确认当前工作区状态**
   - 以当前工作区最新代码为准。
   - 优先读取：`application/shoot.c`、`application/shoot.h`、`application/remote_control.c`、`application/gimbal_behaviour.c`、`application/CAN_receive.c`。
   - 若当前代码和索引不一致，明确说明“当前代码已变化”。

2. **先查触发输入是否成立**
   - 遥控开关：`SHOOT_RC_MODE_CHANNEL`
   - 鼠标输入：`press_l` / `press_r`
   - 微动开关：`BUTTEN_TRIG_PIN`
   - 掉线相关：`toe_is_error(DBUS_TOE)`

3. **再查状态机迁移是否闭环**
   - `SHOOT_STOP`
   - `SHOOT_READY_FRIC`
   - `SHOOT_READY_BULLET`
   - `SHOOT_READY`
   - `SHOOT_BULLET`
   - `SHOOT_CONTINUE_BULLET`
   - `SHOOT_DONE`
   - 必须指出卡在哪个状态、因为什么条件没跳转。

4. **检查拨弹与卡弹反转逻辑**
   - `shoot_feedback_update()` 是否正确更新转速、角度、按键计时。
   - `trigger_motor_turn_back()` 是否由于速度判定错误导致一直反转或不动作。
   - `shoot_bullet_control()` 是否正确推进单发角度。

5. **检查禁射与热量限制**
   - `get_shoot_heat0_limit_and_heat0()`
   - `gimbal_cmd_to_shoot_stop()`
   - `toe_is_error(REFEREE_TOE)`
   - 必须明确说明：是热量限制、云台禁射、掉线停射，还是纯状态机问题。

## 输出格式

### 1. 现象归类

- 输入问题 / 状态机问题 / 拨弹电机问题 / 热量限制 / 禁射问题

### 2. 相关文件

- 列出要看的文件路径
- 每个文件一句用途

### 3. 关键函数

- 列出函数名
- 每个函数一句用途

### 4. 当前最可能断点

- 列出 Top 3 根因

### 5. 最小排查顺序

- 先查什么
- 再查什么
- 最后查什么

### 6. 推荐联动 agent

- 发射专项深入：`shoot-remote`
- 串口/遥控链异常：`stm32-debugger`
- 整机模式耦合：`embedded-architect`
