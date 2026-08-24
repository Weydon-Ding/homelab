---
title: NAS 冷备方案
updated: 2026-08-20
created: 2024-12-13 15:30:33Z
source: https://www.xiaohongshu.com/explore/675be299000000000600c1df
author: '[nono](https://www.xiaohongshu.com/user/profile/6094207b000000000101ffd8)'
tags:
  - PVE
  - nas
  - 冷备
  - 备份
  - 智能家居
  - 飞牛nas
---

# NAS 冷备方案

这套冷备方案的目标是：**备份盘平时断电，需要备份时自动通电、启动备份虚拟机、执行同步，完成后关闭虚拟机并断电**。

家用场景通常不一定需要 RAID 提供高可用。RAID 会增加耗电、硬盘占用和复杂度，而且不能替代备份。个人使用更重要的是把冷备做好：平时隔离，定期同步，需要恢复时可用。

## 环境

| 组件 | 用途 |
| --- | --- |
| PVE | 虚拟化平台 |
| 飞牛 OS / 主 NAS | 主数据源 |
| Ubuntu 虚拟机 | 挂载冷备移动硬盘，作为备份目标环境 |
| Home Assistant | 通过 webhook 控制智能开关 |
| 米家智能开关 | 控制冷备移动硬盘供电 |
| rsync | 执行增量同步 |
| fN OS crontab | 定时触发冷备脚本 |

## 设计思路

- 主 NAS 负责日常在线存储。
- 冷备盘平时断电，降低误删、勒索、硬件故障和电气风险。
- 定时任务周期性唤醒冷备盘并执行同步。
- 同步完成后自动关闭备份环境并断电。

## 冷备流程

1. `crontab` 每 10 天触发一次冷备脚本。
2. 调用 Home Assistant webhook，给冷备移动硬盘通电。
3. 等待硬盘上电稳定。
4. SSH 到 PVE，启动挂载冷备盘的 Ubuntu 虚拟机。
5. 使用 `rsync -av --delete` 同步主 NAS 数据。
6. 判断 `rsync` 是否成功。
7. 无论同步成功还是失败，都关闭 Ubuntu 虚拟机。
8. 调用 Home Assistant webhook，关闭移动硬盘电源。
9. 将执行过程写入日志。

## 脚本模板

下面的脚本把内网 IP、虚拟机 ID、webhook token 和路径都写成占位符，实际使用时按环境替换。

```bash
#!/usr/bin/env bash

# 通过 Home Assistant webhook 开启移动硬盘电源
curl "http://<home-assistant-ip>:8123/api/webhook/<power-on-webhook-token>"
sleep 60

echo "$(date) 移动硬盘已上电" >> /vol2/1000/备份脚本/log.txt

# 通过 PVE 启动挂载冷备盘的 Ubuntu 虚拟机
ssh root@<pve-ip> "qm start <vm-id>"
sleep 100

# 定义同步目录
SOURCE_SERVER="/vol2/1000/" # 主 NAS 源目录
DEST_SERVER="/backup/"      # 冷备盘目标目录

echo "$(date) 开始备份" >> /vol2/1000/备份脚本/log.txt

# 使用 rsync 同步；--delete 会删除目标端中源端已删除的文件
rsync -av --delete "$SOURCE_SERVER" root@<backup-vm-ip>:"$DEST_SERVER"

# 检查 rsync 是否成功
if [ $? -eq 0 ]; then
  echo "$(date) 同步成功！" >> /vol2/1000/备份脚本/log.txt

  sleep 60
  ssh root@<pve-ip> "qm stop <vm-id>"
  sleep 60

  curl "http://<home-assistant-ip>:8123/api/webhook/<power-off-webhook-token>"
  echo "$(date) 移动硬盘已断电。\n" >> /vol2/1000/备份脚本/log.txt
else
  echo "$(date) 同步失败。" >> /vol2/1000/备份脚本/log.txt

  ssh root@<pve-ip> "qm stop <vm-id>"
  sleep 60

  curl "http://<home-assistant-ip>:8123/api/webhook/<power-off-webhook-token>"
  echo "$(date) 移动硬盘已断电。\n" >> /vol2/1000/备份脚本/log.txt
fi
```

## crontab 示例

每 10 天执行一次的写法可以按实际系统支持情况调整。例如：

```cron
0 3 */10 * * /path/to/cold-backup.sh
```

## 注意事项

- `rsync --delete` 会同步删除目标端文件，适合镜像式备份，但不适合保留历史版本。
- 建议先不加 `--delete` 做一次演练，确认目录方向无误后再启用。
- webhook token、内网 IP、SSH 私钥路径等不要直接公开到笔记或仓库。
- 冷备盘断电前，应确保虚拟机已经停止、文件系统已完成写入。
- 如果需要防误删，可以在冷备之外再增加快照、版本备份或异地备份。
