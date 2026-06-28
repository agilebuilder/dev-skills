# ssh-remote

在 AI 无交互终端环境中通过 SSH 连接远程 Linux 服务器并执行命令。

## 适用场景

- 需要远程登录服务器查看日志、部署服务、排查问题；
- 需要在 AI 会话中上传或下载远程文件；
- 希望在 Windows (Git Bash)、macOS、Linux 多平台下都能使用。

## 触发方式

在支持 skills 的 AI 工具中，使用以下方式触发：

- **自然语言**：
  - "帮我连上 192.168.1.100 看一下 Nginx 日志"
  - "用 SSH 把本地文件传到服务器"
  - "远程执行 apt-get update"

- **显式调用**（部分平台支持）：
  - `$ssh-remote`
  - `/ssh-remote`

## 主要能力

1. **零依赖连接**：优先使用系统自带 OpenSSH，通过 `SSH_ASKPASS` 机制实现无交互密码认证；
2. **密钥认证**：支持生成 SSH 密钥并上传公钥，实现长期免密登录；
3. **文件传输**：支持 `scp` 上传和下载文件；
4. **多平台适配**：覆盖 Windows (Git Bash)、macOS、Linux。

## 使用示例

### 示例 1：执行单条远程命令

```
用户：连上 192.168.1.100 执行 df -h。

AI：使用 SSH_ASKPASS 方式执行：
cat > /tmp/ssh_pass.sh << 'SCRIPT'
#!/bin/bash
echo '服务器密码'
SCRIPT
chmod 700 /tmp/ssh_pass.sh
SSH_ASKPASS=/tmp/ssh_pass.sh DISPLAY=dummy:0 \
ssh -o StrictHostKeyChecking=no root@192.168.1.100 "df -h"
rm -f /tmp/ssh_pass.sh
```

### 示例 2：上传本地文件

```
用户：把 local-file.txt 传到服务器 /tmp/ 目录。

AI：
# 先按示例 1 创建 /tmp/ssh_pass.sh，传输完成后删除
SSH_ASKPASS=/tmp/ssh_pass.sh DISPLAY=dummy:0 \
  scp -o StrictHostKeyChecking=no local-file.txt root@192.168.1.100:/tmp/
rm -f /tmp/ssh_pass.sh
```

## 前置条件

- 本地系统已安装 OpenSSH；
- 已知远程服务器地址、用户名、密码或私钥。

## 注意事项

- 密码临时脚本用完后会立即删除；
- 长期使用的服务器建议配置 SSH 密钥认证；
- 不要在项目文件中硬编码密码。
- `StrictHostKeyChecking=no` 仅适合临时自动化或受控环境；生产环境应校验主机指纹并使用 known_hosts。
