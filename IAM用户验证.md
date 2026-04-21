## 场景定位

`iam-user-check`用于在**授权环境**内完成 IAM 身份创建/删除/角色绑定等关键操作，验证 CSPM、CNAPP、CloudTrail / ActionTrail / CloudAudit 等平台能否：

- 检测到新增 / 删除 IAM 用户的身份事件
- 关联登录入口、登录 IP、凭据使用链路
- 触发针对"可疑持久化"的告警规则
- 在调查工作流中还原身份变更的上下文

> ⚠️ 责任使用：请使用独立的测试 IAM 命名前缀（例如 `ctk-validation-*`），验证完成后**立即清理**；仅在显式授权的云账号下执行。

## 创建测试 IAM 用户

支持阿里云、腾讯云、华为云、AWS；创建的用户默认赋予可登录控制台的权限，便于防御方观察完整的登录链路。

```
ctk > tencent > set payload iam-user-check
payload => iam-user-check
ctk > tencent > set metadata add ctk-validation-user '<your-strong-password>'
metadata => add ctk-validation-user <your-strong-password>
ctk > tencent > show options

Name      	Current Setting
----      	---------------
accesskey      	AKIDxxxxxxxxxxxxxxxxxEXAMPLE
metadata       	add ctk-validation-user <your-strong-password>
payload        	iam-user-check
provider       	tencent
region         	all
secretkey      	EXAMPLExxxxxxxxxxxxxxxxKEY
token
version        	Global
ctk > tencent > run

Username  	Password  	Login URL
--------  	--------  	---------
ctk-validation-user  	<your-strong-password>	https://cloud.tencent.com/login/subAccount/1234567890
```

> ℹ️ 口令建议使用你自己生成的随机强密码。项目配置里预置的默认口令（`config.yaml`）只是占位示例，不要在真实验证中直接复用。

## 清理测试 IAM 用户

```
ctk > tencent > set metadata del ctk-validation-user
metadata => del ctk-validation-user
ctk > tencent > run
[+] 12:00:00 ctk-validation-user user delete completed.
```

## 跨账号角色验证

阿里云、腾讯云支持创建一个被另一个账号信任的角色，用于验证"身份联邦 / 跨账号授权"相关的检测场景。实现原理可参考 [常规云服务业务侧攻防视角研究](https://mp.weixin.qq.com/s/2yaQ_W5K7BfmycMO2UcXJg)。

```
ctk > tencent > set metadata shadow ctk-validation-role 111111111111
metadata => shadow ctk-validation-role 111111111111
ctk > tencent > run
```

清理角色：

```
ctk > tencent > set metadata delrole ctk-validation-role
metadata => delrole ctk-validation-role
ctk > tencent > run
```

## 预期遥测（供防御方对照）

执行过程通常会在云审计日志中留下以下事件类别，各厂商字段名会有差异，可作为检测规则/调查查询的锚点：

- IAM 用户创建（`CreateUser`）
- 登录策略附加（`CreateLoginProfile`）
- 策略授权（`AttachUserPolicy` / `AttachPolicyToUser`）
- 角色创建与信任策略（`CreateRole`）
- 用户/角色删除（`DeleteUser` / `DeleteRole`）

如果这些事件在 CSPM/CNAPP 平台或 SIEM 中缺失、延迟或缺少关键字段（AccessKey、源 IP、UA 等），即说明存在覆盖或上下文完整性缺口。
