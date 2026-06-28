# Dev Skills

面向开发和运维的 AI Agent Skills，覆盖远程服务器操作、云资源管理等常见开发任务。

## 使用方式

将本仓库中的 `skills/` 目录配置到支持 Skills 的 AI Agent 工具中。每个子目录都是一个独立 Skill，入口文件统一为 `SKILL.md`。

## 安全说明

本仓库包含 SSH、云资源创建、云资源销毁等高风险操作指引。执行前应确认目标主机、地域、实例 ID、费用和销毁范围。涉及密码、Token、私钥和本地默认配置的内容不得提交到版本控制。

`ssh-remote` 中的 `StrictHostKeyChecking=no` 示例仅适合一次性自动化或受控环境。生产环境应优先使用已校验的 known_hosts、密钥认证和最小权限账号。

`tccli-cvm` 中的镜像 ID、机型、价格比例和地域可用性是示例值，实际使用前必须通过 TCCLI 或腾讯云控制台查询实时可用参数和价格。

## 包含的 Skills

| Skill | 说明 | 典型触发语 |
|---|---|---|
| [`ssh-remote`](skills/ssh-remote) | 在 AI 无交互终端环境中通过 SSH 连接远程 Linux 服务器并执行命令 | "远程登录服务器查看日志"、"通过 SSH 上传文件" |
| [`tccli-cvm`](skills/tccli-cvm) | 使用腾讯云 TCCLI 管理 CVM 云服务器实例 | "帮我创建一个腾讯云 CVM"、"查询我的 CVM 列表" |

## 发布前检查

见 [RELEASE_CHECKLIST.md](RELEASE_CHECKLIST.md)。

## License

MIT. See [LICENSE](LICENSE).
