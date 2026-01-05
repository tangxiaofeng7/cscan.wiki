# API 接口

CSCAN 提供 REST API 接口，支持与其他系统集成。

## 认证方式

### JWT Token

所有 API 请求需要携带 JWT Token：

```
Authorization: Bearer <token>
```

### 获取 Token

```http
POST /api/user/login
Content-Type: application/json

{
  "username": "admin",
  "password": "123456"
}
```

响应：
```json
{
  "code": 0,
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIs...",
    "expireAt": 1704067200
  }
}
```

## 通用响应格式

```json
{
  "code": 0,
  "msg": "success",
  "data": {}
}
```

| 字段 | 说明 |
|------|------|
| code | 状态码，0 表示成功 |
| msg | 状态消息 |
| data | 响应数据 |

## 工作空间 API

### 获取工作空间列表

```http
GET /api/workspace/list
```

响应：
```json
{
  "code": 0,
  "data": {
    "list": [
      {
        "id": "xxx",
        "name": "默认工作空间",
        "description": "",
        "createTime": "2024-01-01T00:00:00Z"
      }
    ],
    "total": 1
  }
}
```

### 创建工作空间

```http
POST /api/workspace/create
Content-Type: application/json

{
  "name": "新工作空间",
  "description": "描述信息"
}
```

### 删除工作空间

```http
DELETE /api/workspace/delete?id=xxx
```

## 任务 API

### 获取任务列表

```http
GET /api/task/list?workspaceId=xxx&page=1&pageSize=20
```

响应：
```json
{
  "code": 0,
  "data": {
    "list": [
      {
        "id": "xxx",
        "taskId": "task-001",
        "name": "扫描任务",
        "target": "192.168.1.0/24",
        "status": "SUCCESS",
        "progress": 100,
        "createTime": "2024-01-01T00:00:00Z"
      }
    ],
    "total": 10
  }
}
```

### 创建任务

```http
POST /api/task/create
Content-Type: application/json

{
  "workspaceId": "xxx",
  "name": "扫描任务",
  "target": "192.168.1.0/24",
  "profileId": "xxx"
}
```

### 启动任务

```http
POST /api/task/start
Content-Type: application/json

{
  "id": "xxx"
}
```

### 暂停任务

```http
POST /api/task/pause
Content-Type: application/json

{
  "id": "xxx"
}
```

### 停止任务

```http
POST /api/task/stop
Content-Type: application/json

{
  "id": "xxx"
}
```

### 删除任务

```http
DELETE /api/task/delete?id=xxx
```

## 资产 API

### 获取资产列表

```http
GET /api/asset/list?workspaceId=xxx&page=1&pageSize=20
```

查询参数：
| 参数 | 说明 |
|------|------|
| workspaceId | 工作空间 ID |
| page | 页码 |
| pageSize | 每页数量 |
| keyword | 搜索关键词 |
| port | 端口筛选 |
| service | 服务筛选 |
| app | 指纹筛选 |

响应：
```json
{
  "code": 0,
  "data": {
    "list": [
      {
        "id": "xxx",
        "authority": "192.168.1.1:80",
        "host": "192.168.1.1",
        "port": 80,
        "service": "http",
        "title": "Welcome",
        "app": ["nginx", "php"],
        "riskScore": 60,
        "riskLevel": "medium"
      }
    ],
    "total": 100
  }
}
```

### 获取资产详情

```http
GET /api/asset/detail?id=xxx
```

### 删除资产

```http
DELETE /api/asset/delete?id=xxx
```

### 批量删除资产

```http
POST /api/asset/batchDelete
Content-Type: application/json

{
  "ids": ["xxx", "yyy"]
}
```

### 导出资产

```http
GET /api/asset/export?workspaceId=xxx&format=excel
```

## 漏洞 API

### 获取漏洞列表

```http
GET /api/vul/list?workspaceId=xxx&page=1&pageSize=20
```

查询参数：
| 参数 | 说明 |
|------|------|
| workspaceId | 工作空间 ID |
| severity | 漏洞等级 |
| keyword | 搜索关键词 |

响应：
```json
{
  "code": 0,
  "data": {
    "list": [
      {
        "id": "xxx",
        "name": "SQL Injection",
        "severity": "high",
        "host": "192.168.1.1",
        "url": "http://192.168.1.1/search",
        "createTime": "2024-01-01T00:00:00Z"
      }
    ],
    "total": 50
  }
}
```

### 获取漏洞详情

```http
GET /api/vul/detail?id=xxx
```

## 统计 API

### 资产统计

```http
GET /api/stats/asset?workspaceId=xxx
```

响应：
```json
{
  "code": 0,
  "data": {
    "total": 1000,
    "portStats": [
      {"port": 80, "count": 500},
      {"port": 443, "count": 300}
    ],
    "serviceStats": [
      {"service": "http", "count": 600},
      {"service": "ssh", "count": 200}
    ],
    "appStats": [
      {"app": "nginx", "count": 400},
      {"app": "apache", "count": 200}
    ]
  }
}
```

### 漏洞统计

```http
GET /api/stats/vul?workspaceId=xxx
```

响应：
```json
{
  "code": 0,
  "data": {
    "total": 100,
    "severityStats": {
      "critical": 5,
      "high": 20,
      "medium": 50,
      "low": 25
    }
  }
}
```

## Worker API

### 获取 Worker 列表

```http
GET /api/worker/list
```

响应：
```json
{
  "code": 0,
  "data": {
    "list": [
      {
        "id": "xxx",
        "name": "worker-01",
        "status": "online",
        "lastHeartbeat": "2024-01-01T00:00:00Z",
        "taskCount": 100
      }
    ]
  }
}
```

### 获取安装密钥

```http
GET /api/worker/installKey
```

响应：
```json
{
  "code": 0,
  "data": {
    "key": "xxx",
    "command": "./cscan-worker -k xxx -s http://api:8888"
  }
}
```

## 在线数据源 API

### FOFA 搜索

```http
POST /api/online/fofa/search
Content-Type: application/json

{
  "query": "domain=\"example.com\"",
  "page": 1,
  "size": 100
}
```

### 导入资产

```http
POST /api/online/import
Content-Type: application/json

{
  "workspaceId": "xxx",
  "source": "fofa",
  "assets": [
    {
      "host": "192.168.1.1",
      "port": 80
    }
  ]
}
```

## 错误码

| 错误码 | 说明 |
|--------|------|
| 0 | 成功 |
| 1001 | 参数错误 |
| 1002 | 认证失败 |
| 1003 | 权限不足 |
| 1004 | 资源不存在 |
| 1005 | 操作失败 |
| 5000 | 服务器错误 |

## SDK 示例

### Python

```python
import requests

class CScanClient:
    def __init__(self, base_url, token):
        self.base_url = base_url
        self.headers = {"Authorization": f"Bearer {token}"}
    
    def get_assets(self, workspace_id, page=1, page_size=20):
        url = f"{self.base_url}/api/asset/list"
        params = {
            "workspaceId": workspace_id,
            "page": page,
            "pageSize": page_size
        }
        resp = requests.get(url, params=params, headers=self.headers)
        return resp.json()
    
    def create_task(self, workspace_id, name, target, profile_id):
        url = f"{self.base_url}/api/task/create"
        data = {
            "workspaceId": workspace_id,
            "name": name,
            "target": target,
            "profileId": profile_id
        }
        resp = requests.post(url, json=data, headers=self.headers)
        return resp.json()

# 使用示例
client = CScanClient("http://localhost:8888", "your-token")
assets = client.get_assets("workspace-id")
print(assets)
```

### Go

```go
package main

import (
    "bytes"
    "encoding/json"
    "net/http"
)

type CScanClient struct {
    BaseURL string
    Token   string
}

func (c *CScanClient) GetAssets(workspaceId string) (map[string]interface{}, error) {
    req, _ := http.NewRequest("GET", c.BaseURL+"/api/asset/list?workspaceId="+workspaceId, nil)
    req.Header.Set("Authorization", "Bearer "+c.Token)
    
    client := &http.Client{}
    resp, err := client.Do(req)
    if err != nil {
        return nil, err
    }
    defer resp.Body.Close()
    
    var result map[string]interface{}
    json.NewDecoder(resp.Body).Decode(&result)
    return result, nil
}
```

## 下一步

- [分布式架构](./distributed.md) - 多节点扩展
- [故障排查](../troubleshooting.md) - 问题诊断
