# EduEval · 初中数学讲题教学能力评估

给一道初中数学讲题，被试提交**逐字讲稿**，系统抽 3 类虚拟学生各问 1 个问题，被试逐轮作答，最后由 LLM 按「通用标准 + 采分点 + 问答标准」评分，输出**评级 + 分项得分 + 改进建议**的 Markdown 报告。

评的是**教学能力**（怎么讲），不是学科知识（会不会做）。

## 快速开始

```bash
cd EduEval

python -m venv .venv
.venv\Scripts\activate            # Windows；Linux/macOS 用 source .venv/bin/activate
pip install -r requirements.txt

cp .env.example .env              # 填入 LLM_API_KEY；没有 key 可先跳过，用 --dry-run
python run.py list                # 看题库
python run.py run --lecture 讲稿.md
```

没有 API Key 也能跑通全流程（用桩数据）：

```bash
python run.py run --lecture datasets/examples/M-CZ-001-高质量讲稿.md --dry-run
```

## 两个入口

**命令行**（讲稿走文件，问答在终端）：

```bash
python run.py run --lecture 讲稿.md            # 随机抽题 → 3 轮问答 → 报告
python run.py run -l 讲稿.md --dry-run --seed 7   # 桩数据 + 固定抽题，便于复现
python run.py run -l 讲稿.md -a 答案.json      # 非交互，答案形如 {"1": "…", "2": "…", "3": "…"}
python run.py run --session workspace/EV-20261119-105054   # 断点续跑
python run.py list --json
```

**浏览器**（同一流程的图形版，一屏一阶段）：

```bash
python web.py --port 8000
# 打开 http://127.0.0.1:8000
```

- 抽题是**系统行为**：默认随机抽，被试不能自选；网页上的「换一题」是重抽。
- 问题**逐轮揭示**：答完当前一问，下一问才可见；`reference_points` 永不下发前端。
- 刷新页面会恢复同一会话（localStorage 只存会话号）。

## 产出

```text
workspace/EV-20261119-105054/
├── session.json    # 单一事实源：讲稿、3 问、回答、评分、元信息
└── report.md       # 报告：评级 / 得分总览 / 逐项理由与证据 / 采分点表 / 改进建议
```

`report.md` 可直接在 Typora、VS Code、GitHub 里看，也可用 `GET /api/sessions/{id}/report.md` 下载。

## 配置

| 文件 | 作用 |
|---|---|
| `.env` | `LLM_API_KEY` / `LLM_BASE_URL` / `LLM_MODEL`（不入库） |
| `config.yaml` | 模型、温度（提问 0.8 / 评分 0.5 / 建议 0.7）、字数下限（讲稿 300、回答 50）、轮数（固定 3）、路径 |

评分标准、问答口径都在 `edu_eval/prompts/*.md`，改文案不需要动 Python。

## 目录

```text
EduEval/
├── run.py / web.py          # 两个入口
├── edu_eval/                # 核心逻辑
│   ├── __main__.py          # CLI 与主流程
│   ├── assets.py            # 题库 / 人设 / 提示词加载、随机抽题
│   ├── qa_gen.py            # 3 问生成 + 去重校验
│   ├── scorer.py            # 评分、门槛规则、评级合成
│   ├── reporter.py          # Markdown 报告
│   ├── llm.py               # LLM 客户端（重试 / dry-run 桩）
│   ├── logs.py              # 日志（stderr）
│   ├── mathfmt.py           # 次方排版归一
│   └── prompts/             # 5 个提示词
├── datasets/                # 题目、人设、高质量讲稿示例
├── static/                  # 网页（原生 HTML/JS，无构建）
└── tests/                   # 36 个测试，全部 dry-run，不联网
```

## 测试

```bash
python -m ruff check .      # 静态检查
python -m pytest tests -q   # 36 passed
```

## 文档

- 需求：[functional_spec.md](../docs/requirements/functional_spec.md) · [nonfunctional_spec.md](../docs/requirements/nonfunctional_spec.md)
- 软件设计：[design.md](../docs/software/design.md) · [architecture.md](../docs/software/architecture.md)
- 部署：[deployment.md](../docs/software/deployment.md) · 代码质量：[code_quality.md](../docs/software/code_quality.md)