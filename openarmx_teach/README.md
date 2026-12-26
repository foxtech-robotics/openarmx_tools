# openarmx_teach

[中文版](README_CN.md) | [Technical Reference (EN)](REFERENCE.md) | [技术详解 (CN)](REFERENCE_CN.md)

**Version**: `V6.1`

## Package Overview

`openarmx_teach` is an `ament_python` command-line trajectory teaching package for OpenArmX. It provides two interactive CLI utilities: `record_joint_states_always` for real-time YAML trajectory capture from `/joint_states` (with pause/resume monotonic timing), and `play_joint_trajectory` for concurrent bimanual, gripper, and multi-robot trajectory playback.

## Key Capabilities

- **Interactive Terminal Recording (`record_joint_states_always`)**: Toggle record/pause (`SPACE` / `p`), clear buffer (`c`), save YAML and exit (`w`), or quit without saving (`q`). Timestamps reflect real active-recording monotonic elapsed time (pausing freezes elapsed time).
- **Automatic Controller Splitting (`play_joint_trajectory`)**: Automatically separates recorded joints into left arm, right arm, left gripper, and right gripper streams and executes them concurrently via `asyncio`.
- **Flexible Playback Controls**: Supports rate scaling (`--rate-scale`), joint subset selection (`--left-arm`, `--right-arm`, `--both-arms`, `--all-joints`, `--joints`), arm-feedback-synchronized gripper dispatch (`--sync-feedback`, `--sync-margin`), and selectable gripper transport (`--gripper-mode auto|action|topic`).
- **Multi-Robot Broadcast**: Supports passing multiple `--arm-prefix` values to broadcast synchronized playback across multiple namespaced robots simultaneously.

## Quick Start

### 1. Build

```bash
source /opt/ros/humble/setup.bash
colcon build --packages-select openarmx_teach --parallel-workers 2
source install/setup.bash
```

### 2. Record a Trajectory

```bash
ros2 run openarmx_teach record_joint_states_always --rate 10.0 --outfile demo_traj.yaml
```

Terminal keys: `SPACE` / `p` (pause/resume), `c` (clear, with confirm), `w` (save & quit, with confirm), `q` (quit without saving).

### 3. Replay a Trajectory

```bash
# Default auto-split playback (arms + grippers)
ros2 run openarmx_teach play_joint_trajectory demo_traj.yaml --rate-scale 1.0 --sync-feedback

# Multi-robot broadcast across namespaces
ros2 run openarmx_teach play_joint_trajectory demo_traj.yaml --arm-prefix robot1 robot2 --gripper-mode auto
```

## Key CLI Arguments

| Tool | Flag | Default | Description |
| --- | --- | --- | --- |
| `record_joint_states_always` | `--rate` | `10.0` (`Hz`) | Sampling rate |
| `record_joint_states_always` | `--topic` / `--arm-prefix` | `/joint_states` | Explicit topic overrides `--arm-prefix` |
| `record_joint_states_always` | `--outfile` | `joint_states_stream_<ts>.yaml` | Output YAML path |
| `play_joint_trajectory` | `file` | Required | Input YAML trajectory file |
| `play_joint_trajectory` | `--rate-scale` | `1.0` | Divides `time_from_start` by `rate_scale` (`> 1` faster) |
| `play_joint_trajectory` | `--gripper-mode` | `auto` | `auto` (`action` if unprefixed, `topic` if prefixed), `action`, or `topic` |
| `play_joint_trajectory` | `--arm-prefix` | `['']` | One or more namespace prefixes for broadcast |
| `play_joint_trajectory` | `--sync-feedback` / `--sync-margin` | `False` / `0.0 s` | Synchronize gripper steps to arm Action feedback |

For complete CLI flags, YAML schema, gripper compression/synchronization logic, and ROS 2 interfaces, see [REFERENCE.md](REFERENCE.md).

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
