# openarmx_ik_control_panel — 技术详解

[English Reference](REFERENCE.md) | [功能包简介 (CN)](README_CN.md) | [Package Overview (EN)](README.md)

**版本**：`V6.1`

## 1. 核心架构与运行机制

`openarmx_ik_control_panel` 实现了继承自 `rviz_common::Panel` 的插件类 `openarmx_ik_control_panel::IkControlPanel`（版本 `V6.1`，构建类型 `ament_cmake`，许可证 `CC-BY-NC-SA-4.0`）。

### 1.1 插件与节点模型

- **插件导出**：通过 `plugins/plugin_description.xml` 导出库 `openarmx_ik_control_panel`，插件类名 `openarmx_ik_control_panel/IkControlPanel`。
- **内部 ROS 2 节点**：持有独立节点 `rclcpp::Node("openarmx_ik_control_panel_node")`，通过 10 Hz（`100 ms`）Qt 定时器驱动 `SingleThreadedExecutor`。

### 1.2 启动安全联锁机制

- 成员变量 `ik_enabled_` 初始恒为 `false`。
- `onInitialize()` 立即向 `openarmx_teleop_vr/ik_enable_override` 发布 `Bool(data=false)`。
- 尽管 `save()` 会将 `ik_enabled` 写入 `.rviz` 配置文件，但 `load()` 显式忽略存储值并强制调用 `setEnabledState(false)`，确保从历史 RViz 布局启动时绝不会自动开启 VR IK 强制使能。

## 2. ROS 2 接口详解

| 方向 | 话题名称 | 消息类型 | QoS 配置 | 说明 |
| --- | --- | --- | --- | --- |
| 发布 | `openarmx_teleop_vr/ik_enable_override` | `std_msgs/msg/Bool` | `KeepLast(1)`、`Reliable`、`TransientLocal` | 相对名称（根命名空间下为 `/openarmx_teleop_vr/ik_enable_override`） |

本包不订阅话题，也不调用服务、Action 或读写 ROS 参数。

## 3. 构建与测试

- **测试配置**：启用 `BUILD_TESTING` 时运行 `ament_lint_auto`（已关闭 `copyright`、`cpplint`、`uncrustify` 规则），无独立单元测试用例。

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
