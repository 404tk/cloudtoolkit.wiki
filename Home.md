CloudToolKit（简称 `ctk`）是一款面向**授权环境**的云安全验证框架，用于在所有者已明确授权的云账号、Lab、POC 环境中模拟真实的云攻击路径、身份滥用、资源操作等行为，帮助防御方验证 CSPM、CNAPP 以及相关云检测与调查平台的覆盖范围、遥测质量与调查能力。

工具提供两种使用形态：

- **交互式 REPL**（仿照 msf 的三层嵌套）：贴近人工攻防节奏，配合 AccessKey 会话缓存做完整流程演练
- **无人值守 CLI**（headless）：单条命令完成"枚举 / 创删账户 / 列桶 / 下发命令"，便于编排到 CI、scenario 脚本、Runbook 中

> ⚠️ 责任使用：本工具仅用于自有环境、实验室环境或已获显式授权的客户测试环境。不得用于未授权访问、第三方滥用或真实入侵活动。

## 安装

### 二进制安装
下载对应平台的 [最新版本](https://github.com/404tk/cloudtoolkit/releases)。

### 源码编译
```
git clone https://github.com/404tk/cloudtoolkit.git
cd cloudtoolkit/
go build --ldflags "-s -w" -trimpath -o ctk cmd/main.go
```

## 支持的云厂商

阿里云（alibaba）、AWS、腾讯云（tencent）、华为云（huawei）、Azure、火山引擎（volcengine）、京东云（jdcloud）、GCP、UCloud（ucloud），共 9 家。

## 常用命令

- `use <provider>` — 进入某个云厂商会话
- `sessions` — [会话管理](https://github.com/404tk/cloudtoolkit/wiki/%E4%BC%9A%E8%AF%9D%E7%AE%A1%E7%90%86)
- `demo` — [演示回放模式](https://github.com/404tk/cloudtoolkit/wiki/demo%E5%9B%9E%E6%94%BE%E6%A8%A1%E5%BC%8F)（provider 会话内，用确定性 fixture 无凭据跑通流程）
- `help [topic]` — 按当前所在模式输出上下文帮助
- `show payloads` — 列出当前可用的验证 payload

无 REPL 直接出结果时使用 [无人值守模式](https://github.com/404tk/cloudtoolkit/wiki/%E6%97%A0%E4%BA%BA%E5%80%BC%E5%AE%88%E6%A8%A1%E5%BC%8F)，例：`ctk tencent ls host -P lab-tencent --json`。

## 验证 Payload

所有 payload 均支持旧名兼容（别名 → 规范名自动解析），新场景建议直接使用规范名。

| 规范名（别名） | 说明 | 当前支持的厂商 |
| --- | --- | --- |
| `cloudlist` | [云资源枚举](https://github.com/404tk/cloudtoolkit/wiki/%E4%BA%91%E8%B5%84%E6%BA%90%E6%9E%9A%E4%B8%BE) — 验证 CSPM/CNAPP 清单覆盖度 | 全部 9 家（覆盖资源类别因厂商而异） |
| `iam-user-check`（别名 `backdoor-user`） | [IAM 用户验证](https://github.com/404tk/cloudtoolkit/wiki/IAM%E7%94%A8%E6%88%B7%E9%AA%8C%E8%AF%81) — 验证身份遥测与持久化检测 | alibaba / aws / tencent / huawei / volcengine / jdcloud / ucloud（7 家） |
| `bucket-check`（别名 `bucket-dump`） | [存储桶导出](https://github.com/404tk/cloudtoolkit/wiki/%E5%AD%98%E5%82%A8%E6%A1%B6%E5%AF%BC%E5%87%BA) — 验证存储可见性与调查能力 | alibaba / aws / tencent / huawei / volcengine / jdcloud（6 家） |
| `event-check`（别名 `event-dump`） | [告警事件导出](https://github.com/404tk/cloudtoolkit/wiki/%E5%91%8A%E8%AD%A6%E4%BA%8B%E4%BB%B6%E5%AF%BC%E5%87%BA) — 验证告警上下文与调查链路 | alibaba（1 家） |
| `instance-cmd-check`（别名 `exec-command`） | [云主机命令执行](https://github.com/404tk/cloudtoolkit/wiki/%E4%BA%91%E4%B8%BB%E6%9C%BA%E5%91%BD%E4%BB%A4%E6%89%A7%E8%A1%8C) — 验证命令执行遥测与调查关联 | alibaba / tencent / volcengine / jdcloud（4 家） |
| `rds-account-check`（别名 `database-account`） | [云数据库创建账户](https://github.com/404tk/cloudtoolkit/wiki/%E4%BA%91%E6%95%B0%E6%8D%AE%E5%BA%93%E5%88%9B%E5%BB%BA%E8%B4%A6%E6%88%B7) — 验证数据库访问控制可见性 | alibaba（1 家） |

未支持某 payload 的 provider 会以 `<provider> does not support ...` 形式优雅降级，不会 panic 或泄漏请求。
