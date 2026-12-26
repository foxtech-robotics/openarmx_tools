# openarmx_ik_control_panel

[中文版](README_CN.md) | [Technical Reference (EN)](REFERENCE.md) | [技术详解 (CN)](REFERENCE_CN.md)

**Version**: `V6.1`

## Package Overview

`openarmx_ik_control_panel` is a lightweight RViz2 plugin (`openarmx_ik_control_panel/IkControlPanel`) that toggles the latched IK force-enable override flag for `openarmx_teleop_vr`. It does not perform inverse kinematics or publish joint commands; it exclusively publishes a `TransientLocal` Boolean state on `openarmx_teleop_vr/ik_enable_override`.

## Key Capabilities

- **Single-Click Override Toggle**: Clear 24×24 LED indicator and toggle button (`OFF` in red, `ON` in green) displaying live override status (`IK override: OFF` / `IK override: ON`).
- **Latched State Publication**: Uses `KeepLast(1)` + `Reliable` + `TransientLocal` QoS so late-joining teleoperation nodes immediately receive the current override state.
- **Mandatory Startup Safety Interlock**: Always initializes to `OFF` and explicitly ignores any saved `ON` value when loading `.rviz` files, preventing unintended IK activation on startup.

## Quick Start

### 1. Build

```bash
source /opt/ros/humble/setup.bash
colcon build --packages-select openarmx_ik_control_panel --parallel-workers 2
source install/setup.bash
```

### 2. Load in RViz2

1. Launch RViz2.
2. Select **Panels → Add New Panel**.
3. Choose **`openarmx_ik_control_panel/IkControlPanel`** and click **OK**.
4. Verify the indicator starts in `OFF` (red) before clicking the button to toggle VR IK force-enable.

## Key Interface Summary

| Item | Value |
| --- | --- |
| RViz Plugin Class | `openarmx_ik_control_panel/IkControlPanel` |
| Published Topic | `openarmx_teleop_vr/ik_enable_override` (`std_msgs/msg/Bool`) |
| QoS | `KeepLast(1)`, `Reliable`, `TransientLocal` |
| Startup State | Always `false` (`OFF`) — never auto-enabled from `.rviz` |

For detailed architecture, startup safety behavior, and build configuration, see [REFERENCE.md](REFERENCE.md).

---

## 📞 Contact Us
### FOXTECH
| Contact | Information |
|---------|------|
| 📧 Email | support1@foxtechrobot.com |
| 📱 Phone / WhatsApp | +86 186 9812 6104 |
| 📍 Address | No.1 Plant, HIGHLAND Industrial Park, No.35 Cai Zhi Road, Xuefu Industrial Zone, Xiqing District, Tianjin,China. |
| 👤 Contact Person | Anni Zhang |
| 🛒 Get it | [Buy Now](https://store.foxtech.com/agility-a2-dual-arm-robotic-research-platform/?utm_source=github&utm_medium=foxtech-robotics&utm_campaign=agility-Robotic-Arm) ・ [Learn More](https://www.foxtechrobotics.com/agility-a2-dual-arm-robotic-research-platform-based-on-the-openarm.html?utm_source=github&utm_medium=foxtech-robotics&utm_campaign=agility-Robotic-Arm) |
