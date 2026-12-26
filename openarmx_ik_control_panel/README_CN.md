# openarmx_ik_control_panel

[English](README.md) | [技术详解 (CN)](REFERENCE_CN.md) | [Technical Reference (EN)](REFERENCE.md)

**版本**：`V6.1`

## 功能包简介

`openarmx_ik_control_panel` 是面向 `openarmx_teleop_vr` 的轻量级 RViz2 控制面板插件（`openarmx_ik_control_panel/IkControlPanel`），用于切换 VR 遥操作 IK 强制使能覆盖标志。本插件本身不执行逆运动学求解，也不发布关节指令，仅在 `openarmx_teleop_vr/ik_enable_override` 上发布锁存的布尔状态。

## 核心特性

- **一键状态切换与指示**：提供 24×24 LED 状态指示灯（红灯为关闭、绿灯为开启）及单按钮开关（`ik逆解开始` / `ik逆解结束`），直观显示当前覆盖状态（`IK override: OFF` / `ON`）。
- **状态锁存（TransientLocal）**：采用 `KeepLast(1)`、`Reliable`、`TransientLocal` QoS 发布，确保后启动的遥操作节点可立即获取最新覆盖状态。
- **启动强制安全联锁**：初始化时始终为 `OFF`，且加载 `.rviz` 配置时强制忽略历史保存的开启状态，杜绝启动即误触发 IK 跟随。

## 快速开始

### 1. 编译

```bash
source /opt/ros/humble/setup.bash
colcon build --packages-select openarmx_ik_control_panel --parallel-workers 2
source install/setup.bash
```

### 2. 在 RViz2 中加载

1. 启动 RViz2。
2. 点击 **Panels → Add New Panel**。
3. 选择 **`openarmx_ik_control_panel/IkControlPanel`** 并点击 **OK**。
4. 确认面板初始处于 `OFF`（红色）状态后，再按需点击切换 VR 遥操作 IK 强制使能。

## 关键接口一览

| 项目 | 说明 |
| --- | --- |
| RViz 插件类 | `openarmx_ik_control_panel/IkControlPanel` |
| 发布话题 | `openarmx_teleop_vr/ik_enable_override`（`std_msgs/msg/Bool`） |
| QoS 配置 | `KeepLast(1)`、`Reliable`、`TransientLocal` |
| 启动初始状态 | 恒为 `false`（`OFF`），不从 `.rviz` 自动恢复开启 |

关于内部执行模型、安全联锁机制及测试说明，请参阅 [REFERENCE_CN.md](REFERENCE_CN.md)。

---

## 📞 联系我们

### FOXTECH

| 联系方式 | 信息 |
|---------|------|
| 📧 邮箱 | support1@foxtechrobot.com |
| 📱 电话 / WhatsApp | +86 186 9812 6104 |
| 📍 地址 | 天津市西青区・国家级自主创新示范区（华苑科技园） |
| 👤 联系人 | 张女士 |
| 🛒 获取 | [购买](https://store.foxtech.com/agility-a2-dual-arm-robotic-research-platform/?utm_source=github&utm_medium=foxtech-robotics&utm_campaign=agility-Robotic-Arm) ・ [了解更多](https://www.foxtechrobotics.com/agility-a2-dual-arm-robotic-research-platform-based-on-the-openarm.html?utm_source=github&utm_medium=foxtech-robotics&utm_campaign=agility-Robotic-Arm) |
