# Open Duck Mini v2（Forge 机器人交付包）

[English](README.md) | [简体中文](README_zh.md)

## 节点接口与接线

通过关节驱动控制 Open Duck，也可选用原生 RL 步行入口接收运动指令。有限步数的关节控制流程可以接入结束事件。

| 运行入口 | 输入 | 输出 | 常见上游类型 | 常见下游类型 |
| --- | --- | --- | --- | --- |
| `robots-open-duck` | `tick`, `action`, `finish` (有限流程) | `state` | 控制器 / 定时器 | 策略 / 录制 |
| `robots-open-duck-rl` | `tick`, `locomotion_command` | `state` | 导航 / 定时器 | 策略 |

命令定义 · [pyproject.toml](pyproject.toml) (`robots-open-duck`, `robots_open_duck`, `robots-open-duck-rl`)

端口定义 · [main.py](src/robots_open_duck/main.py) · [node.py](src/robots_open_duck/node.py) · [rl_driver.py](src/robots_open_duck/rl_driver.py) · [rl_main.py](src/robots_open_duck/rl_main.py)

示例接线

- [examples/02_dora_tests/hardware_minimal/dataflow.yaml](examples/02_dora_tests/hardware_minimal/dataflow.yaml) — `open_duck/state` → `state_check/state`

### Endpoint 注册与 Tool 映射

本仓节点通过 Dora 端口接入，未注册 Forge ToolEndpoint。

### 版本适用范围

| 分支 | 运行环境 | 对应版本源码 |
| --- | --- | --- |
| `master` | Forge 2.x | [pyproject.toml](pyproject.toml) · [接口实现](src/robots_open_duck/main.py) |
| `stable/1.x` | Forge 1.x | [pyproject.toml](https://github.com/PhyAgentOS/adapter-robot-open-duck/blob/acf1532f44efff89cc5991c2d03305c1eb256c4a/pyproject.toml) · [接口实现](https://github.com/PhyAgentOS/adapter-robot-open-duck/blob/acf1532f44efff89cc5991c2d03305c1eb256c4a/src/robots_open_duck/main.py) |

## BREAKING CHANGE：Forge 2.x / Dora 1.x 迁移

本次从 Forge 1.x / Dora 0.4.x 升级需要协同部署。节点对接前必须对齐 Forge 包、Dora CLI/coordinator/daemon、本节点及上下游节点的版本；不支持在 Forge 1.x 部署中只替换单个节点。可执行产物也需要使用匹配环境重新构建和部署。仍使用旧技术栈的部署请保留在 `stable/1.x`。

本轮验证的 Python 基线为 `forge-msgs==2.1.0`、`Pillow==13.0.0`、`forge-common==2.1.0`、按需使用的 `forge-robot` / `forge-policy` / `forge-kinematics` / `forge-tool` 为 `2.0.0`，以及 `dora-rs==1.0.1`。同时遵守本仓库的 Python 和 SDK 平台要求。Forge 各包族独立发布，无需强行使用同一个版本号。Rust 节点继续使用已发布的 `forge_msgs` crate `2.0.0` 和 Dora `1.0.1`；Python Msgs `2.1.0` 不要求升级到尚未发布的 Rust `2.1.0`。消息命名空间 `forge_msgs.v1` 保持不变。

这里的 breaking change 指旧技术栈的部署迁移，不代表真机、真实模型或长时间运行已完成验收。实际测试和未完成项见[本轮验证报告](migration/msgs-2.1.0-report.json)。

[查看机器人构型说明](description.md)

## 交付内容

| 内容 | 路径 |
|------|------|
| **MJCF + meshes** | `assets/mjcf/open_duck_fixed.xml`、`assets/meshes/open_duck_mini_v2/` |
| **URDF** | `assets/urdf/robot.urdf` |
| **仿真配置示例** | `examples/03_workflows/simulation/mujoco_open_duck/` |
| **真机连接配置** | `config/config.yaml` |
| **真机节点源码** | `src/robots_open_duck/` |
| **真机动作示例** | `examples/03_workflows/real_basic_motion/` |
| **强化学习行走 Skill** | 外部可选集成，不随本公共仓库分发 |

本仓模型来源为 `apirrone/Open_Duck_Mini`，资产固定到提交 `b23317a485b3cec7d8417f352478778b3475173c`。真机通过树莓派已有的 Runtime SDK 控制电机，Forge / Dora 运行在电脑上。

## 关节单位与顺序

- Forge 层的 14 个关节均使用弧度，固定顺序为左腿 5、颈部 / 头部 4、右腿 5。
- 名称、motor ID、HOME 和工作限位统一定义在 `src/robots_open_duck/config.py`。
- SDK 原始角度与 Forge 逻辑角度之间按本机校准 offset 换算；SSH 后端读取 Pi 的校准文件。
- driver 接受按名称指定的稀疏位置命令，未指定关节保持目标。速度、力矩反馈暂留空，不支持非零速度、力矩或 kp/kd 命令。

## 真机生命周期

- 构造 driver 不访问硬件，`connect()` 建立连接并读取状态，不自动归位或使能。
- 动作须在现场配置中显式设置 `enable_action: true`。HOME 归位由设备工具或 workflow 发起。
- 基础动作 workflow 从实测姿态平滑回到 HOME，反馈确认后逐关节扫描。正常结束释放本次启用的扭矩，机器人不继续保持 HOME。
- `stop()` 锁存停止，断开并重新连接后才可恢复动作。

## 目录结构

| 路径 | 说明 |
|------|------|
| `assets/mjcf/` | MuJoCo 模型及上游快照 |
| `assets/meshes/` | 模型引用的网格 |
| `assets/urdf/` | URDF 及上游快照 |
| `examples/01_sdk_tests/` | 直接读取底层 SDK 状态，不启动 Dora |
| `examples/02_dora_tests/` | Dora 真机只读节点与仿真入口索引 |
| `examples/03_workflows/` | 包含 TaskRobot 的仿真与真机基础动作 |
| `src/` | Forge 规范机器人节点源码 |
| `scripts/` | 资产导入、配置生成、模型校验与打包 |
| `config/` | 默认连接配置 |
| `tests/` | 开发测试与测试替身，不作为运行后端 |

## 资产状态

后续仿真以本仓根目录 `assets/` 为准，无需从外部模型目录加载：

- `assets/mjcf/open_duck_fixed.xml`：固定基座 14 关节 MuJoCo 入口。
- `assets/meshes/open_duck_mini_v2/`：45 个被模型引用的 STL。
- `assets/urdf/robot.urdf`：整理网格路径的上游 URDF。
- 上游原始文件用于追溯，许可与哈希见 `assets/README.md` 和 `assets/asset_manifest.json`。

当前未交付 GLB / USD；固定基座仿真用于关节与数据流检查，不演示平衡或行走。

## 仿真接入流程

从本仓根目录运行：

```bash
./examples/03_workflows/simulation/mujoco_open_duck/run_demo.sh
```

脚本准备依赖与配置，启动 MuJoCo、TaskRobot 和 Forge image viewer。逐关节执行 HOME 附近 ±0.30 rad 扫描后保持 HOME；按 `Ctrl+C` 退出。日常运行无需手动执行配置生成命令。

## 真机接入流程

仓库随附 `config/config.yaml`。下载后按实际机器人修改其中的 SSH 目标、远程 Python、Runtime 目录和校准文件路径；现有值对应当前调试环境。SSH 认证使用系统 SSH 配置。

运行只读检查和基础动作：

```bash
./examples/03_workflows/real_basic_motion/run_demo.sh --check
./examples/03_workflows/real_basic_motion/run_demo.sh
```

动作运行需架稳机器人并在现场配置中允许动作。脚本自动启动 Pi 接收端，无需在 Pi 安装 Forge；可用 `--config PATH` 指定其他现场配置。详见 [真机基础动作](examples/03_workflows/real_basic_motion/README.md)。

## 强化学习行走 Skill

`move-open-duck` 使用树莓派已安装的 Runtime 脚本和 ONNX 模型，在本机通过 Forge `motion.walk_direction` 接收前进、后退、左右转向、左右横移六种定性动作指令。该 Skill 作为外部可选集成单独维护，不在本公共机器人仓库保存其开发源码；安装副本位于 `~/.PhyAgentOS/skills/move-open-duck/`。启动前按现场情况修改安装副本的 `profiles/open_duck_real/open_duck_rl.yaml` 和 `skill.yaml` 中的 `OPEN_DUCK_PROJECT_DIR`。本机机器人包需先创建 `.venv`，并配置到 Pi 的免交互 SSH 密钥认证；当前调试设备已配置。

本机在仓库根目录执行：

```bash
conda activate paos
paos skill start move-open-duck -p open_duck_real
```

Skill 启动时，树莓派脚本先从实测姿态使能舵机，再调用原生上电流程逐关节移动到 HOME；此后保持 HOME，收到第一条非零行走命令才启动步态策略。机器人应有支撑或位于空旷地面。之后可向 Agent 下达“前进”“后退”“向左转”“向右转”“向左横移”“向右横移”；每条命令持续 10 秒，结果仅报告方向、命令速度和时长，不表示实际位移或转角。即使指令包含距离、角度或其他时长，只要方向明确，Agent 也会直接执行对应的 10 秒动作，并在结果中说明并未按指定数值控制。取消动作会发零速度命令。结束时执行 `paos skill stop move-open-duck`；与基础关节动作 workflow 不得同时运行。

## `src/` 与 Forge 节点

正式实现位于 `src/robots_open_duck/`，使用与 Piper、Zerith 相同的 `BaseRobotDriver`、`JointCommand` / `JointState` 合同。Python 使用方直接构造 `OpenDuckDriver(config)`；接口、配置和 topic 说明见 [节点说明](src/robots_open_duck/README.md)。

```bash
uv sync
uv run robots-open-duck --help
uv run robots-open-duck watch-state --config config/config.yaml
```

`run` 或无子命令运行 Dora 节点；`move-home` / `move-joint` 提供平滑动作工具。
`rl` 子命令运行原生强化学习行走驱动，并分别读取受保护的运行参数和用户连接配置。
单文件打包使用 `./scripts/build_pyinstaller.sh`。

## 交付与验收

MuJoCo workflow 和 SSH 真机基础动作已有运行记录，真机完成 HOME 与 14 关节扫描，最终最大 HOME 误差为 0.007389 rad。本轮调整配置和构造接口后，尚未重新执行测试或真机回归。

仿真检查见 [仿真关节检查记录](examples/03_workflows/simulation/JOINT_SWEEP_CHECKLIST.md)，真机检查见 [真机关节检查记录](examples/03_workflows/real_basic_motion/JOINT_SWEEP_CHECKLIST.md)。强制断网、完整关节方向 / 工作范围、发布产物仍需验收；相机 / IMU、同构 / VR 与行走策略尚未接入。

## 分版本发布

**发布规则（强制）：** 合并版本/锁文件修改 → 在已审查提交上创建 annotated 版本标签 → 从该标签精确构建 → 校验产物 → 发布。禁止使用移动分支、未打标签的提交构建 Release，禁止覆盖已发布标签。

| 维护线 | 源码 | 节点/包版本 | 运行时 |
| --- | --- | --- | --- |
| Forge 1.x | `stable/1.x` | `1.x`，标签 `v1.X.Y` | Forge 1.x / Dora 0.4.x |
| Forge 2.x | `master` | `2.x`，标签 `v2.X.Y` | Forge 2.x / Dora 1.x |

**旧版版本号统一：** `stable/1.x` 原为 0.x 的节点以 **1.0.0** 发布，保留 Forge 1.x / Dora 0.4.x 依赖与运行行为。已有 1.x 版本保留。节点/包主版本与 Forge 兼容线一致，不再接受 0.x 发布标签。

当前默认分支使用 Forge 2.x / Dora 1.x；Forge 1.x / Dora 0.4.x 保留在 `stable/1.x`。

两条线均从 `master` 运行 **Build versioned release**。先将版本和锁文件修改通过 PR 合并至对应源码分支，再在已审查提交上创建未占用的 **annotated** 标签，标签必须匹配包元数据。禁止移动已有标签或复用已发布版本。工作流使用自身已审查的发布工具与精确标签源码，旧标签无需包含新发布脚本。

```bash
# 替换为已存在、已审查、未发布且与源码元数据一致的标签。
TAG=v1.X.Y
gh workflow run release.yml --ref master -f release_line=1.x -f tag="$TAG"
TAG=v2.X.Y
gh workflow run release.yml --ref master -f release_line=2.x -f tag="$TAG"
```

流水线校验标签类型、源码提交、分支归属、源码版本及锁定的 Forge/Dora 兼容性；构建源码归档及项目支持的 wheel/sdist，检查 Python 分发元数据与 SHA-256，并创建或附加至 **GitHub Release 草稿**。不覆盖已发布 Release 或产物；发布前检查全部构建结果与验收依据。该流程不发布节点包至 PyPI。

当前发布根项目支持的 Python wheel/sdist 及源码归档；没有 Ubuntu 二进制工作流，独立二进制需另行建立并验证构建路径。

源码归档保留标签中的文件；外部 SDK/submodule、模型下载与现场配置仍是独立前置条件。依赖或 SDK 构建失败不能视为发布验收通过。构建成功不代表单节点或串联 `dora run`、真机、真实模型、长稳态或回滚验收通过；每条验收链必须包含相同兼容线的 `adapter-forge-gateway`。Forge 2.x 属于 **breaking change**，整个部署的 Forge 库、节点版本与 Dora 必须对齐；1.x 保留在维护分支。
## Forge 2.x 迁移

本分支准备节点版本 `2.0.0`，适配 Dora 1.x，迁移验证锁定 Dora `1.0.1`。使用正式 Forge 2.x 分发包；Common 至少为 `2.1.0`。此次更新包括依赖锁文件与各独立可执行入口。

每轮报告必须列出仓库、改动和测试证据，包括各节点的 `dora run` 记录，以及包含 `adapter-forge-gateway` 的串联测试。缺少硬件或模型的验收项保持待验证。源码 PR 不等于正式发布；整体验收通过后再同步 GitLab。

## 平台相关测试

Pi bridge 面向 Linux，并通过 /proc 检查进程占用。其子进程集成测试在 Linux CI 运行；其他平台运行可移植测试，不连接硬件。
