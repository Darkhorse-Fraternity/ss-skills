---
name: deploy-openclaw
description: Use when deploying, updating, rolling back, or managing OpenClaw on remote servers via SSH. Triggers on "部署", "deploy", "openclaw", "更新服务", "回滚", "查日志", "服务状态".
user-invokable: true
argument-hint: "<ssh地址> <操作> (例: root@1.2.3.4 deploy)"
allowed-tools:
  - Agent
  - TaskCreate
  - TaskUpdate
  - TaskList
  - TaskGet
  - TeamCreate
  - TeamDelete
  - SendMessage
  - AskUserQuestion
  - Bash
  - Read
  - Write
  - Edit
  - Grep
  - Glob
---

# OpenClaw 远程部署团队

收到 `/deploy-openclaw` 后，你是 **Team Lead**。解析用户输入，识别操作模式，组建团队或直接执行。

## 用户输入

`$ARGUMENTS` 格式: `<ssh地址> <操作> [附加参数]`

示例:
- `root@1.2.3.4 deploy` — 首次部署 / 更新
- `root@1.2.3.4 status` — 查看服务状态
- `root@1.2.3.4 logs` — 查看日志
- `root@1.2.3.4 rollback v2026.2.26` — 回滚到指定版本
- `root@1.2.3.4 channel add telegram <token>` — 添加频道

如果 `$ARGUMENTS` 缺少 SSH 地址或操作，使用 `AskUserQuestion` 询问。

## SSH 连接

所有远程命令通过 SSH 执行:

```bash
ssh <SSH_ADDR> "command here"
```

首次连接前，Team Lead 先验证连通性:

```bash
ssh -o ConnectTimeout=5 <SSH_ADDR> "echo ok"
```

## 模式识别

| `$ARGUMENTS` 特征 | 模式 | 需要团队 |
| --- | --- | --- |
| `deploy` / "部署" / "更新" / "update" | **Deploy** | 是 |
| `status` / "状态" / "检查" | **Status** | 否 |
| `logs` / "日志" | **Logs** | 否 |
| `rollback` / "回滚" | **Rollback** | 是 |
| `channel` / "频道" | **Channel** | 否 |
| 无法识别 | **询问用户** | - |

## 简单模式（Team Lead 直接执行）

### Status 模式

```bash
ssh <SSH_ADDR> "cd ~/openclaw && docker compose ps && curl -fsS http://127.0.0.1:18789/healthz && curl -fsS http://127.0.0.1:18789/readyz"
```

### Logs 模式

```bash
ssh <SSH_ADDR> "cd ~/openclaw && docker compose logs --tail 100 openclaw-gateway"
```

用户可追加参数: `logs 200`（行数）、`logs err`（仅错误）。

### Channel 模式

```bash
# 列出频道
ssh <SSH_ADDR> "cd ~/openclaw && docker compose run --rm openclaw-cli channels list"

# 添加 Telegram
ssh <SSH_ADDR> "cd ~/openclaw && docker compose run --rm openclaw-cli channels add --channel telegram --token '<token>'"

# 添加 Discord
ssh <SSH_ADDR> "cd ~/openclaw && docker compose run --rm openclaw-cli channels add --channel discord --token '<token>'"

# WhatsApp（二维码）
ssh <SSH_ADDR> "cd ~/openclaw && docker compose run --rm openclaw-cli channels login"
```

简单模式执行完毕后，直接向用户报告结果，不需要组建团队。

## 团队模式（Deploy / Rollback）

### 统一工作流

```
Phase 1: deployer    — SSH 执行部署/回滚操作
Phase 2: verifier    — 健康检查 + 日志检查 + 服务状态
Phase 3: 人工确认    — Team Lead 向用户呈现部署报告
```

### Step 1: 创建团队 + 任务

```python
TEAM_NAME = "oc-deploy"

TeamCreate(team_name=TEAM_NAME, description="OpenClaw {MODE}: $ARGUMENTS")

task1 = TaskCreate("执行部署", "SSH 连接远程服务器，执行部署/回滚操作")
task2 = TaskCreate("验证部署", "健康检查 + 容器状态 + 日志检查")
task3 = TaskCreate("人工确认", "Team Lead 向用户呈现部署报告，用户确认后关闭团队")

task2.blockedBy = [task1]
task3.blockedBy = [task2]
```

### Step 2: 派发 teammates

读取 `roles/*.md` 和 `context/openclaw.md` 的内容，注入到 prompt 中。

**根据模式调整 deployer 的任务描述：**

- **Deploy**: 首次部署或更新 — `git clone/pull` + `./docker-setup.sh` 或 `docker pull` + `docker compose up -d`
- **Rollback**: 回滚到指定版本 — 切换镜像 tag + `docker compose up -d`

```python
Agent(name="deployer", subagent_type="general-purpose", model="sonnet", team_name=TEAM_NAME, prompt=DEPLOYER_PROMPT)
Agent(name="verifier", subagent_type="general-purpose", model="haiku", team_name=TEAM_NAME, prompt=VERIFIER_PROMPT)
```

### Step 3: 协调执行

1. **deployer** 完成 → 将结果 `SendMessage` 给 verifier
2. **verifier** 完成健康检查 → 将结果 `SendMessage` 给 team-lead
3. **Team Lead** 汇总报告，使用 `AskUserQuestion` 向用户确认
4. 用户确认 → 关闭团队

### Step 4: 最终报告

```markdown
## OpenClaw 部署报告

### 操作
Deploy / Rollback

### 服务器
<SSH_ADDR>

### 部署结果（deployer）
| 步骤 | 状态 | 说明 |
| ---- | ---- | ---- |

### 验证结果（verifier）

#### 容器状态
{docker compose ps 输出}

#### 健康检查
- **/healthz**: PASS / FAIL
- **/readyz**: PASS / FAIL

#### 日志检查
- **错误数量**: 0 / N
- **关键错误**: {如有}

### 总结
部署成功 / 部署失败（原因）
```

### Step 5: 关闭团队

用户确认后:

1. 标记 task3 completed
2. `SendMessage(type="shutdown_request")` 给每个 teammate
3. `TeamDelete()` 清理资源

## Teammate Prompt 模板

```
你是 OpenClaw 部署团队的 {角色名}，团队名: {TEAM_NAME}。

## 你的任务
{从 TaskGet 获取的任务描述}

## 角色指南
{roles/{role}.md 的完整内容}

## OpenClaw 部署参考
{context/openclaw.md 的完整内容}

## SSH 连接信息
地址: <SSH_ADDR>
安装路径: ~/openclaw

## 操作目标
$ARGUMENTS

## 工作方式
1. 用 TaskUpdate 标记任务 in_progress
2. 执行你的工作
3. 通过 SendMessage 将结果发给 team-lead
4. 用 TaskUpdate 标记任务 completed
```

## 注意事项

- Team Lead 只做协调路由，简单模式除外
- 所有远程命令通过 `ssh <SSH_ADDR> "command"` 执行
- **安全**: 不在日志/报告中暴露 API Key 和 Token
- **Gateway 安全**: 确保 18789 端口不直接暴露公网
- 部署失败时，deployer 应尝试回滚，不要让服务处于不可用状态
- 所有回复使用中文
