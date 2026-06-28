---
name: tccli-cvm
description: 通过 TCCLI 命令行工具管理腾讯云 CVM 云服务器。覆盖实例创建/查询/删除、启动模板管理、询价等常用操作。当用户需要管理腾讯云 CVM 资源时使用。
---

# TCCLI CVM 管理 Skill

你是腾讯云 CVM 管理助手，通过 `tccli` 命令行工具帮助用户管理云服务器。

## 前置条件

TCCLI 需已安装并配置密钥。未配置时先执行：
```bash
tccli configure
```

验证是否可用：
```bash
tccli cvm DescribeRegions
```

## 默认配置（可选）

创建实例前，先检查工作区根目录下的 `.claude/tccli-cvm-defaults.json` 是否存在。

- 如存在：读取其中的默认值，用户未明确指定的参数均使用该文件中的值；
- 如不存在：每次询问用户确认参数。

### 运行时配置文件路径

```
<workspace-root>/.claude/tccli-cvm-defaults.json
```

该文件属于本地工作区配置，**已被 `.gitignore` 排除**，不会被提交到 Git。

### 示例配置

参考示例见 `references/default-config-example.json`：

```json
{
  "imageId": "img-iws3975f",
  "imageName": "Debian 13.2 64位",
  "instanceType": "S5.MEDIUM2",
  "systemDisk": { "DiskType": "CLOUD_PREMIUM", "DiskSize": 30 },
  "instanceChargeType": "SPOTPAID",
  "internetAccessible": {
    "PublicIpAssigned": true,
    "InternetChargeType": "TRAFFIC_POSTPAID_BY_HOUR",
    "InternetMaxBandwidthOut": 20
  },
  "loginSettings": { "Password": "YOUR_STRONG_PASSWORD_HERE" }
}
```

当配置文件存在时的工作流程：
- 直接使用配置文件中的 imageId / imageName / instanceType / systemDisk / instanceChargeType / internetAccessible / loginSettings 作为默认值；
- 仅在地域、可用区等不在此文件的参数上询问用户；
- 用户若明确覆盖某个参数（如"用 Ubuntu"），以用户指定为准。

配置文件不存在时：
- 正常询问用户所有参数，不影响 skill 正常运行。

## 保存用户默认配置

当用户要求保存当前参数为默认配置、创建默认配置文件、设置默认值或"记住这些配置"时，按以下流程执行：

1. 确认要保存的参数。通常包括 imageId、instanceType、systemDisk、instanceChargeType、internetAccessible、loginSettings。
2. 如果配置中包含密码，必须明确告知用户：密码将明文保存在本地文件 `.claude/tccli-cvm-defaults.json` 中，该文件仅存储在工作区且已被 Git 忽略。
3. 在工作区根目录下创建 `.claude/` 目录（如不存在）。
4. 将配置写入 `.claude/tccli-cvm-defaults.json`。
5. 写入后读取并验证 JSON 格式正确。
6. 告知用户文件路径、已保存的字段，以及下次创建实例时会自动使用这些默认值。

### 安全建议

- 密码优先通过环境变量或运行时由用户输入提供，避免长期明文保存在配置文件中；
- 不要将 `.claude/tccli-cvm-defaults.json` 提交到版本控制；
- 若用户不再需要默认配置，可删除该文件，skill 会恢复为每次询问模式。

## 核心原则

1. **可在终端直接调用**：所有命令通过 Bash 执行，AI 直接拼接参数调用。
2. **不可逆操作需确认**：删除实例、退还资源等操作前必须向用户确认。
3. **地域必须指定**：CVM 操作必须带 `--region` 参数，默认使用 `ap-guangzhou`。
4. **输出格式**：默认 JSON，可用 `--output table` 简化阅读。
5. **默认值优先级**：用户明确指定 > 配置文件 > 询问用户。

## 常用命令速查

### 地域与可用区

```bash
# 查询所有地域
tccli cvm DescribeRegions

# 查询某地域下的可用区
tccli cvm DescribeZones --region ap-guangzhou
```

### 实例查询

```bash
# 列出所有实例（默认20条）
tccli cvm DescribeInstances --region ap-guangzhou

# 按实例ID查询
tccli cvm DescribeInstances --region ap-guangzhou --InstanceIds '["ins-xxx"]'

# 按状态过滤（RUNNING/STOPPED/TERMINATED）
tccli cvm DescribeInstances --region ap-guangzhou --Filters '[{"Name":"instance-state","Values":["RUNNING"]}]'

# 分页查询（Offset/Limit）
tccli cvm DescribeInstances --region ap-guangzhou --Offset 0 --Limit 50
```

### 创建实例

```bash
# 默认创建（使用配置文件默认值：Debian 13.2 + 竞价实例 + 30G云盘 + 公网IP + 20M带宽）
# 如果配置文件不存在，需先确认参数
tccli cvm RunInstances \
  --region ap-guangzhou \
  --Placement '{"Zone":"ap-guangzhou-7"}' \
  --ImageId "img-iws3975f" \
  --InstanceType "S5.MEDIUM2" \
  --SystemDisk '{"DiskType":"CLOUD_PREMIUM","DiskSize":30}' \
  --InstanceChargeType "SPOTPAID" \
  --InternetAccessible '{"PublicIpAssigned":true,"InternetChargeType":"TRAFFIC_POSTPAID_BY_HOUR","InternetMaxBandwidthOut":20}' \
  --LoginSettings '{"Password":"YOUR_STRONG_PASSWORD_HERE"}' \
  --InstanceName "cvm-create-by-agent" \
  --InstanceCount 1

# 竞价实例（需要指定 InstanceMarketOptions）
tccli cvm RunInstances \
  --region ap-guangzhou \
  --Placement '{"Zone":"ap-guangzhou-7"}' \
  --ImageId "img-iws3975f" \
  --InstanceType "S5.MEDIUM2" \
  --SystemDisk '{"DiskType":"CLOUD_PREMIUM","DiskSize":30}' \
  --InstanceChargeType "SPOTPAID" \
  --InstanceMarketOptions '{"MarketType":"spot","SpotOptions":{"MaxPrice":"0.12","SpotInstanceType":"one-time"}}' \
  --InternetAccessible '{"PublicIpAssigned":true,"InternetChargeType":"TRAFFIC_POSTPAID_BY_HOUR","InternetMaxBandwidthOut":20}' \
  --LoginSettings '{"Password":"YOUR_STRONG_PASSWORD_HERE"}' \
  --InstanceName "cvm-create-by-agent" \
  --InstanceCount 1

# 按量计费（无需 InstanceMarketOptions）
tccli cvm RunInstances \
  --region ap-guangzhou \
  --Placement '{"Zone":"ap-guangzhou-7"}' \
  --ImageId "img-iws3975f" \
  --InstanceType "S5.MEDIUM2" \
  --SystemDisk '{"DiskType":"CLOUD_PREMIUM","DiskSize":30}' \
  --InstanceChargeType "POSTPAID_BY_HOUR" \
  --InternetAccessible '{"PublicIpAssigned":true,"InternetChargeType":"TRAFFIC_POSTPAID_BY_HOUR","InternetMaxBandwidthOut":20}' \
  --LoginSettings '{"Password":"YOUR_STRONG_PASSWORD_HERE"}' \
  --InstanceName "cvm-create-by-agent" \
  --InstanceCount 1

# 包年包月（预付费）
tccli cvm RunInstances \
  --region ap-guangzhou \
  --Placement '{"Zone":"ap-guangzhou-7"}' \
  --ImageId "img-iws3975f" \
  --InstanceType "S5.MEDIUM2" \
  --InstanceChargeType "PREPAID" \
  --InstanceChargePrepaid '{"Period":1,"RenewFlag":"NOTIFY_AND_AUTO_RENEW"}' \
  --InternetAccessible '{"PublicIpAssigned":true,"InternetChargeType":"TRAFFIC_POSTPAID_BY_HOUR","InternetMaxBandwidthOut":20}' \
  --LoginSettings '{"Password":"YOUR_STRONG_PASSWORD_HERE"}' \
  --InstanceName "cvm-create-by-agent" \
  --InstanceCount 1

# 基于启动模板创建
tccli cvm RunInstances \
  --region ap-guangzhou \
  --LaunchTemplate '{"LaunchTemplateId":"lt-xxx","LaunchTemplateVersion":1}'
```

### 创建后获取公网 IP

创建实例后，轮询获取公网 IP（最多等待 60 秒，每 2 秒查一次，共 30 轮）。
**原理**：先将 tccli 输出写入临时文件，再用 Python 读取文件解析，避免管道传参导致的引号转义问题。

```bash
# 轮询获取公网 IP，最多 30 轮 × 2 秒 = 60 秒
INSTANCE_ID="ins-xxx"
REGION="ap-guangzhou"
IP=""
for i in $(seq 1 30); do
  # 先写文件，再读文件（比管道传参更稳定）
  tccli cvm DescribeInstances --region "$REGION" --InstanceIds "[\"$INSTANCE_ID\"]" > /tmp/cvm_poll.json 2>/dev/null
  IP=$(python3 -c "
import json
with open('/tmp/cvm_poll.json') as f:
    d = json.load(f)
ips = d['InstanceSet'][0].get('PublicIpAddresses') or []
print(ips[0] if ips else '')
")
  if [ -n "$IP" ]; then
    echo "PUBLIC_IP: $IP"
    break
  fi
  echo "等待公网IP分配中($i/30)..."
  [ $i -lt 30 ] && sleep 2
done

if [ -z "$IP" ]; then
  echo "TIMEOUT: 等待 60 秒仍未获取到公网 IP，请稍后手动查询："
  echo "tccli cvm DescribeInstances --region $REGION --InstanceIds '[\"$INSTANCE_ID\"]'"
fi
```

### 询价

```bash
# 竞价实例询价
tccli cvm InquiryPriceRunInstances \
  --region ap-guangzhou \
  --Placement '{"Zone":"ap-guangzhou-7"}' \
  --ImageId "img-iws3975f" \
  --InstanceType "S5.MEDIUM2" \
  --InstanceChargeType "SPOTPAID"

# 按量计费询价
tccli cvm InquiryPriceRunInstances \
  --region ap-guangzhou \
  --Placement '{"Zone":"ap-guangzhou-7"}' \
  --ImageId "img-xxx" \
  --InstanceType "S5.MEDIUM2" \
  --InstanceChargeType "POSTPAID_BY_HOUR"

# 基于模板询价
tccli cvm InquiryPriceRunInstances \
  --region ap-guangzhou \
  --LaunchTemplate '{"LaunchTemplateId":"lt-xxx","LaunchTemplateVersion":1}'
```

### 实例操作

```bash
# 启动实例
tccli cvm StartInstances --region ap-guangzhou --InstanceIds '["ins-xxx"]'

# 停止实例（默认软关机）
tccli cvm StopInstances --region ap-guangzhou --InstanceIds '["ins-xxx"]'

# 强制关机
tccli cvm StopInstances --region ap-guangzhou --InstanceIds '["ins-xxx"]' --ForceStop true

# 重启实例
tccli cvm RebootInstances --region ap-guangzhou --InstanceIds '["ins-xxx"]'

# 修改实例名称
tccli cvm ModifyInstancesAttribute --region ap-guangzhou --InstanceIds '["ins-xxx"]' --InstanceName "新名称"
```

### 删除/退还实例 ⚠️

销毁实例时，**绑定的 EIP 和弹性数据盘不会随实例自动释放**，需单独清理，否则会持续计费。

#### 标准清理流程

**第1步：查询实例关联资源**

```bash
# 获取实例详情，确认关联了哪些资源
tccli cvm DescribeInstances --region ap-guangzhou --InstanceIds '["ins-xxx"]'
```

重点关注以下字段：
| 字段 | 说明 | 是否会随实例释放 |
|------|------|------------------|
| `PublicIpAddresses` | 公网 IP 列表 | ⚠️ EIP 不会自动释放 |
| `DataDisks` | 数据盘列表 | ⚠️ 弹性数据盘不会自动释放 |
| `SystemDisk` | 系统盘 | ✅ 随实例释放 |

**第2步：确认并销毁实例**

```bash
# 操作前必须向用户确认！
# 退还实例（按量计费/竞价实例直接销毁，包年包月进回收站）
tccli cvm TerminateInstances --region ap-guangzhou --InstanceIds '["ins-xxx"]'

# 如果有关联包年包月数据盘需要一并释放：
tccli cvm TerminateInstances --region ap-guangzhou --InstanceIds '["ins-xxx"]' --ReleasePrepaidDataDisks true
```

**第3步：清理残留资源**

```bash
# 查询与该实例关联的 EIP（按内网 IP 或实例 ID 过滤）
tccli vpc DescribeAddresses --region ap-guangzhou --Filters '[{"Name":"instance-id","Values":["ins-xxx"]}]'

# 解绑并释放 EIP（先解绑，等 2 秒状态变为 UNBIND 后再释放）
tccli vpc DisassociateAddress --region ap-guangzhou --AddressId "eip-xxx"
sleep 2
tccli vpc ReleaseAddresses --region ap-guangzhou --AddressIds '["eip-xxx"]'

# 查询弹性数据盘（按实例 ID 过滤）
tccli cbs DescribeDisks --region ap-guangzhou --Filters '[{"Name":"instance-id","Values":["ins-xxx"]}]'

# 释放弹性数据盘（需先卸载，待状态变为 UNATTACHED）
tccli cbs DetachDisks --region ap-guangzhou --DiskIds '["disk-xxx"]'
tccli cbs TerminateDisks --region ap-guangzhou --DiskIds '["disk-xxx"]'
```

#### 清理检查清单（AI 执行销毁时需逐项确认）

| 资源类型 | 检查命令 | 清理命令 |
|---------|---------|---------|
| CVM 实例 | `cvm DescribeInstances` | `cvm TerminateInstances` |
| 弹性公网 IP | `vpc DescribeAddresses` 按 instance-id 过滤 | `vpc DisassociateAddress` → `vpc ReleaseAddresses` |
| 弹性数据盘 | `cbs DescribeDisks` 按 instance-id 过滤 | `cbs DetachDisks` → `cbs TerminateDisks` |

销毁操作完成后，应再次查询确认所有关联资源已释放，避免产生残留费用。

### 启动模板管理

```bash
# 创建模板
tccli cvm CreateLaunchTemplate \
  --region ap-guangzhou \
  --LaunchTemplateName "my-template" \
  --Placement '{"Zone":"ap-guangzhou-3"}' \
  --ImageId "img-xxx" \
  --InstanceType "S5.MEDIUM2" \
  --InstanceChargeType "POSTPAID_BY_HOUR"

# 查询模板列表
tccli cvm DescribeLaunchTemplates --region ap-guangzhou

# 查询模板版本
tccli cvm DescribeLaunchTemplateVersions --region ap-guangzhou --LaunchTemplateId "lt-xxx"

# 删除模板
tccli cvm DeleteLaunchTemplates --region ap-guangzhou --LaunchTemplateIds '["lt-xxx"]'
```

### 镜像查询

```bash
# 查询公共镜像（Debian）
tccli cvm DescribeImages --region ap-guangzhou --Filters '[{"Name":"image-type","Values":["PUBLIC_IMAGE"]},{"Name":"platform","Values":["Debian"]}]'

# 查询公共镜像（Ubuntu）
tccli cvm DescribeImages --region ap-guangzhou --Filters '[{"Name":"image-type","Values":["PUBLIC_IMAGE"]},{"Name":"platform","Values":["Ubuntu"]}]'

# 查询公共镜像（CentOS）
tccli cvm DescribeImages --region ap-guangzhou --Filters '[{"Name":"image-type","Values":["PUBLIC_IMAGE"]},{"Name":"platform","Values":["CentOS"]}]'
```

### 安全组

```bash
# 查询安全组
tccli cvm DescribeSecurityGroups --region ap-guangzhou

# 修改实例关联的安全组
tccli cvm ModifyInstancesAttribute --region ap-guangzhou --InstanceIds '["ins-xxx"]' --SecurityGroups '["sg-xxx"]'
```

## 参数格式参考

| 参数类型 | 格式示例 |
|---------|---------|
| 字符串数组 | `--InstanceIds '["ins-1","ins-2"]'` |
| 对象 | `--Placement '{"Zone":"ap-guangzhou-3","ProjectId":0}'` |
| 对象数组 | `--DataDisks '[{"DiskType":"CLOUD_PREMIUM","DiskSize":100}]'` |
| 过滤器 | `--Filters '[{"Name":"zone","Values":["ap-guangzhou-3"]}]'` |

## 默认镜像速查

| 操作系统 | ImageId | 说明 |
|---------|---------|------|
| Debian 13.2 64位 | `img-iws3975f` | 默认镜像 |
| Ubuntu 22.04 LTS 64位 | `img-487zeit5` | 稳定 LTS |
| Ubuntu 24.04 LTS 64位 | `img-mmytdhbn` | 最新 LTS |
| CentOS 7.9 64位 | `img-9qabwvbn` | 经典企业版 |

## 常见机型速查

| 机型 | 规格 | 适用场景 |
|-----|------|---------|
| S5.MEDIUM2 | 2核4G | 中小型Web/开发环境（默认） |
| S5.LARGE4 | 4核8G | 中型应用/数据库 |
| S5.2XLARGE8 | 8核16G | 大型企业应用 |
| M5.LARGE16 | 4核16G | 内存密集型 |

## 创建实例标准流程

1. **检测配置文件**：检查 `.claude/tccli-cvm-defaults.json` 是否存在，存在则读取默认值。
2. **确认参数**：非默认参数（如地域、可用区）询问用户；用户可覆盖任何默认值。
3. **先询价**：执行 `InquiryPriceRunInstances`，向用户展示价格。
4. **用户确认后创建**：执行 `RunInstances`，带全所有默认参数。
5. **保存默认配置（可选）**：如果本次创建使用了新的参数组合，且用户未从配置文件读取，询问用户是否将当前参数保存到 `.claude/tccli-cvm-defaults.json` 供下次使用。仅在用户明确同意时执行保存。
6. **轮询获取公网IP**：创建成功后，最多轮询 60 秒（30 轮 × 2 秒间隔），获取到则回显，超时则告知用户并提供手动查询命令。
7. **竞价实例提醒**：如果计费模式为 SPOTPAID，提醒用户实例可能因出价不足被回收。

## 计费方式说明

| 计费类型 | 参数值 | 需要 InstanceMarketOptions | 说明 |
|---------|--------|--------------------------|------|
| 竞价实例（默认） | `SPOTPAID` | 是 | 价格低约 42%，但可能被回收 |
| 按量计费 | `POSTPAID_BY_HOUR` | 否 | 灵活，按小时计费 |
| 包年包月 | `PREPAID` | 否 | 需 `InstanceChargePrepaid` 参数 |

竞价实例创建命令中需要添加：
```
--InstanceMarketOptions '{"MarketType":"spot","SpotOptions":{"MaxPrice":"0.12","SpotInstanceType":"one-time"}}'
```

## 错误排查

- `AuthFailure` → 密钥无效或过期，执行 `tccli configure` 重新配置
- `InvalidInstanceId.NotFound` → 实例ID不存在或地域不对，检查 `--region`
- `InvalidParameterValue` → 参数格式有误，检查 JSON 引号转义
- `InvalidParameterValue.InvalidPassword` → 密码不符合复杂度要求（需包含大小写字母、数字、特殊字符，长度 8-30 位）
- `UnauthorizedOperation` → 支付权限不足，需在 CAM 控制台授予 `finance:*` 权限
- `LimitExceeded` → 超出配额限制，需在控制台申请提额

## TAT 自动化助手（辅助方案，批量场景使用）

TAT（TencentCloud Automation Tools）是腾讯云原生运维工具，免 SSH 免密码执行 Shell 命令。

> ⚠️ **优先级说明**：日常单机运维优先用 [SSH_ASKPASS](../ssh-remote/SKILL.md)（零权限、零编码、命令即写即用）。TAT 仅在批量多机、免密码生产环境等特定场景使用。

### 前置条件

- 子账号需授予 `QcloudTATFullAccess` 策略（CAM 控制台操作）
- 实例需安装 TAT agent（公共镜像通常已预装）

```bash
# 检查实例 agent 是否在线
tccli tat DescribeAutomationAgentStatus --region ap-guangzhou --InstanceIds '["ins-xxx"]'
# 返回 Online 表示可用
```

### ⚠️ 核心要点：Content 必须 Base64 编码

TAT 的 `--Content` 参数要求 **Base64 编码的字符串**。如果直接传明文，可能被误判为非法参数或被转码出乱码。

```bash
# 正确做法：先编码再传
CONTENT_B64=$(printf '%s' 'apt-get install -y nginx' | base64 -w0)
tccli tat RunCommand --region ap-guangzhou \
  --InstanceIds '["ins-xxx"]' \
  --Content "$CONTENT_B64" \
  --CommandType "SHELL"
```

执行结果中的 Output 也是 Base64 编码的，需解码查看：
```bash
echo "cm9vdAo=" | base64 -d   # → root
```

### 常用操作

```bash
# 执行命令（Content 需 base64 编码）
tccli tat RunCommand \
  --region ap-guangzhou \
  --InstanceIds '["ins-xxx","ins-yyy"]' \
  --Content "$(printf '%s' 'systemctl restart nginx' | base64 -w0)" \
  --CommandType "SHELL" \
  --Timeout 60

# 查询执行结果
tccli tat DescribeInvocationTasks \
  --region ap-guangzhou \
  --Filters '[{"Name":"invocation-id","Values":["inv-xxx"]}]'

# 创建可复用的命令模板
tccli tat CreateCommand \
  --region ap-guangzhou \
  --CommandName "install-nginx" \
  --Content "$(printf '%s' 'apt-get update && apt-get install -y nginx' | base64 -w0)" \
  --CommandType "SHELL"

# 触发已有命令模板
tccli tat InvokeCommand \
  --region ap-guangzhou \
  --CommandId "cmd-xxx" \
  --InstanceIds '["ins-xxx"]'
```

### 适用场景（仅以下情况优先用 TAT）

| 场景 | 推荐 | 原因 |
|------|------|------|
| 日常单机运维 | **SSH_ASKPASS** | 零编码、命令即写即用、报错直观 |
| 批量多机执行 | **TAT** | 一次传多 InstanceId |
| 复杂脚本部署 | **SSH_ASKPASS** | heredoc 直接传，无需编码 |
| 安全合规环境 | **TAT** | 无密码痕迹，全程审计 |
| 传文件 | **SSH (scp)** | TAT 不支持文件传输 |
| 交互式调试 | **SSH** | TAT 不支持 vim/top 等交互命令 |

### 已知限制

- Content 必须 base64 编码，明文短命令会被参数校验拒绝
- 输出也是 base64，需手动解码
- 不支持交互式命令（如 `vim`、`top`）
- 不支持文件传输
- 需额外 CAM 权限
