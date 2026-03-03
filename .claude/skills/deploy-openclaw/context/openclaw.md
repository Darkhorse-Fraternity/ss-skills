# OpenClaw Docker 部署参考

## 系统要求

- Docker Engine >= 20.10
- Docker Compose >= v2.0
- 最低 2 vCPU / 4GB RAM（推荐 4 vCPU / 8GB）
- 10GB+ 磁盘空间
- Node.js >= 22（仅源码构建需要）

## 首次部署

```bash
# 1. 克隆仓库
git clone https://github.com/openclaw/openclaw.git ~/openclaw
cd ~/openclaw

# 2. 运行部署脚本（交互式配置 AI 提供商、API Key 等）
./docker-setup.sh

# 脚本自动完成:
# - 构建或拉取镜像
# - 运行 onboard 向导
# - docker compose up -d
# - 生成 token 写入 .env
```

## 使用预构建镜像（跳过本地构建）

```bash
export OPENCLAW_IMAGE="ghcr.io/openclaw/openclaw:latest"
./docker-setup.sh
```

镜像标签:
- `latest` — 最新稳定版
- `main` — main 分支最新构建
- `<version>` — 指定版本（如 `2026.2.26`）

## 手动 Compose 工作流

```bash
# 构建镜像
docker build -t openclaw:local -f Dockerfile .

# 运行入门向导
docker compose run --rm openclaw-cli onboard

# 启动网关
docker compose up -d openclaw-gateway
```

## 更新

```bash
cd ~/openclaw
git pull
docker compose pull          # 如果用预构建镜像
docker compose up -d --build  # 如果用本地构建
```

或使用预构建镜像:

```bash
export OPENCLAW_IMAGE="ghcr.io/openclaw/openclaw:latest"
docker pull ghcr.io/openclaw/openclaw:latest
docker compose up -d
```

## 回滚

```bash
# 切换到指定版本
export OPENCLAW_IMAGE="ghcr.io/openclaw/openclaw:<version>"
docker compose up -d
```

## 核心端口

| 端口 | 用途 |
| --- | --- |
| 18789 | Gateway（HTTP/WebSocket） |

## 健康检查

```bash
# 无认证
curl -fsS http://127.0.0.1:18789/healthz
curl -fsS http://127.0.0.1:18789/readyz

# 深层检查（需认证）
docker compose exec openclaw-gateway \
  node dist/index.js health --token "$OPENCLAW_GATEWAY_TOKEN"
```

## 容器管理

```bash
# 查看状态
docker compose ps

# 查看日志
docker compose logs --tail 100 openclaw-gateway
docker compose logs -f openclaw-gateway           # 实时跟踪

# 重启
docker compose restart openclaw-gateway

# 停止
docker compose down

# 进入容器
docker exec -it openclaw-gateway bash

# 资源监控
docker stats openclaw-gateway
```

## Dashboard

```bash
docker compose run --rm openclaw-cli dashboard --no-open
```

## 频道管理

```bash
# 列出频道
docker compose run --rm openclaw-cli channels list

# WhatsApp（二维码配对）
docker compose run --rm openclaw-cli channels login

# Telegram
docker compose run --rm openclaw-cli channels add --channel telegram --token "<BOT_TOKEN>"

# Discord
docker compose run --rm openclaw-cli channels add --channel discord --token "<BOT_TOKEN>"
```

## 设备管理

```bash
# 列出待批准设备
docker compose run --rm openclaw-cli devices list

# 批准设备
docker compose run --rm openclaw-cli devices approve <requestId>
```

## 环境变量

| 变量 | 用途 |
| --- | --- |
| `OPENCLAW_IMAGE` | 预构建镜像地址 |
| `OPENCLAW_SANDBOX` | 启用沙箱（`1`/`true`） |
| `OPENCLAW_GATEWAY_BIND` | 绑定模式（`lan`/`loopback`） |
| `OPENCLAW_HOME_VOLUME` | 持久化命名卷 |
| `OPENCLAW_EXTRA_MOUNTS` | 额外挂载目录 |
| `OPENCLAW_DOCKER_APT_PACKAGES` | 额外系统包 |

## 权限

容器以 `node` 用户（UID 1000）运行。权限问题修复:

```bash
sudo chown -R 1000:1000 ~/.openclaw ~/.openclaw/workspace
```

## 安全要点

- **禁止** 将 18789 端口直接暴露公网
- 使用反向代理（Nginx/Caddy）+ SSL 对外服务
- CLI 容器已丢弃 `NET_RAW`/`NET_ADMIN` 权限
- 沙箱默认禁用网络

## 常见问题

| 问题 | 原因 | 解决 |
| --- | --- | --- |
| exit code 137 | 内存不足 | 增加 RAM 到 4GB+ |
| EACCES | 权限错误 | `chown -R 1000:1000` |
| 连接失败 | 绑定模式错误 | `config set gateway.bind lan` |
| API Key 无效 | 格式错误 | 检查 `~/.openclaw/openclaw.json`，用 `jq` 验证 |
