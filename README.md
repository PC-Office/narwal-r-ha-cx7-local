# Narwal R Home Assistant Local Integration

云鲸逍遥 002 Max / Narwal CX7 的 Home Assistant 本地控制集成实测整理版。

This is a field-tested Home Assistant local-control integration for the Narwal X/Flow/CX-series robot vacuums, especially 云鲸逍遥 002 Max / CX7.

> Not an official Narwal project. Use at your own risk.

## 中文

### 这个项目解决什么问题

云鲸官方 App 可以按房间清扫，但接入 Home Assistant 后，很多用户只能做到“开始清扫 / 回充 / 停止”，无法在 HA 里稳定选择“打扫客厅、主卧、卫生间”等房间。

这份仓库整理了一套实测可用方案：

- 通过机器人局域网 WebSocket 服务直连，不依赖云鲸云端。
- 支持逍遥 002 Max / CX7 本地控制。
- 给旧版 Home Assistant 补兼容，避免 `VacuumActivity`、`AddConfigEntryEntitiesCallback` 等版本差异导致集成加载失败。
- 增加 `vacuum.send_command` 的 `clean_rooms` 命令，让 HA 脚本可以直接传入云鲸地图房间 ID。
- 提供 `scripts.yaml` 和 Lovelace/Mushroom 主页示例，方便直接做成家庭控制台。

### 项目来源

本仓库是一个实测适配整理版，代码主要来源于：

- [`rudyll/narwal_r`](https://github.com/rudyll/narwal_r)：Home Assistant 自定义集成主体。
- [`sjmotew/NarwalIntegration`](https://github.com/sjmotew/NarwalIntegration)：云鲸本地协议、WebSocket、protobuf 逆向研究的重要来源。

本仓库保留原 MIT License，并在此基础上加入：

- Home Assistant 旧版本兼容补丁。
- `clean_rooms` / `start_rooms` / `clean_segments` 的 `vacuum.send_command` 后门。
- 修复按房间清扫：`clean/plan/start` 会丢弃传入的房间参数，改用
  `clean/start_clean` + StartClean/CleanTask protobuf 结构（含 map_id 和逐房间
  CleanItem），并在返回 `NOT_READY` 时自动重试，实测通过。
- 逍遥 002 Max / CX7 的部署记录、脚本示例、首页示例。

### 已验证环境

- 设备：云鲸逍遥 002 Max，型号 CX7
- 协议：本地 WebSocket，默认端口 `9002`
- product key：`BYWBPqSxeC`
- HA 部署：Docker Home Assistant，飞牛 NAS / FNOS 环境实测
- 依赖：`bbpb`、`Pillow`

### 安装方式

#### 方式一：手动安装

1. 下载本仓库。
2. 将 `custom_components/narwal_r` 复制到 Home Assistant 配置目录：

   ```text
   /config/custom_components/narwal_r
   ```

   飞牛 Docker 场景一般类似：

   ```text
   /var/apps/docker-home-assistantan/shares/home-assistant/config/custom_components/narwal_r
   ```

3. 重启 Home Assistant。
4. 进入 `设置 -> 设备与服务 -> 添加集成`，搜索 `Narwal` 或 `云鲸`。
5. 输入机器人 IP，端口保持 `9002`。

#### 方式二：HACS 自定义仓库

1. HACS -> Integrations -> Custom repositories。
2. 添加本仓库地址，类型选择 `Integration`。
3. 安装后重启 Home Assistant。

### 获取机器人 IP

在路由器后台查找云鲸机器人的局域网地址。确认 Home Assistant 和机器人在同一个局域网下，并且 HA 主机可以访问：

```bash
nc -vz <robot_ip> 9002
```

### 按房间清扫

这个方案的关键是云鲸地图里的 `room_id`，不是米家 / MIoT 房间 ID。

可以先用工具读取地图：

```bash
pip install websockets bbpb Pillow
python3 tools/probe_robot.py <robot_ip> BYWBPqSxeC
```

也可以在集成运行后通过日志或调试脚本查看地图房间。

实测某台 CX7 的房间 ID 示例：

| 房间 | room_id |
| --- | --- |
| 厨餐厅 | `1` |
| 主卧 | `2` |
| 次卧 | `3` |
| 卫生间 | `4` |
| 走廊 | `5` |
| 书房 | `6` |
| 客厅 | `7` |

注意：房间 ID 跟你的云鲸地图有关，不保证每家完全一样。

调用示例：

```yaml
service: vacuum.send_command
target:
  entity_id: vacuum.yun_jing_xiao_yao_002_max_cx7_vacuum
data:
  command: clean_rooms
  params:
    rooms:
      - 7
```

完整脚本见 [`examples/scripts.yaml`](examples/scripts.yaml)。

首页 Mushroom 示例见 [`examples/lovelace-home-section.yaml`](examples/lovelace-home-section.yaml)。

更详细部署步骤见 [`docs/DEPLOYMENT.zh-CN.md`](docs/DEPLOYMENT.zh-CN.md)。

### 常见问题

#### HA 里能开始清扫，但一点房间就全屋清扫

通常是因为调用了米家 / Xiaomi Home / MIoT 的动作，而不是云鲸本地地图房间 ID。
本仓库的 `clean_rooms` 命令走的是云鲸本地 WebSocket 的 `clean/start_clean`
（`clean/plan/start` 是整屋清扫，且会丢弃传入的房间参数；旧版 flat-roomId
payload 也会被机器人忽略）。另外 `clean/start_clean` 只在机器人 docked 时可用，
若返回 `NOT_READY` 集成会自动重试几次。

#### 日志里有 Xiaomi Home 的 Invalid subscription filter

这是小米官方 `xiaomi_home` 集成订阅云鲸设备时的错误，不是 `narwal_r` 本地集成的问题。可以保留小米设备用于普通状态，也可以在 HA 中禁用小米云鲸实体。

#### 摄像头 / 地图画面和实时视频不是一回事

`narwal_r` 的 camera 实体是机器人地图画面，不是家用监控摄像头视频流。

## English

### What problem this solves

The official Narwal app can clean selected rooms, but once the robot is brought into Home Assistant, many users only get basic controls such as start, stop, and return to dock. Room-by-room cleaning often falls back to whole-house cleaning if the wrong cloud or MIoT command is used.

This repository packages a tested local-control path:

- Direct local WebSocket control, no Narwal cloud required.
- Tested with 云鲸逍遥 002 Max / CX7.
- Compatibility patches for older Home Assistant versions where `VacuumActivity`, `Segment`, or `AddConfigEntryEntitiesCallback` may not exist.
- A `vacuum.send_command` command named `clean_rooms` that accepts Narwal map room IDs.
- Ready-to-use `scripts.yaml` and Lovelace/Mushroom examples.

### Project origin

This repository is a practical adaptation and documentation package based on:

- [`rudyll/narwal_r`](https://github.com/rudyll/narwal_r): the Home Assistant custom integration.
- [`sjmotew/NarwalIntegration`](https://github.com/sjmotew/NarwalIntegration): foundational reverse engineering of the Narwal local WebSocket/protobuf protocol.

The original MIT License is preserved. This repository adds Home Assistant compatibility fixes, a room-cleaning service path, and deployment examples for CX7 / 云鲸逍遥 002 Max.

### Tested environment

- Robot: 云鲸逍遥 002 Max / CX7
- Protocol: local WebSocket, default port `9002`
- Product key: `BYWBPqSxeC`
- Home Assistant: Docker Home Assistant, tested on FNOS / Feiniu NAS
- Python requirements: `bbpb`, `Pillow`

### Installation

#### Manual install

1. Download this repository.
2. Copy `custom_components/narwal_r` into your Home Assistant config directory:

   ```text
   /config/custom_components/narwal_r
   ```

3. Restart Home Assistant.
4. Go to `Settings -> Devices & services -> Add integration`.
5. Search for `Narwal` or `云鲸`.
6. Enter the robot IP and keep the port as `9002`.

#### HACS custom repository

1. Open HACS -> Integrations -> Custom repositories.
2. Add this repository URL as an `Integration`.
3. Install and restart Home Assistant.

### Room cleaning

Room cleaning uses Narwal map `room_id` values, not Xiaomi / MIoT room IDs.

Example:

```yaml
service: vacuum.send_command
target:
  entity_id: vacuum.yun_jing_xiao_yao_002_max_cx7_vacuum
data:
  command: clean_rooms
  params:
    rooms:
      - 7
```

See [`examples/scripts.yaml`](examples/scripts.yaml) for full scripts and [`examples/lovelace-home-section.yaml`](examples/lovelace-home-section.yaml) for a dashboard section.

Detailed deployment notes: [`docs/DEPLOYMENT.en.md`](docs/DEPLOYMENT.en.md).

### Disclaimer

This is an unofficial community integration package. The protocol can change with firmware updates. Always test with a small room first before wiring automations into daily routines.
