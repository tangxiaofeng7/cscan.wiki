# 自定义 POC

CSCAN 支持 Nuclei 格式的 POC，可以编写自定义漏洞检测规则。

## POC 格式

### 基础结构

```yaml
id: poc-id
info:
  name: POC 名称
  author: 作者
  severity: high
  description: 漏洞描述

http:
  - method: GET
    path:
      - "/vulnerable/path"
    matchers:
      - type: word
        words:
          - "vulnerable"
```

### 完整示例

```yaml
id: custom-rce-001
info:
  name: Custom RCE Vulnerability
  author: CSCAN
  severity: critical
  description: |
    自定义远程代码执行漏洞检测
  reference:
    - https://example.com/advisory
  tags: rce,custom

http:
  - method: POST
    path:
      - "/api/execute"
    headers:
      Content-Type: application/json
    body: '{"cmd":"id"}'
    matchers-condition: and
    matchers:
      - type: word
        words:
          - "uid="
          - "gid="
        condition: and
      - type: status
        status:
          - 200
```

## 漏洞等级

| 等级 | 说明 | 使用场景 |
|------|------|----------|
| critical | 严重 | RCE、SQL注入等 |
| high | 高危 | 敏感信息泄露、认证绕过 |
| medium | 中危 | XSS、CSRF 等 |
| low | 低危 | 信息泄露、配置问题 |
| info | 信息 | 技术检测、版本识别 |

## HTTP 请求

### GET 请求

```yaml
http:
  - method: GET
    path:
      - "/admin"
      - "/manager"
```

### POST 请求

```yaml
http:
  - method: POST
    path:
      - "/login"
    body: "username=admin&password=admin"
```

### 自定义 Header

```yaml
http:
  - method: GET
    path:
      - "/api/user"
    headers:
      Authorization: "Bearer {{token}}"
      X-Custom-Header: "value"
```

### Raw 请求

```yaml
http:
  - raw:
      - |
        POST /upload HTTP/1.1
        Host: {{Hostname}}
        Content-Type: multipart/form-data; boundary=----WebKitFormBoundary
        
        ------WebKitFormBoundary
        Content-Disposition: form-data; name="file"; filename="test.php"
        Content-Type: application/octet-stream
        
        <?php phpinfo(); ?>
        ------WebKitFormBoundary--
```

## 匹配器

### Word 匹配

```yaml
matchers:
  - type: word
    words:
      - "root:x:0:0"
      - "admin"
    condition: or
```

### 正则匹配

```yaml
matchers:
  - type: regex
    regex:
      - "password[\"']?\\s*[:=]\\s*[\"']?([^\"'\\s]+)"
```

### 状态码匹配

```yaml
matchers:
  - type: status
    status:
      - 200
      - 301
```

### 响应大小匹配

```yaml
matchers:
  - type: dsl
    dsl:
      - "content_length > 1000"
```

### 组合匹配

```yaml
matchers-condition: and
matchers:
  - type: word
    words:
      - "success"
  - type: status
    status:
      - 200
```

## 提取器

### 正则提取

```yaml
extractors:
  - type: regex
    name: version
    regex:
      - "Version: ([0-9.]+)"
    group: 1
```

### JSON 提取

```yaml
extractors:
  - type: json
    name: token
    json:
      - ".data.token"
```

### XPath 提取

```yaml
extractors:
  - type: xpath
    name: title
    xpath:
      - "//title/text()"
```

## 变量使用

### 内置变量

| 变量 | 说明 |
|------|------|
| {{BaseURL}} | 基础 URL |
| {{Hostname}} | 主机名 |
| {{Host}} | 主机（含端口） |
| {{Port}} | 端口 |
| {{Path}} | 路径 |
| {{Scheme}} | 协议 |

### 自定义变量

```yaml
variables:
  payload: "{{base64('admin:admin')}}"

http:
  - method: GET
    path:
      - "/api"
    headers:
      Authorization: "Basic {{payload}}"
```

## 多步骤请求

### 顺序请求

```yaml
http:
  - method: GET
    path:
      - "/login"
    extractors:
      - type: regex
        name: csrf_token
        regex:
          - 'name="csrf" value="([^"]+)"'
        group: 1
        internal: true

  - method: POST
    path:
      - "/login"
    body: "username=admin&password=admin&csrf={{csrf_token}}"
```

### Cookie 保持

```yaml
http:
  - method: GET
    path:
      - "/login"
    cookie-reuse: true
```

## POC 示例

### SQL 注入检测

```yaml
id: sql-injection-001
info:
  name: SQL Injection Detection
  author: CSCAN
  severity: high
  tags: sqli

http:
  - method: GET
    path:
      - "/search?id=1'"
      - "/search?id=1 AND 1=1"
      - "/search?id=1 AND 1=2"
    matchers-condition: or
    matchers:
      - type: word
        words:
          - "SQL syntax"
          - "mysql_fetch"
          - "ORA-"
          - "syntax error"
```

### 未授权访问

```yaml
id: unauthorized-access-001
info:
  name: Admin Panel Unauthorized Access
  author: CSCAN
  severity: high
  tags: unauth

http:
  - method: GET
    path:
      - "/admin"
      - "/admin/index.php"
      - "/administrator"
    matchers-condition: and
    matchers:
      - type: status
        status:
          - 200
      - type: word
        words:
          - "Dashboard"
          - "Admin Panel"
        condition: or
```

### 敏感文件泄露

```yaml
id: sensitive-file-001
info:
  name: Sensitive File Disclosure
  author: CSCAN
  severity: medium
  tags: exposure

http:
  - method: GET
    path:
      - "/.git/config"
      - "/.svn/entries"
      - "/WEB-INF/web.xml"
      - "/backup.sql"
    matchers-condition: and
    matchers:
      - type: status
        status:
          - 200
      - type: word
        words:
          - "[core]"
          - "svn:wc:ra_dav"
          - "<web-app"
          - "CREATE TABLE"
        condition: or
```

## 添加 POC

### 方式一：Web 界面

1. 进入「系统设置」→「POC 管理」
2. 点击「添加 POC」
3. 粘贴 POC 内容
4. 保存

### 方式二：文件上传

1. 创建 YAML 格式的 POC 文件
2. 进入「POC 管理」→「导入」
3. 上传 POC 文件

### 方式三：目录导入

将 POC 文件放入 `poc/custom/` 目录，系统自动加载。

## POC 测试

### 单目标测试

1. 进入「POC 管理」
2. 选择要测试的 POC
3. 输入测试目标
4. 点击「测试」

### 批量测试

在扫描任务中选择自定义 POC 进行批量测试。

## 最佳实践

### 编写建议

1. **精确匹配**：避免误报
2. **多条件验证**：提高准确率
3. **合理超时**：避免阻塞
4. **添加标签**：便于分类

### 安全建议

1. **无害检测**：避免破坏性操作
2. **授权使用**：确保有测试授权
3. **速率控制**：避免影响目标

## 下一步

- [分布式架构](./distributed.md) - 多节点扩展
- [API 接口](./api.md) - REST API 文档
