# AI Voice Interview Assistant

基于 OpenClaw + ElevenLabs 的 AI 语音面试助手，可通过电话或网页进行模拟面试。

## 架构图

```
┌─────────────────────────────────────────────────────────────┐
│                        用户端                                 │
│  手机浏览器 →ElevenLabs Widget → 语音对话                    │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                     云服务器 (GCP)                           │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  OpenClaw Gateway (端口 18789)                      │   │
│  │  ┌─────────────────────────────────────────────┐   │   │
│  │  │  Nginx (HTTPS 代理)                          │   │   │
│  │  └─────────────────────────────────────────────┘   │   │
│  └─────────────────────────────────────────────────────┘   │
│                              │                               │
│                              ▼                               │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  LLM (Gemini / Claude)                             │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

## 所需服务

| 服务 | 用途 | 费用 |
|------|------|------|
| **ElevenLabs** | 语音识别 + 语音合成 | $0.01/分钟 |
| **OpenClaw** | AI 对话大脑 | 免费 |
| **GCP** | 服务器 | 按需 |
| **Cloudflare Tunnel** | 公网访问（可选） | 免费 |

## 快速开始

### 1. 服务器配置

#### 1.1 安装 OpenClaw

```bash
# 安装 OpenClaw
curl -sL https://get.openclaw.ai | bash

# 登录账号
openclaw auth login
```

#### 1.2 配置 OpenClaw

创建 `~/.openclaw/openclaw.json`：

```json
{
  "gateway": {
    "port": 18789,
    "http": {
      "endpoints": {
        "chatCompletions": {
          "enabled": true
        }
      }
    },
    "auth": {
      "mode": "token",
      "token": "你的token"
    }
  },
  "models": [
    {
      "provider": {
        "name": "google",
        "model": "gemini-2.0-flash-exp",
        "apiKey": "你的Google API Key"
      }
    }
  ]
}
```

#### 1.3 启动 Gateway

```bash
openclaw gateway run --bind lan --port 18789
```

#### 1.4 配置 Nginx + SSL

```bash
# 安装 nginx
apt-get install -y nginx

# 创建配置
cat > /etc/nginx/sites-available/openclaw << 'EOF'
server {
    listen 80;
    listen 443 ssl;
    server_name 你的服务器IP;
    
    ssl_certificate /etc/ssl/certs/openclaw.crt;
    ssl_certificate_key /etc/ssl/private/openclaw.key;
    
    location / {
        proxy_pass http://127.0.0.1:18789;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
EOF

# 启用配置
ln -sf /etc/nginx/sites-available/openclaw /etc/nginx/sites-enabled/
nginx -t && systemctl restart nginx
```

#### 1.5 开放防火墙端口

```bash
# GCP 防火墙
gcloud compute firewall-rules create allow-openclaw-443 --allow tcp:443 --source-ranges 0.0.0.0/0
gcloud compute firewall-rules create allow-openclaw-80 --allow tcp:80 --source-ranges 0.0.0.0/0
```

### 2. ElevenLabs 配置

#### 2.1 注册 ElevenLabs

1. 访问 https://elevenlabs.io 注册账号
2. 获取 API Key：https://elevenlabs.io/app/settings/api-keys
3. 选择语音：https://elevenlabs.io/app/voices

#### 2.2 创建 Voice Agent

1. 访问 https://elevenlabs.io/app/agents
2. 点击 **+ Create new agent** → 选择 **Voice Agent**
3. 配置 Custom LLM：

| 配置项 | 值 |
|--------|-----|
| Base URL | `https://你的服务器IP/v1/chat/completions` |
| Model | `gemini-2.0-flash-exp` |
| Authentication | Bearer Token |
| Token | 你的 OpenClaw Token |

4. 选择语音 Voice

#### 2.3 测试

点击 **Preview** 开始测试

### 3. 手机网页测试（可选）

创建测试网页 `index.html`：

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AI Interview</title>
</head>
<body style="font-family:sans-serif;padding:20px;text-align:center;">
    <h1>🤖 AI Interview Assistant</h1>
    <elevenlabs-convai agent-id="你的Agent ID"></elevenlabs-convai>
    <script src="https://unpkg.com/@elevenlabs/convai-widget-embed" async></script>
</body>
</html>
```

部署到服务器：

```bash
# 启动 HTTP 服务
python3 -m http.server 80

# 或使用 cloudflare tunnel
cloudflared tunnel --url http://localhost:80
```

## 面试 Skills 配置

在 `~/.openclaw/workspace/skills/interview-assistant/SKILL.md` 中配置面试流程：

```markdown
# Interview Assistant

## 30分钟面试流程

1. 开场 (2分钟) - 打招呼，确认候选人信息
2. 自我介绍 (3分钟)
3. 技术问题 (15分钟) - 算法、前端、系统设计
4. 系统设计 (5分钟)
5. 行为问题 (3分钟)
6. 反问环节 (2分钟)
7. 结束反馈

## 问题库

### 算法题
- Two Sum, Reverse Linked List, Valid Parentheses

### 前端专项
- 虚拟 DOM 原理、闭包、原型链、Event Loop

### 系统设计
- 设计短链接、设计消息推送
```

## 常见问题

### Q: 通话延迟怎么办？
A: 
- 使用服务器所在地区的 ElevenLabs API
- 升级网络带宽
- 考虑使用 Tailscale 替代 Cloudflare Tunnel

### Q: 如何降低成本？
A:
- 使用 Gemini Flash 等低价模型
- 优化 Skills 减少 token 消耗
- 设置通话时长限制

### Q: Twilio 验证失败怎么办？
A:
- ElevenLabs 方案不需要 Twilio
- 直接使用 ElevenLabs Voice Agent

## 项目结构

```
openclaw-interview/
├── README.md                 # 本文档
├── server/
│   ├── nginx.conf           # Nginx 配置
│   └── openclaw.json        # OpenClaw 配置示例
├── skills/
│   └── interview-assistant/ # 面试 Skills
├── web/
│   └── index.html           # 测试网页
└── docs/
    └── setup.md             # 详细安装指南
```

## License

MIT
