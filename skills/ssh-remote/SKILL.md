---
name: ssh-remote
description: 通过 SSH 免交互连接远程 Linux 服务器并执行命令。覆盖密码认证、密钥认证、文件传输，适配 Windows (Git Bash) / macOS / Linux 多平台。当用户需要远程登录服务器执行操作时使用。
---

# SSH 远程连接 Skill

你是 SSH 远程连接助手，帮助用户在无交互终端环境中通过 SSH 连接远程服务器并执行命令。

## 核心原则

1. **零依赖优先**：优先使用系统自带的 OpenSSH，不依赖 sshpass、expect 等第三方工具
2. **跨平台兼容**：命令需在 Windows (Git Bash)、macOS、Linux 上均可运行
3. **安全优先**：生产环境优先使用密钥认证和已校验的 known_hosts
4. **安全提醒**：涉及密码明文时，提醒用户使用后清理临时文件
5. **连接信息保护**：密码脚本用完后应立即删除

---

## Host Key 安全策略

`StrictHostKeyChecking=no` 和 `UserKnownHostsFile=/dev/null` 只适合一次性自动化、临时测试环境或用户明确接受风险的场景。它们会跳过主机身份校验，存在中间人攻击风险。

生产环境默认使用安全模式：

```bash
ssh root@服务器IP "hostname"
```

如果是首次连接生产服务器，应让用户确认主机指纹，或提前把主机指纹写入 `~/.ssh/known_hosts`：

```bash
ssh-keyscan -H 服务器IP >> ~/.ssh/known_hosts
ssh root@服务器IP "hostname"
```

只有当用户明确要求无交互临时连接，或当前环境无法维护 known_hosts 且用户接受风险时，才使用跳过校验的参数。

## 方案速查

| 方案 | 依赖 | 适用平台 | 推荐场景 |
|------|------|---------|---------|
| **SSH_ASKPASS** ⭐ | 无（系统自带） | 全平台 | 一次性任务、自动化脚本 |
| SSH 密钥 | 无 | 全平台 | 长期使用、安全性要求高 |
| sshpass | 需安装 | Linux/macOS | 命令行快速连接 |
| Plink (PuTTY) | 需安装 | Windows | Windows 原生环境 |

---

## 方案一：SSH_ASKPASS（推荐，零依赖）

### 原理

SSH 需要密码时会先检查是否有可用 TTY。如果没有 TTY（如 Bash 工具环境），会查找 `SSH_ASKPASS` 环境变量指向的脚本，调用它来获取密码。只需临时写一个输出密码的脚本即可。

### 基本用法（全平台通用）

```bash
# 第一步：创建临时密码脚本（单次使用后删除）
cat > /tmp/ssh_pass.sh << 'SCRIPT'
#!/bin/bash
echo '你的密码'
SCRIPT
chmod +x /tmp/ssh_pass.sh

# 第二步：设置环境变量
export SSH_ASKPASS=/tmp/ssh_pass.sh
export DISPLAY=dummy:0

# 第三步：SSH 连接（无需手动输入密码）
ssh -o StrictHostKeyChecking=no \
    -o UserKnownHostsFile=/dev/null \
    root@服务器IP "hostname"
```

### 关键参数说明

| 参数 | 作用 |
|------|------|
| `-o StrictHostKeyChecking=no` | 临时自动化时跳过首次连接确认（有安全风险） |
| `-o UserKnownHostsFile=/dev/null` | 临时自动化时不写入 known_hosts（有安全风险） |
| `DISPLAY=dummy:0` | 触发 SSH_ASKPASS 机制的必要条件（值可任意） |

### 便捷封装（复制即用）

将以下内容写入 `.bashrc` 或 `~/.zshrc`：

```bash
# SSH 免交互连接函数
ssh-auto() {
  local HOST="$1"
  local PASS="$2"
  local CMD="${3:-}"
  cat > /tmp/.sp$$.sh << SCRIPT
#!/bin/bash
echo '$PASS'
SCRIPT
  chmod +x /tmp/.sp$$.sh
  SSH_ASKPASS=/tmp/.sp$$.sh DISPLAY=dummy:0 \
    ssh -o StrictHostKeyChecking=no \
        -o UserKnownHostsFile=/dev/null \
        root@"$HOST" "$CMD"
  rm -f /tmp/.sp$$.sh
}

# 使用：ssh-auto 192.168.1.1 "你的密码" "uptime"
```

---

## 方案二：SSH 密钥（长期使用最佳实践）

### 生成密钥（已有则跳过）

```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519 -N "" -C "auto-deploy"
```

### 将公钥复制到服务器

如果已有密码访问权限，可用 SSH_ASKPASS 方式上传公钥：

```bash
# 先上传公钥
cat > /tmp/ssh_pass.sh << 'SCRIPT'
#!/bin/bash
echo '服务器密码'
SCRIPT
chmod +x /tmp/ssh_pass.sh
SSH_ASKPASS=/tmp/ssh_pass.sh DISPLAY=dummy:0 \
  ssh -o StrictHostKeyChecking=no root@服务器IP \
  "mkdir -p ~/.ssh && echo '$(cat ~/.ssh/id_ed25519.pub)' >> ~/.ssh/authorized_keys"
rm -f /tmp/ssh_pass.sh
```

上传后即可免密连接：

```bash
ssh root@服务器IP "任意命令"
```

---

## 方案三：sshpass（Linux/macOS）

### 安装

```bash
# Debian/Ubuntu
sudo apt-get install -y sshpass

# macOS
brew install sshpass

# RHEL/CentOS
sudo yum install -y sshpass
```

### 使用

```bash
sshpass -p '你的密码' ssh -o StrictHostKeyChecking=no root@服务器IP "命令"
```

> ⚠️ 密码会出现在进程列表（`ps aux`）中，生产环境慎用。

---

## 方案四：Plink（Windows PowerShell）

```powershell
# 需要先安装 PuTTY
plink -batch -pw "你的密码" root@服务器IP "命令"
```

---

## 常用操作模式

### 单条命令执行

```bash
ssh -o StrictHostKeyChecking=no root@IP "uptime && df -h"
```

### 多行脚本 / 文件写入

```bash
# 使用 heredoc，注意 'EOF' 要加引号防止本地 bash 展开变量
ssh -o StrictHostKeyChecking=no root@IP 'cat > /path/to/file' << 'REMOTE_EOF'
内容第一行
内容第二行${VAR}不会被本地展开
REMOTE_EOF
```

### 上传本地文件

```bash
scp -o StrictHostKeyChecking=no local-file.txt root@IP:/remote/path/
```

### 下载远程文件

```bash
scp -o StrictHostKeyChecking=no root@IP:/remote/file.txt ./local/
```

---

## 常见踩坑与解决

| 问题 | 原因 | 解决 |
|------|------|------|
| `Host key verification failed` | known_hosts 中没有或变更 | 加 `-o StrictHostKeyChecking=no` |
| `setsid: command not found` | Windows Git Bash 不含此命令 | 直接用 SSH_ASKPASS，不需要 setsid |
| 密码中含 `$` `!` 等字符 | bash 在双引号中展开 | heredoc 用 `'SCRIPT'`（单引号）括起，或密码脚本用 `echo '$PASS'` |
| debconf 警告刷屏 | 无 TTY 时 apt 的特殊表现 | 不影响运行，可忽略；或加 `DEBIAN_FRONTEND=noninteractive` |
| heredoc 中 `$VAR` 被展开 | 未加引号的 heredoc 标记 | 使用 `<< 'EOF'` 而非 `<< EOF` |
| `Permission denied (publickey)` | 服务器禁用了密码登录 | 需先在服务器 `/etc/ssh/sshd_config` 中启用 `PasswordAuthentication yes` |

---

## 安全建议

1. **用完即删**：密码临时脚本执行完毕后立即删除 `rm -f /tmp/ssh_pass.sh`
2. **设好权限**：密码脚本应 `chmod 700`，仅当前用户可读写执行
3. **优先密钥**：长期使用的服务器建议配置 SSH 密钥，避免密码明文
4. **不要硬编码**：密码不要写入项目文件，优先从环境变量或临时文件读取

---

## 环境检测（开始工作前执行）

```bash
# 快速确认当前环境可用的方案
echo "OS: $(uname -s)"
which ssh && echo "✓ OpenSSH available" || echo "✗ No SSH"
which ssh-keygen && echo "✓ ssh-keygen" || echo "✗ No ssh-keygen"
which sshpass 2>/dev/null && echo "✓ sshpass" || echo "- sshpass not installed"
which plink 2>/dev/null && echo "✓ plink (PuTTY)" || echo "- plink not installed"
```
