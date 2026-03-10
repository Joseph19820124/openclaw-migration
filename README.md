# OpenClaw AMI 跨 Region 迁移测试计划

## Context

OpenClaw 运行在 us-west-1 的 EC2 实例 (52.53.246.54) 上，所有依赖都在本地磁盘。需要测试将其打成 AMI 后复制到另一个 Region 启动，验证 OpenClaw 功能是否完整。

## 步骤

### Step 1: 创建 AMI（源 Region: us-west-1）

```bash
# 获取实例 ID（通过 IP 查找）
aws ec2 describe-instances \
  --region us-west-1 \
  --filters "Name=ip-address,Values=52.53.246.54" \
  --query "Reservations[0].Instances[0].InstanceId" --output text

# 创建 AMI（会自动创建 EBS snapshot）
aws ec2 create-image \
  --region us-west-1 \
  --instance-id <INSTANCE_ID> \
  --name "openclaw-migration-test-$(date +%Y%m%d)" \
  --description "OpenClaw full stack for cross-region migration test" \
  --no-reboot
# --no-reboot: 不停机创建，避免影响运行中的服务
# 记录返回的 ImageId (ami-xxx)
```

等待 AMI 创建完成：

```bash
aws ec2 wait image-available --region us-west-1 --image-ids <AMI_ID>
```

### Step 2: 复制 AMI 到目标 Region

选一个目标 Region（建议 us-east-1，你那边已有其他实例）：

```bash
aws ec2 copy-image \
  --region us-east-1 \
  --source-region us-west-1 \
  --source-image-id <AMI_ID> \
  --name "openclaw-migration-test-$(date +%Y%m%d)" \
  --description "Copied from us-west-1"
# 记录返回的新 ImageId
```

等待复制完成：

```bash
aws ec2 wait image-available --region us-east-1 --image-ids <NEW_AMI_ID>
```

### Step 3: 在目标 Region 启动实例

```bash
# 确保目标 Region 有 key pair（如果没有，先导入）
aws ec2 describe-key-pairs --region us-east-1

# 如果没有 key pair，导入现有公钥
aws ec2 import-key-pair \
  --region us-east-1 \
  --key-name ec2-claude-code \
  --public-key-material fileb://~/.ssh/ec2-claude-code.pub

# 创建或选择安全组（需要开放 SSH 22 端口，以及 OpenClaw 需要的端口）
aws ec2 create-security-group \
  --region us-east-1 \
  --group-name openclaw-test \
  --description "OpenClaw migration test"

aws ec2 authorize-security-group-ingress \
  --region us-east-1 \
  --group-name openclaw-test \
  --protocol tcp --port 22 --cidr 0.0.0.0/0

# 启动实例
aws ec2 run-instances \
  --region us-east-1 \
  --image-id <NEW_AMI_ID> \
  --instance-type t3.micro \
  --key-name ec2-claude-code \
  --security-groups openclaw-test \
  --count 1
```

### Step 4: 连接并验证

```bash
# 获取新实例公网 IP
aws ec2 describe-instances \
  --region us-east-1 \
  --filters "Name=image-id,Values=<NEW_AMI_ID>" \
  --query "Reservations[0].Instances[0].PublicIpAddress" --output text

# SSH 连接
ssh -i ~/.ssh/ec2-claude-code ec2-user@<NEW_IP>
```

**验证清单：**

```bash
# 1. Node.js 环境
source ~/.nvm/nvm.sh
node --version          # 应该是 v22.22.0
npm --version           # 应该是 10.9.4

# 2. OpenClaw
which openclaw
openclaw --version      # 应该是 2026.3.1

# 3. 配置文件完整性
cat ~/.openclaw/openclaw.json   # 检查配置
cat ~/.acpx/config.json         # 检查 acpx 配置
cat ~/bin/gemini-acp            # 检查 Gemini wrapper
ls ~/.nvm/                      # NVM 目录

# 4. API Keys（检查是否保留）
# Gemini API key 在 gemini-acp wrapper 中
grep -i "key\|token" ~/bin/gemini-acp

# 5. 尝试启动 OpenClaw
openclaw start  # 或你平时用的启动命令

# 6. acpx 测试
npx acpx claude exec "echo hello"
```

### Step 5: 清理测试资源

测试完成后记得清理：

```bash
# 终止测试实例
aws ec2 terminate-instances --region us-east-1 --instance-ids <TEST_INSTANCE_ID>

# 删除目标 Region 的 AMI 和 snapshot
aws ec2 deregister-image --region us-east-1 --image-id <NEW_AMI_ID>
# 还需要删除对应的 EBS snapshot

# 可选：删除源 Region 的 AMI
aws ec2 deregister-image --region us-west-1 --image-id <AMI_ID>
```

## AMI 迁移后会保留 vs 会丢失的东西

### ✅ 会完整保留（在磁盘上的）

| 项目 | 路径 |
|------|------|
| OpenClaw 及配置 | `~/.openclaw/openclaw.json` |
| acpx 及配置 | `~/.acpx/config.json` |
| Node.js / nvm | `~/.nvm/` |
| Gemini ACP wrapper | `~/bin/gemini-acp` |
| 全局 npm 包 (codex, gemini) | nvm 下的 global node_modules |
| API Keys（写在配置文件中的） | 各 config 文件 |
| 系统包和设置 | 系统级 |
| crontab | 用户级 |

### ❌ 不会保留 / 需要重新配置

| 项目 | 原因 | 处理方式 |
|------|------|---------|
| Elastic IP | 绑定在源 Region | 新 Region 分配新 EIP |
| Security Groups | Region 级资源 | 需在新 Region 创建 |
| SSH Key Pair | Region 级资源 | 需导入到新 Region |
| IAM Instance Profile | 如有绑定需重新附加 | 在启动时指定 |
| 公网 IP 地址 | 每次启动分配新的 | 更新 DNS 或绑新 EIP |

### ⚠️ 需要注意

- **Telegram Bot Token**：在 OpenClaw 配置中，会跟 AMI 一起保留，新实例启动后 bot 会直接工作（但两个实例不能同时运行同一个 bot）
- **Region 相关硬编码**：检查配置中有没有写死 `us-west-1` 的地方
- **实例元数据**：如果代码用了 `169.254.169.254` 获取 Region 等信息，会自动适配新 Region

## 验证方式

1. SSH 登录新实例，逐项检查上述验证清单
2. 通过 Telegram 向 OpenClaw bot 发送测试命令
3. 测试 ACP spawn agent 功能是否正常
