# Docker 部署

本文详细介绍如何使用 Docker 部署 CSCAN 平台。

## 环境准备

### 系统要求

| 项目 | 最低配置 | 推荐配置 |
|------|----------|----------|
| CPU | 2 核 | 4 核+ |
| 内存 | 4 GB | 8 GB+ |
| 磁盘 | 20 GB | 50 GB+ |
| 系统 | Linux/Windows/macOS | Linux |

### 安装 Docker

**Linux (Ubuntu/Debian)**
```bash
curl -fsSL https://get.docker.com | sh
sudo systemctl enable docker
sudo systemctl start docker
```

**Linux (CentOS/RHEL)**
```bash
sudo yum install -y yum-utils
sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
sudo yum install -y docker-ce docker-ce-cli containerd.io
sudo systemctl enable docker
sudo systemctl start docker
```

**Windows/macOS**

下载并安装 [Docker Desktop](https://www.docker.com/products/docker-desktop)

### 安装 Docker Compose

Docker Desktop 已包含 Docker Compose。Linux 用户：

```bash
sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
```

## 快速部署

### 1. 获取项目

```bash
git clone https://github.com/tangxiaofeng7/cscan.git
cd cscan
```

### 2. 启动服务

```bash
docker-compose up -d
```

### 3. 查看状态

```bash
docker-compose ps
```

预期输出：
```
NAME              STATUS    PORTS
cscan_api         running   0.0.0.0:8888->8888/tcp
cscan_mongodb     running   27017/tcp
cscan_redis       running   6379/tcp
cscan_rpc         running
cscan_web         running   0.0.0.0:3000->80/tcp
```

### 4. 访问系统

- Web 界面：`http://your-ip:3000`
- 默认账号：`admin / 123456`

## 服务说明

### 服务组件

| 服务 | 镜像 | 说明 |
|------|------|------|
| cscan-web | cscan-web:latest | 前端 Web 服务 |
| cscan-api | cscan-api:latest | API 网关服务 |
| cscan-rpc | cscan-rpc:latest | RPC 内部服务 |
| mongodb | mongo:6 | 数据存储 |
| redis | redis:7-alpine | 缓存与消息队列 |

### 端口映射

| 端口 | 服务 | 说明 |
|------|------|------|
| 3000 | Web UI | 前端访问端口 |
| 8888 | API | Worker 连接端口 |

## 配置说明

### docker-compose.yaml

```yaml
services:
  redis:
    image: docker.1ms.run/redis:7-alpine
    container_name: cscan_redis
    command: redis-server --appendonly yes
    volumes:
      - cscan_redis_data:/data
    environment:
      - TZ=Asia/Shanghai
    restart: unless-stopped
    networks:
      - cscan_network
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 3

  mongodb:
    image: docker.1ms.run/mongo:6
    container_name: cscan_mongodb
    volumes:
      - cscan_mongodb_data:/data/db
      - ./docker/mongo-init.js:/docker-entrypoint-initdb.d/mongo-init.js:ro
    environment:
      - TZ=Asia/Shanghai
    restart: unless-stopped
    networks:
      - cscan_network
    healthcheck:
      test: ["CMD", "mongosh", "--eval", "db.adminCommand('ping')"]
      interval: 10s
      timeout: 5s
      retries: 3

  cscan-api:
    image: registry.cn-hangzhou.aliyuncs.com/txf7/cscan-api-latest
    container_name: cscan_api
    environment:
      - TZ=Asia/Shanghai
    ports:
      - "8888:8888"
    depends_on:
      redis:
        condition: service_healthy
      mongodb:
        condition: service_healthy
    restart: unless-stopped
    networks:
      - cscan_network

  cscan-rpc:
    image: registry.cn-hangzhou.aliyuncs.com/txf7/cscan-rpc-latest
    container_name: cscan_rpc
    environment:
      - TZ=Asia/Shanghai
    depends_on:
      redis:
        condition: service_healthy
      mongodb:
        condition: service_healthy
    restart: unless-stopped
    networks:
      - cscan_network

  cscan-web:
    image: registry.cn-hangzhou.aliyuncs.com/txf7/cscan-web:latest
    container_name: cscan_web
    environment:
      - TZ=Asia/Shanghai
    ports:
      - "3000:80"
    depends_on:
      - cscan-api
    restart: unless-stopped
    networks:
      - cscan_network

volumes:
  cscan_redis_data:
    driver: local
  cscan_mongodb_data:
    driver: local

networks:
  cscan_network:
    driver: bridge
```

### 自定义端口

修改 `docker-compose.yaml` 中的端口映射：

```yaml
cscan-web:
  ports:
    - "8080:80"  # 将 Web 端口改为 8080

cscan-api:
  ports:
    - "9999:8888"  # 将 API 端口改为 9999
```

### 数据持久化

数据存储在 Docker Volume 中：
- `cscan_redis_data`：Redis 数据
- `cscan_mongodb_data`：MongoDB 数据

查看 Volume：
```bash
docker volume ls | grep cscan
```

## 常用命令

### 启动服务
```bash
docker-compose up -d
```

### 停止服务
```bash
docker-compose down
```

### 重启服务
```bash
docker-compose restart
```

### 查看日志
```bash
# 查看所有服务日志
docker-compose logs -f

# 查看特定服务日志
docker-compose logs -f cscan-api
```

### 更新镜像
```bash
docker-compose pull
docker-compose up -d
```

## 生产环境建议

### 1. 配置反向代理

使用 Nginx 配置 HTTPS：

```nginx
server {
    listen 443 ssl;
    server_name cscan.example.com;

    ssl_certificate /path/to/cert.pem;
    ssl_certificate_key /path/to/key.pem;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    location /api/ {
        proxy_pass http://127.0.0.1:8888/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

### 2. 配置防火墙

仅开放必要端口：
```bash
# 开放 Web 端口
sudo ufw allow 443/tcp

# 开放 API 端口（供 Worker 连接）
sudo ufw allow 8888/tcp
```

### 3. 定期备份

备份 MongoDB 数据：
```bash
docker exec cscan_mongodb mongodump --out /backup
docker cp cscan_mongodb:/backup ./backup
```

### 4. 资源限制

在 docker-compose.yaml 中添加资源限制：
```yaml
cscan-api:
  deploy:
    resources:
      limits:
        cpus: '2'
        memory: 2G
```

## 故障排查

### 服务无法启动

1. 检查端口占用：
```bash
netstat -tlnp | grep -E '3000|8888'
```

2. 检查 Docker 日志：
```bash
docker-compose logs cscan-api
```

### 数据库连接失败

1. 确认 MongoDB 服务状态：
```bash
docker-compose ps mongodb
```

2. 检查健康检查：
```bash
docker inspect cscan_mongodb | grep -A 10 Health
```

### 内存不足

增加 Docker 内存限制（Docker Desktop）或升级服务器配置。
