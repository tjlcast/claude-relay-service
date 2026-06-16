# Claude Relay Service — Docker Compose 安装操作记录

## 环境要求

- Docker >= 20.10
- Docker Compose v2
- 确保端口 3000 未被占用

## 完整安装步骤

### 1. 克隆仓库

```bash
git clone https://github.com/Wei-Shaw/claude-relay-service.git
cd claude-relay-service
```

### 2. 创建 .env 配置文件

```bash
cat > .env << 'EOF'
# 🌐 服务器配置
PORT=3000
HOST=0.0.0.0
NODE_ENV=production

# 🔐 安全配置（必填）
JWT_SECRET=2da68486b962075a0bbc69eba0ce1df938658fae23e6c3422247ccf3791e312c
ENCRYPTION_KEY=94f08fad3e4270239f66fe404638fc36
ADMIN_SESSION_TIMEOUT=86400000
API_KEY_PREFIX=cr_

# 👤 管理员凭据
ADMIN_USERNAME=jialtang
ADMIN_PASSWORD=jialtang

# 📊 Redis 配置
REDIS_PASSWORD=
REDIS_DB=0
REDIS_ENABLE_TLS=

# 🌐 代理配置
DEFAULT_PROXY_TIMEOUT=60000
MAX_PROXY_RETRIES=3
PROXY_USE_IPV4=true

# 📈 使用限制
DEFAULT_TOKEN_LIMIT=1000000

# 📝 日志配置
LOG_LEVEL=info
LOG_MAX_SIZE=10m
LOG_MAX_FILES=5

# 🔧 系统配置
CLEANUP_INTERVAL=3600000
TOKEN_USAGE_RETENTION=2592000000
HEALTH_CHECK_INTERVAL=60000
TIMEZONE_OFFSET=8

# 🎨 Web 界面配置
WEB_TITLE=Claude Relay Service
WEB_DESCRIPTION=Multi-account Claude API relay service

# 🛠️ 开发配置
DEBUG=false
ENABLE_CORS=true
TRUST_PROXY=true
EOF
```

> **注意**: 生产环境请自行生成 JWT_SECRET（至少32字符）和 ENCRYPTION_KEY（必须32字符）：
> ```bash
> openssl rand -hex 32   # JWT_SECRET
> openssl rand -hex 16   # ENCRYPTION_KEY
> ```

### 3. 修复 Docker Buildx 权限问题（如遇到）

如果执行 docker compose 时出现 `permission denied` 报错，运行：

```bash
rm -rf ~/.docker/buildx && mkdir -p ~/.docker/buildx
```

### 4. 构建镜像并启动服务

```bash
docker compose up -d --build
```

构建包含三个阶段：
- **backend-deps**: 安装后端 npm 依赖（`npm ci --only=production`）
- **frontend-builder**: 安装前端依赖 + Vite 构建 Vue SPA
- **stage-2 (主镜像)**: 组装最终运行镜像

### 5. 验证服务

```bash
# 查看容器状态（两个容器均为 Up / healthy）
docker compose ps

# 健康检查
curl http://localhost:3000/health

# 确认管理员凭据已生效
cat data/init.json

# 验证管理员登录
curl -X POST http://localhost:3000/web/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"username":"jialtang","password":"jialtang"}'
```

## 服务访问地址

| 服务 | 地址 |
|------|------|
| Web 管理界面 | http://localhost:3000/admin-next/ |
| 管理员登录 API | POST http://localhost:3000/web/auth/login |
| API 端点 | http://localhost:3000/api/v1/messages |
| 健康检查 | http://localhost:3000/health |
| 指标 | http://localhost:3000/metrics |

## 管理员凭据

- **用户名**: `jialtang`
- **密码**: `jialtang`

## 常用管理命令

```bash
# 查看日志
docker compose logs -f claude-relay

# 重启服务
docker compose restart

# 停止服务
docker compose down

# 停止并清空所有数据（恢复初始状态）
docker compose down -v && rm -rf data/ redis_data/

# 查看容器状态
docker compose ps
```

## 目录结构

```
claude-relay-service/
├── docker-compose.yml    # Docker Compose 配置
├── Dockerfile            # 多阶段构建文件
├── .env                  # 环境变量配置
├── logs/                 # 应用日志（挂载到容器）
├── data/                 # 初始化数据（挂载到容器，含 init.json）
├── redis_data/           # Redis 持久化数据（挂载到容器）
└── ...
```

## 环境信息（本次安装实际值）

- 主机: macOS, Docker 23.0.5, Docker Compose v2.17.3
- 项目版本: v1.1.309
- 安装目录: /Users/jialiangtang/app/cc-relay
