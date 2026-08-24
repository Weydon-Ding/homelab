# 40-基建

基建层记录平台之上的通用能力，回答“应用如何部署、访问、联网、存储、调度、监控和复用”的问题。

## 文档列表

- [网络入口与反向代理](./网络入口与反向代理.md)：Nginx 容器、端口转发、HTTP/HTTPS 同端口、code-server WebSocket 等入口方案。
- [文件缓存服务](./文件缓存服务.md)：Nexus、Verdaccio、devpi、Lancache、Squid、Conan 等缓存/制品库方案。

## 可补充方向

- Docker / Podman / Compose、Kubernetes / k3s。
- 网关、DNS、DHCP、反向代理、证书、内网穿透和端口转发。
- SMB、NFS、WebDAV、iSCSI、S3 / MinIO 等存储服务能力。
- PostgreSQL、MySQL、Redis 等通用数据库和中间件。
- Uptime Kuma、Prometheus、Grafana、日志、告警和健康检查。

注意区分：存储服务能力属于基建，数据资产、目录规划、备份和恢复策略属于 [数据](../50-数据/)。
