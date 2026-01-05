# Worker 部署

Worker 是 CSCAN 的分布式扫描节点，负责执行实际的扫描任务。本文介绍如何部署和管理 Worker 节点。

## 架构说明

```
┌─────────────┐     ┌─────────────┐
│   API 服务   │◀───│   Worker 1  │
│  (8888端口)  │◀───│   Worker 2  │
└─────────────┘◀───│   Worker N  │
                    └─────────────┘
```

Worker 特点：
- 单端口通信：仅需连接 API 服务端口（8888）
- 水平扩展：可部署任意数量的 Worker
- 跨网络部署：Worker 可部署在任意能访问 API 的网络

## 获取安装密钥

1. 登录 CSCAN Web 界面
2. 进入「系统设置」→「Worker 管理」
3. 点击「获取安装命令」
4. 复制安装密钥（install_key）

## 部署方式

### 方式一：二进制部署（推荐）

**Linux**
```bash
# 下载 Worker
wget https://github.com/tangxiaofeng7/cscan/releases/latest/download/cscan-worker-linux-amd64
chmod +x cscan-worker-linux-amd64

# 启动 Worker
./cscan-worker-linux-amd64 -k <install_key> -s http://<api_host>:8888
```

**Windows**
```powershell
# 下载 Worker
Invoke-WebRequest -Uri "https://github.com/tangxiaofeng7/cscan/releases/latest/download/cscan-worker-windows-amd64.exe" -OutFile "cscan-worker.exe"

# 启动 Worker
.\cscan-worker.exe -k <install_key> -s http://<api_host>:8888
```

**macOS**
```bash
# 下载 Worker
curl -LO https://github.com/tangxiaofeng7/cscan/releases/latest/download/cscan-worker-darwin-amd64
chmod +x cscan-worker-darwin-amd64

# 启动 Worker
./cscan-worker-darwin-amd64 -k <install_key> -s http://<api_host>:8888
```

### 方式二：Docker 部署

```bash
docker run -d \
  --name cscan-worker \
  --restart unless-stopped \
  registry.cn-hangzhou.aliyuncs.com/txf7/cscan-worker:latest \
  -k <install_key> \
  -s http://<api_host>:8888
```

### 方式三：Docker Compose 部署

创建 `docker-compose-worker.yaml`：

```yaml
services:
  cscan-worker:
    image: registry.cn-hangzhou.aliyuncs.com/txf7/cscan-worker:latest
    container_name: cscan_worker
    command: ["-k", "<install_key>", "-s", "http://<api_host>:8888"]
    restart: unless-stopped
    # 如需使用 Masscan，需要特权模式
    # privileged: true
```

启动：
```bash
docker-compose -f docker-compose-worker.yaml up -d
```

## 命令行参数

| 参数 | 说明 | 必须 | 默认值 |
|------|------|------|--------|
| `-k` | 安装密钥 | ✅ | - |
| `-s` | API 服务地址 | ✅ | http://localhost:8888 |
| `-n` | Worker 名称 | ❌ | 自动生成 |
| `-c` | 并发任务数 | ❌ | 5 |

示例：
```bash
./cscan-worker -k abc123 -s http://192.168.1.100:8888 -n worker-01 -c 10
```

## 系统服务配置

### Linux Systemd

创建服务文件 `/etc/systemd/system/cscan-worker.service`：

```ini
[Unit]
Description=CSCAN Worker
After=network.target

[Service]
Type=simple
User=root
ExecStart=/opt/cscan/cscan-worker -k <install_key> -s http://<api_host>:8888 -n worker-01
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

启用服务：
```bash
sudo systemctl daemon-reload
sudo systemctl enable cscan-worker
sudo systemctl start cscan-worker
```

查看状态：
```bash
sudo systemctl status cscan-worker
```

### Windows 服务

使用 NSSM 将 Worker 注册为 Windows 服务：

```powershell
# 下载 NSSM
# https://nssm.cc/download

# 安装服务
nssm install cscan-worker "C:\cscan\cscan-worker.exe" "-k <install_key> -s http://<api_host>:8888"

# 启动服务
nssm start cscan-worker
```

## 多 Worker 部署

### 同一服务器多 Worker

```bash
# Worker 1
./cscan-worker -k <key> -s http://api:8888 -n worker-01 &

# Worker 2
./cscan-worker -k <key> -s http://api:8888 -n worker-02 &

# Worker 3
./cscan-worker -k <key> -s http://api:8888 -n worker-03 &
```

### 多服务器部署

在不同服务器上分别部署 Worker，使用相同的安装密钥和 API 地址。

## Worker 管理

### 查看 Worker 状态

在 Web 界面「系统设置」→「Worker 管理」中查看：
- Worker 名称
- 在线状态
- 最后心跳时间
- 已执行任务数

### 删除 Worker

1. 停止 Worker 进程
2. 在 Web 界面删除 Worker 记录

## 网络要求

Worker 需要能够访问：
- API 服务端口（默认 8888）
- 扫描目标网络

如果 Worker 部署在内网，需要确保：
- 能访问 API 服务
- 能访问需要扫描的目标

## 扫描工具依赖

Worker 镜像已内置以下工具：
- Naabu（端口扫描）
- Nmap（服务识别）
- Httpx（Web 探测）
- Nuclei（漏洞扫描）
- Subfinder（子域名枚举）

如使用二进制部署，需要手动安装这些工具。

### 安装扫描工具

**Naabu**
```bash
go install -v github.com/projectdiscovery/naabu/v2/cmd/naabu@latest
```

**Httpx**
```bash
go install -v github.com/projectdiscovery/httpx/cmd/httpx@latest
```

**Nuclei**
```bash
go install -v github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest
```

**Subfinder**
```bash
go install -v github.com/projectdiscovery/subfinder/v2/cmd/subfinder@latest
```

**Nmap**
```bash
# Ubuntu/Debian
sudo apt install nmap

# CentOS/RHEL
sudo yum install nmap

# macOS
brew install nmap
```

## 故障排查

### Worker 无法连接

1. 检查网络连通性：
```bash
curl http://<api_host>:8888/api/health
```

2. 检查安装密钥是否正确

3. 检查防火墙设置

### Worker 频繁离线

1. 检查网络稳定性
2. 查看 Worker 日志
3. 增加心跳超时时间

### 扫描任务失败

1. 检查扫描工具是否安装
2. 检查目标网络是否可达
3. 查看任务详情中的错误信息

## 下一步

- [本地开发](./development.md) - 搭建开发环境
- [分布式架构](../advanced/distributed.md) - 深入了解分布式设计
