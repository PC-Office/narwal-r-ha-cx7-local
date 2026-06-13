# Deployment Guide

This guide shows how to deploy the integration and expose room-cleaning buttons on a Home Assistant dashboard.

## 1. Requirements

- Home Assistant and the robot are on the same LAN.
- You know the robot IP address.
- The robot WebSocket port `9002` is reachable.
- Your HA installation allows custom integrations.

Check connectivity:

```bash
nc -vz <robot_ip> 9002
```

## 2. Install the integration

Copy the integration directory into Home Assistant:

```bash
cp -r custom_components/narwal_r /config/custom_components/
```

For Docker or FNOS / Feiniu NAS deployments, replace `/config` with your actual HA config directory.

Restart HA, then open:

```text
Settings -> Devices & services -> Add integration -> Narwal / 云鲸
```

Use:

```text
Host: <robot_ip>
Port: 9002
```

## 3. Find the vacuum entity ID

After setup, HA should create a vacuum entity similar to:

```text
vacuum.yun_jing_xiao_yao_002_max_cx7_vacuum
```

If your entity ID differs, replace it in the examples.

## 4. Add room-cleaning scripts

Merge [`examples/scripts.yaml`](../examples/scripts.yaml) into your HA `scripts.yaml`.

Then reload scripts or restart HA.

Room IDs must come from the Narwal map. Do not use Xiaomi / MIoT room IDs.

## 5. Add the dashboard section

If you use Mushroom cards, add [`examples/lovelace-home-section.yaml`](../examples/lovelace-home-section.yaml) to your dashboard.

Mushroom can be installed from:

```text
HACS -> Frontend -> Mushroom
```

## 6. Recommended test order

1. Test `Return to dock` and `Stop`.
2. Test one small room first, such as a bathroom.
3. After confirming it does not trigger whole-house cleaning, add more buttons or automations.

## 7. Troubleshooting

### Room button still starts whole-house cleaning

Make sure your script calls:

```yaml
service: vacuum.send_command
command: clean_rooms
```

Do not call a Xiaomi Home / MIoT action for room cleaning.

### Setup fails with `VacuumActivity`

Your HA version is older than the upstream integration expects. This repository includes compatibility patches; make sure you installed this package rather than the original upstream version.

### Dependency conflict with `blackboxprotobuf`

This package uses `bbpb`, which exposes the `blackboxprotobuf` module name without pinning HA to an old protobuf runtime.
