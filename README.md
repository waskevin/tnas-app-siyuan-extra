# SiYuan for TerraMaster TOS

SiYuan 的独立应用说明与安全部署配置。

- 上游项目：https://github.com/siyuan-note/siyuan
- Docker 镜像：`b3log/siyuan:v3.8.12`
- 目标架构：`linux/amd64`、`linux/arm64`
- 双架构 App ID：`siyuan-extra-tnas`（x86_64）、`siyuan-extra-tnas-arm64`（aarch64）

## 安全配置

部署时必须由用户注入 `SIYUAN_ACCESS_AUTH_CODE`，不得使用认证绕过参数，也不得把真实认证码提交到仓库。

## 运行

```bash
docker compose up -d
```

工作区持久化到 `/siyuan/workspace`。示例 Compose 仅展示目录和端口映射，认证码请通过部署环境安全注入。
