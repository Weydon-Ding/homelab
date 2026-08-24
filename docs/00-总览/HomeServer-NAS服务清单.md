---
title: HomeServer / NAS 服务清单
updated: 2026-08-20
source_links:
  - https://www.xiaohongshu.com/explore/66a0a0980000000006004183
---

# HomeServer / NAS 服务清单

家庭服务器上的服务可以先按用途归类，再按优先级逐步部署。不要一开始就全装，先把入口、监控、文件访问和下载能力跑起来，再扩展媒体、阅读、照片、自动化和 AI 服务。

## 服务分类

| 分类 | 服务 / 工具 | 说明 |
| --- | --- | --- |
| 入口与代理 | Nginx Proxy Manager | 反向代理、证书和域名入口管理 |
| 监控 | Uptime Kuma | 服务可用性监控 |
| 文件管理 | FileBrowser | Web 文件管理 |
| 私有云盘 | Nextcloud、Alist、WebDAV | 文件同步、挂载、聚合网盘或 WebDAV 访问 |
| 同步 | Resilio Sync、VerySync | 多设备文件同步 |
| 下载 | qBittorrent、Aria2 + Aria2NG、迅雷远程、rtorrent | BT、直链和远程下载；详细流程见 [下载工作流](../60-应用/下载工作流.md) |
| 媒体 | Jellyfin、Plex、Emby | 影音媒体库 |
| 照片 | Immich、Lsky Pro | 照片备份和图床 |
| 阅读 | Calibre Web、Komga、Lanraragi | 电子书、漫画和文档库；资源与工具见 [阅读与文档管理](../60-应用/阅读与文档管理.md) |
| 代码 | Gitea、SVN、code-server、OpenGist | 私有代码仓库、浏览器 IDE 和代码片段；见 [开发工具与代码服务](../60-应用/开发工具与代码服务.md) |
| RSS | FreshRSS、RSSHub | RSS 订阅与源生成；见 [RSSHub 与信息订阅](../60-应用/RSSHub与信息订阅.md) |
| 智能家居 | Home Assistant | 家庭设备自动化 |
| AI / 聊天 | LobeChat | 私有 AI 聊天入口 |
| 博客 | WordPress、Typecho | 私人博客或内容站点 |
| 音乐 | Koel | 私有音乐流媒体 |
| 密码管理 | Bitwarden | 私人密码仓库 |
| 管理面板 | Cockpit | 服务器 Web 管理面板 |
| 内网穿透 | frpc | 将内网服务暴露到外部访问 |
| 影视自动化 | Radarr、Sonarr、Bazarr、Jellyseerr、Overseerr、Jackett / Prowlarr | 影视资源管理、索引、订阅、字幕和请求；详细链路见 [视频管理](../60-应用/视频管理.md) |

## 初期优先级建议

### 第一批：基础可用

- Nginx Proxy Manager：统一入口。
- Uptime Kuma：先把服务可用性看起来。
- FileBrowser / WebDAV：先解决文件访问。
- qBittorrent / Aria2：先解决下载入口。

### 第二批：资料与媒体

- Jellyfin / Plex / Emby：影音库。
- Calibre Web：电子书和文档库。
- Immich：照片备份。
- FreshRSS / RSSHub：信息订阅。

### 第三批：自动化和扩展

- Home Assistant：智能家居。
- Radarr / Sonarr / Overseerr：影视自动化。
- Gitea：私有代码仓库。
- LobeChat：AI 聊天入口。

## 参考资料

- 音乐收藏管理手册：`av968359087`
- Bitwarden 私人密码仓库：`av710207883`
- Kiwi 最强手机浏览器：`av669199803`
- WebDAV 远程挂载文件夹：`av925368078`
