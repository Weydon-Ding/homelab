---
title: WebDAV 文件传输
updated: 2026-08-20
created: 2024-06-20 12:16:49Z
source: https://www.chancel.me/markdown/curl-upload-file-to-webdav-service
---

# WebDAV 文件传输

在命令行环境中，通常可以用 `scp`、`rsync`、WinSCP 或 SSH 工具自带的文件管理器传输日志、SQL 文件和临时分析文件。

但在一些受限场景中，例如只能通过 PVE Web 控制台、堡垒机网页终端操作服务器，或者当前环境无法直接使用 SCP / SFTP 时，如果有可用的 WebDAV 服务，就可以用 `curl` 完成上传、读取和删除。

## 基本变量

```bash
WEBDAV_USER="username"
WEBDAV_PASS="password"
WEBDAV_URL="https://example.com/dav"
```

## 查看 WebDAV 目录

部分 WebDAV 服务会返回目录列表，也有一些服务会返回 `Not Found`，这取决于服务端实现和权限配置。

```bash
curl --user "$WEBDAV_USER:$WEBDAV_PASS" "$WEBDAV_URL/"
```

## 上传文件

```bash
curl --user "$WEBDAV_USER:$WEBDAV_PASS" \
  -T /root/codes/route_restart/demo.log \
  "$WEBDAV_URL/demo.log"
```

## 读取文件

```bash
curl --user "$WEBDAV_USER:$WEBDAV_PASS" "$WEBDAV_URL/demo.log"
```

## 删除文件

```bash
curl -X DELETE \
  --user "$WEBDAV_USER:$WEBDAV_PASS" \
  "$WEBDAV_URL/demo.log"
```

## 使用建议

- 不要把真实账号密码写进公开文档或脚本仓库。
- 如果是临时传输日志，可以上传后立即删除。
- 如果 WebDAV 服务支持单独账号，建议为临时传输创建权限受限的账号。
- 遇到路径包含空格、中文或特殊字符时，优先使用 URL 编码后的路径。
