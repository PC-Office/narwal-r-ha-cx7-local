# 部署说明

本文档记录从零部署到 Home Assistant 主页可按房间清扫的流程。

## 1. 前置条件

- Home Assistant 与云鲸机器人在同一局域网。
- 已知道机器人 IP。
- 机器人本地 WebSocket 端口 `9002` 可访问。
- HA 可安装自定义集成。

检查端口：

```bash
nc -vz <robot_ip> 9002
```

## 2. 安装集成

将目录复制到 HA：

```bash
cp -r custom_components/narwal_r /config/custom_components/
```

Docker / 飞牛 NAS 请把 `/config` 替换成你的 HA 配置目录，例如：

```bash
/var/apps/docker-home-assistantan/shares/home-assistant/config
```

重启 HA 后，进入：

```text
设置 -> 设备与服务 -> 添加集成 -> Narwal / 云鲸
```

填写：

```text
Host: <robot_ip>
Port: 9002
```

## 3. 找到实体 ID

集成成功后，通常会生成一个 `vacuum` 实体。实体 ID 可能类似：

```text
vacuum.yun_jing_xiao_yao_002_max_cx7_vacuum
```

如果你的实体 ID 不一样，请在 `examples/scripts.yaml` 和 Lovelace 示例里替换。

## 4. 配置房间脚本

把 [`examples/scripts.yaml`](../examples/scripts.yaml) 中的内容合并到 HA 的 `scripts.yaml`。

然后检查配置并重载脚本，或者直接重启 HA。

房间 ID 必须来自云鲸地图。不要使用米家房间 ID。

## 5. 加到主页

如果你使用 Mushroom 卡片，可以把 [`examples/lovelace-home-section.yaml`](../examples/lovelace-home-section.yaml) 中的 section 添加到主页。

需要安装 Mushroom：

```text
HACS -> Frontend -> Mushroom
```

## 6. 建议测试顺序

1. 先测试 `回充` 和 `停止`。
2. 再测试一个小房间，例如卫生间。
3. 确认没有全屋清扫后，再添加自动化或主页按钮。

## 7. 排错

### 点击房间后仍然全屋清扫

确认脚本调用的是：

```yaml
service: vacuum.send_command
command: clean_rooms
```

不是 Xiaomi Home / MIoT 的 action。

如果旧版本按房间清扫会变成整屋清扫，请确认使用的是本仓库的修复版
（v1.0.1+）：`clean_rooms` 走 `clean/start_clean` + StartClean/CleanTask
payload，而不是旧版 flat-roomId。机器人必须处于 docked 状态才能开始
`clean/start_clean`，返回 `NOT_READY` 时集成会自动重试。

### 集成加载失败，提示 VacuumActivity

说明你的 HA 版本较旧。此仓库已经包含兼容补丁，请确认你安装的是本仓库版本，不是原始上游版本。

### `blackboxprotobuf` 依赖冲突

本仓库使用 `bbpb` 包，它提供 `blackboxprotobuf` 模块名，避免旧 `blackboxprotobuf==1.0.1` 与 HA 新版 protobuf 冲突。
