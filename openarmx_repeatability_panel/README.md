# openarmx_repeatability_panel

[中文版](README_CN.md) | [Technical Reference (EN)](REFERENCE.md) | [技术详解 (CN)](REFERENCE_CN.md)

**Version**: `V6.1`

## Package Overview

`openarmx_repeatability_panel` is an RViz2 plugin (`openarmx_repeatability_panel/RepeatabilityPanel`) for joint-space pose recording, single-pose execution, multi-cycle automated sequence testing, and CSV experiment logging on OpenArmX (J1–J7, supporting both bimanual and standalone single-arm URDFs). It dispatches 2-point quintic-checked `FollowJointTrajectory` goals and enforces stationarity, URDF joint/velocity limits, and per-arm `TorqueGuardStatus` interlocks.

## Key Capabilities

- **Pose Recording & Management**: Captures measured J1–J7 joint angles after verifying arm stationarity (`<= 0.05°` excursion over `>= 95%` of `settling_s`), and provides dedicated `Move to Pose`, `Rename`, `Update Pose`, and `Delete` actions (clicking a pose tile selects it; clicking **Move to Pose** initiates confirmation-gated motion).
- **Automated Multi-Cycle Sequences**: Build ordered `move` and `wait` steps with repeat counts (`1–10000`), live progress bar, inter-step settling wait, and targeted cancellation of the panel's own active goal handle.
- **Strict Kinematic & Safety Guards**: Validates URDF hard/soft limits, quintic peak velocity and acceleration bounds (never silently stretches duration), joint-state freshness, in-flight watchdogs, and per-arm torque-guard interlocks.
- **Atomic YAML & CSV Logging**: Automatically saves poses/sequences to `~/.config/openarmx/repeatability/repeatability_panel.yaml` and appends every motion record (`target_rad`, `actual_rad`, `error_rad`, timestamps, result) to `repeatability_panel_log.csv` with one-click CSV export.
- **Ready-to-Use RViz Preset**: Installs `config/repeatability.rviz` preloaded with `RobotModel` and `RepeatabilityPanel`.

## Quick Start

### 1. Build

```bash
source /opt/ros/humble/setup.bash
colcon build --packages-select openarmx_repeatability_panel --parallel-workers 2
source install/setup.bash
```

### 2. Launch with Preconfigured RViz Layout

```bash
rviz2 -d "$(ros2 pkg prefix openarmx_repeatability_panel)/share/openarmx_repeatability_panel/config/repeatability.rviz"
```

Or add **`openarmx_repeatability_panel/RepeatabilityPanel`** manually via **Panels → Add New Panel** in RViz2.

## Key Settings & Defaults

| Setting | Range | Default | Description |
| --- | --- | --- | --- |
| `default_duration_s` | `0.1–600 s` | `5.0 s` | Default duration for newly added move steps |
| `state_timeout_s` | `0.1–10 s` | `1.0 s` | Maximum accepted `/joint_states` age |
| `velocity_limit` | `0.001–3.0 rad/s` | `1.0 rad/s` | Quintic peak joint velocity bound (intersected with URDF) |
| `acceleration_limit` | `0.001–10.0 rad/s²` | `1.0 rad/s²` | Quintic peak joint acceleration bound |
| `settling_s` | `0.1–5.0 s` | `0.5 s` | Stationarity window and inter-step settling time |
| `repeat_count` | `1–10000` | `1` | Sequence repeat cycles |

For exact quintic validation formulas, YAML/CSV schemas, ROS 2 interfaces, and the 17-case GTest suite, see [REFERENCE.md](REFERENCE.md).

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
