# 系统部署

> 文档定位：把 EduEval 部署到 **Ubuntu 服务器**（有公网 IP），让用户用浏览器访问；另附本地/内网跑法。
> 面向：部署者；不含开发调试细节（见 [code_quality.md](code_quality.md)）。
> 配套：[architecture.md](architecture.md)（分层与单进程约束） · [design.md](design.md)（交互形态）

---

## 0. 部署形态

| 形态 | 入口 | 适用场景 |
|---|---|---|
| **CLI** | `python run.py run ...` | 研究者单人/批量评估 |
| **本地 Web** | `python web.py --port 8000` | 本机或内网试用 |
| **公网 Web**（本文重点） | Nginx → uvicorn（单进程） | 被试通过公网 IP/域名访问 |

公网部署的目标结构：

```text
用户浏览器 ── 80/443 ──> Nginx ── 127.0.0.1:8000 ──> uvicorn（web.py，单进程）
                                                       └─ workspace/<会话号>/session.json + report.md
```

Nginx 负责 TLS、限流、可选的 Basic Auth；应用只监听回环地址，**8000 端口不对公网开放**。

系统无数据库、无 Redis、无消息队列、无 GPU；所有状态落在 `workspace/<sessionId>/session.json`，可拷、可删、可归档。

---

## 1. 环境要求

| 项 | 要求 | 说明 |
|---|---|---|
| 操作系统 | Ubuntu 22.04 / 24.04（其他 Linux 同理） | 关键路径无平台特定调用 |
| Python | **3.10+** | 代码用了 `int \| None` 这类 3.10 语法 |
| 内存 | ≥ 512 MB | 纯文本处理 |
| 磁盘 | ≥ 1 GB（依赖 + 会话数据） | 单次会话 10~50 KB |
| 网络 | 可访问 LLM 服务（默认 `api.deepseek.com`） | 不通时只能 dry-run |

已验证依赖：`openai 1.54.4`、`pyyaml 6.0`、`fastapi 0.115.12`、`uvicorn 0.26.0`。

---

## 2. 系统准备

```bash
sudo apt update
sudo apt install -y python3 python3-venv python3-pip git nginx apache2-utils
sudo timedatectl set-timezone Asia/Shanghai   # 报告时间用本机时区

sudo ufw allow OpenSSH
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
```

> 云服务器（阿里云/腾讯云/AWS 等）还要在**安全组**放行 80/443；只开 ufw 不够。

---

## 3. 建运行用户并拉代码

```bash
sudo useradd -m -s /bin/bash edueval
sudo mkdir -p /opt/edueval
sudo chown edueval:edueval /opt/edueval

sudo -u edueval git clone https://github.com/<账号>/edueval.git /opt/edueval
```

仓库结构决定应用目录：

- 仓库根下有 `EduEval/`、`docs/` → 应用目录为 `/opt/edueval/EduEval`
- 仓库根直接是 `run.py`、`web.py`、`edu_eval/` → 应用目录为 `/opt/edueval`

**下文统一记作 `$APP`**，示例取 `/opt/edueval/EduEval`。先确认：

```bash
ls /opt/edueval/EduEval/web.py
```

---

## 4. 安装依赖（venv）

```bash
sudo -u edueval bash -c '
  cd /opt/edueval/EduEval
  python3 -m venv .venv
  .venv/bin/pip install -U pip
  .venv/bin/pip install -r requirements.txt
'
```

`requirements.txt` 只有 4 个直接依赖（openai / pyyaml / fastapi / uvicorn），测试用的 pytest 是注释掉的。

---

## 5. 配置密钥

```bash
sudo -u edueval bash -c '
  cd /opt/edueval/EduEval
  cp .env.example .env
  chmod 600 .env
'
sudo -u edueval nano /opt/edueval/EduEval/.env
```

内容三行（`=` 两边不要空格）：

```ini
LLM_API_KEY=sk-xxxxxxxxxxxxxxxx
LLM_BASE_URL=https://api.deepseek.com
LLM_MODEL=deepseek-chat
```

**权限要求**：`.env` 必须是 `edueval:edueval` + `600`。

```bash
ls -l /opt/edueval/EduEval/.env      # 应为 -rw------- edueval edueval
```

> 常见坑：用 `sudo nano` 或 `sudo cp` 创建的文件属主是 `root`，服务以 `edueval` 运行会**读不到密钥**（启动即 `PermissionError`，或静默降级成 dry-run）。修法：
> `sudo chown edueval:edueval /opt/edueval/EduEval/.env && sudo chmod 600 /opt/edueval/EduEval/.env`

变量含义：

| 变量 | 必填 | 默认 | 说明 |
|---|---|---|---|
| `LLM_API_KEY` | 是（真实调用） | 空 | 缺失时自动 dry-run |
| `LLM_BASE_URL` | 否 | `https://api.deepseek.com` | 任意 OpenAI 兼容端点 |
| `LLM_MODEL` | 否 | `deepseek-chat` | 需支持 JSON 输出与长上下文 |

可调运行参数在 `config.yaml`（温度、字数下限 300/50、轮数固定 3、路径）。配置在**进程启动时读一次**，改完要重启服务。

---

## 6. 先手工验证，再上服务

```bash
sudo -u edueval bash -c '
  cd /opt/edueval/EduEval
  .venv/bin/python run.py list
  .venv/bin/python run.py run \
    --lecture datasets/examples/M-CZ-001-高质量讲稿.md \
    --dry-run --out /tmp/ev_smoke
  ls /tmp/ev_smoke
'
```

预期：退出码 0，`/tmp/ev_smoke` 下有 `report.md` 与 `session.json`。这一步能过，说明代码、依赖、目录权限都对了。

再确认密钥读到了：

```bash
sudo -u edueval bash -c 'cd /opt/edueval/EduEval && .venv/bin/python -c "
from edu_eval.config import config
print(bool(config[\"llm\"][\"api_key\"]), config[\"llm\"][\"model\"])"'
```

输出 `True deepseek-chat` 才算配好。

---

## 7. systemd 常驻（必须单进程）

```bash
sudo tee /etc/systemd/system/edueval.service > /dev/null <<'EOF'
[Unit]
Description=EduEval web (single process)
After=network.target

[Service]
Type=simple
User=edueval
Group=edueval
WorkingDirectory=/opt/edueval/EduEval
Environment=PYTHONUNBUFFERED=1
ExecStart=/opt/edueval/EduEval/.venv/bin/python web.py --host 127.0.0.1 --port 8000
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now edueval
sudo systemctl status edueval --no-pager
```

要点：

- **不要加 `--workers`，也不要用 `gunicorn -w N`**。会话状态在进程内存，多进程会各存一份，用户刷新就丢进度。
- 应用自己会读 `.env`（`config.py`），所以 unit 里不需要 `EnvironmentFile`；如果要用，确保文件属主是 `edueval`。
- 服务日志走 stderr，进 journald：`sudo journalctl -u edueval -f`。

验收：

```bash
curl -s http://127.0.0.1:8000/api/health    # {"status":"ok"}
curl -s http://127.0.0.1:8000/api/config    # hasKey 应为 true
```

---

## 8. Nginx 反向代理

### 8.1 建密码文件（保留访问控制时）

```bash
sudo htpasswd -c /etc/nginx/.htpasswd evaluser    # 交互输入密码
```

这是**一个共享账号**：每个新浏览器首次访问会弹原生登录框，之后浏览器缓存，不再反复询问。

### 8.2 站点配置

```bash
sudo nano /etc/nginx/sites-available/edueval
```

```nginx
server {
    listen 80;
    server_name _;                 # 有域名就写 eval.example.com

    client_max_body_size 2m;

    auth_basic           "EduEval";
    auth_basic_user_file /etc/nginx/.htpasswd;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_http_version 1.1;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # 评分是一次同步 LLM 调用，可能 30~60 秒
        proxy_read_timeout 180s;
        proxy_send_timeout 180s;
    }
}
```

### 8.3 启用并顶掉默认站点

```bash
sudo ln -sf /etc/nginx/sites-available/edueval /etc/nginx/sites-enabled/edueval
sudo rm -f /etc/nginx/sites-enabled/default      # 否则访问到的是 Welcome to nginx!
sudo nginx -t
sudo systemctl reload nginx
```

验收：

```bash
curl -su evaluser:密码 http://127.0.0.1/ -o /dev/null -w '%{http_code}\n'   # 200
```

浏览器打开 `http://<公网IP>/`，登录后应看到 EduEval 三屏界面。

### 8.4 要不要访问控制

| 方案 | 体验 | 风险 | 适用 |
|---|---|---|---|
| **保留 Basic Auth** | 新浏览器先登录一次 | 低：挡住爬虫与误闯 | 公网长期开放 |
| **去掉 Auth** | 打开即用 | 高：API 额度被刷；会话 ID 可猜 | 临时演示 |
| **去掉 Auth + 限流** | 打开即用 | 中：额度有上限 | 小范围试用（同学/答辩） |

去掉 Auth：注释 `auth_basic` 两行 → `nginx -t && systemctl reload nginx`。

加限流（`/etc/nginx/nginx.conf` 的 `http {}` 内）：

```nginx
limit_req_zone $binary_remote_addr zone=edueval:10m rate=6r/m;    # 单个 IP 限请求 6 次/分钟
```

站点 `server {}` 内引用：

```nginx
limit_req zone=edueval burst=10 nodelay;
```

---

## 9. HTTPS

- **只有公网 IP**：Let's Encrypt 不签裸 IP。可先用 HTTP + Basic Auth；或套 Cloudflare（代理模式给 HTTPS）；或用 Cloudflare Tunnel。
- **有域名**（推荐）：域名 A 记录指向服务器 IP，然后：

```bash
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d eval.example.com
```

certbot 会自动改配置、加 80→443 跳转并续期。

> Basic Auth 的密码是明文传输的，**对外务必配 HTTPS**。

---

## 10. 数据、备份与清理

```text
$APP/
├── datasets/                 # 题目、人设、示例（人工维护，要备份）
├── edu_eval/prompts/         # 评分标准与提示词（要备份）
├── workspace/<会话号>/        # 运行时产物：session.json / report.md（含用户讲稿）
└── .env                      # 密钥（单独备份，不入库）
```

- **归档**：`workspace/<id>/session.json` + `report.md` 一起拷走即可复现一次评估。
- **清理**：按会话号删目录即可；注意删掉后对应下载链接会 404。
- **隐私**：`workspace/` 含被试讲稿，不要通过静态服务器暴露，也不要随手打包外发。
- **磁盘**：长期运行建议加个 cron 清理 30 天前的会话。

---

## 11. 日常运维

```bash
# 状态与日志
sudo systemctl status edueval --no-pager
sudo journalctl -u edueval -n 100 --no-pager

# 重启（改 .env / config.yaml / 代码后）
sudo systemctl restart edueval

# 更新代码
sudo -u edueval git -C /opt/edueval pull
sudo -u edueval /opt/edueval/EduEval/.venv/bin/pip install -r /opt/edueval/EduEval/requirements.txt
sudo systemctl restart edueval

# 改 Nginx 后
sudo nginx -t && sudo systemctl reload nginx
```

`session.json` 只增字段，升级后可继续使用旧会话。

---

## 12. 排障

| 现象 | 原因 | 处理 |
|---|---|---|
| 浏览器显示 **Welcome to nginx!** | `sites-enabled/default` 还在，或站点没启用 | `ls -l /etc/nginx/sites-enabled/`；删 default、确认 `edueval` 链接存在 |
| `.env` 报 **Permission denied** | 文件属主是 `root`（`sudo nano/cp` 建的） | `sudo chown edueval:edueval .env && sudo chmod 600 .env` |
| `hasKey: false` / 启动即 dry-run | `.env` 读不到（路径、属主、文件名） | 确认在 `$APP/.env`、属主 `edueval`、内容三行 |
| `systemctl enable` 报 **Bad message** | unit 文件带 CRLF/BOM，或指向坏链接 | `cat -A` 看 `^M`；用 `sudo tee` 重写；`sudo systemd-analyze verify …`；删 `multi-user.target.wants/edueval.service` 后重试 |
| `status=203/EXEC` | `ExecStart` 路径不对 | `ls $APP/.venv/bin/python`，改 unit 后 `daemon-reload` |
| 502 Bad Gateway | 应用没起来/崩了 | `systemctl status`、`journalctl -u edueval -n 50` |
| 提交后转圈然后 504 | Nginx 超时太短 | `proxy_read_timeout 180s` 并 reload |
| 413 Request Entity Too Large | 请求体超限 | `client_max_body_size 2m` |
| 页面能开但样式全无 | `/static` 没走应用 | 用 `location /` 全量代理，不要另加 `root` |
| 刷新后进度丢失 | 开了多 worker / 起了两份服务 | 必须单进程；检查 unit 与是否有重复进程 |
| 报告时间为 UTC | 服务器时区未设 | `timedatectl set-timezone Asia/Shanghai` 后重启 |
| 日志里 `UnicodeEncodeError: 'gbk'` | 仅 Windows 重定向场景 | 代码已处理；Linux 不会出现 |

---

## 13. 部署后冒烟清单

```bash
cd /opt/edueval/EduEval

# 1) 代码自检（可选，装了 pytest/ruff 才跑）
.venv/bin/python -m pytest -q                 # 期望 36 passed

# 2) 无网络链路
.venv/bin/python run.py run \
  --lecture datasets/examples/M-CZ-001-高质量讲稿.md \
  --dry-run --out /tmp/ev_smoke
# 期望：退出码 0，report.md 生成，评级「合格」

# 3) 服务与反代
curl -s http://127.0.0.1:8000/api/health
curl -su evaluser:密码 http://127.0.0.1/ -o /dev/null -w '%{http_code}\n'
```

最后用浏览器走一遍：抽题 → 贴讲稿（≥300 字）→ 三张问答卡逐轮作答 → 出报告 → 下载 Markdown。

真实模型链路单独验一次（去掉 `--dry-run`），并人工检查报告里的证据是否确实引用讲稿原文。

---

## 14. 本地/内网跑法（不部署 Nginx）

```bash
cd EduEval
source .venv/bin/activate
python run.py list                          # CLI
python web.py --port 8000                   # 本机浏览器访问 http://127.0.0.1:8000
python web.py --host 0.0.0.0 --port 8000    # 内网其他机器访问（自行评估风险）
```

`--dry-run` 用桩数据，不调用模型，也不需要密钥，适合界面走查与回归。