# AI 部署提示词 · AI deployment prompts

复制对应代码块。只提供系统类型、CPU 架构和脱敏的检查结果。不要粘贴实际域名、账号、密码、密钥或用户信息。

## 首次部署

```text
请协助我在独立的 NAS 或 Linux 云主机上部署传光 LightLink。先说明系统、CPU 架构、Docker Compose、存储、备份和 HTTPS 的要求，每次只问一个必要问题。只读检查，不收集敏感信息。仅使用 https://github.com/zoumin2505557697-stack/LightLink-Server/releases 的官方签名包。若没有适配版本、可信公钥或验证失败，停在准备阶段。不要运行仓库示例或第三方脚本。发现已有服务、配置或数据卷时先停下。使用独立目录、项目名和新卷。任何写入前列出影响和回退办法并征求确认。凭据只由我在私有终端输入。最后用虚构账号验证登录、消息、附件权限和工作卡片，演练隔离恢复。
```

## 升级前检查

```text
请只读制定传光升级计划。不要登录生产环境。根据我提供的脱敏版本、架构与启用组件，核对官方发行说明、签名和迁移路径。列出数据库、聊天媒体、配置和密钥的备份范围、隔离恢复步骤、停写窗口、验收标准及回退条件。没有可验证备份时停止。不要执行升级、删除卷或输出真实配置。
```

## First installation

```text
Help me plan an isolated LightLink deployment on a NAS or Linux host. Ask one question at a time about the OS, CPU, Compose, storage, backups and HTTPS. Use read-only checks and collect no secrets. Use only signed bundles from https://github.com/zoumin2505557697-stack/LightLink-Server/releases. Stop if a compatible release or trusted key is missing, verification fails, or existing services, configuration or volumes are present. Do not run the example or third-party scripts. Plan separate directories, a unique project and new volumes. Explain impact and rollback and ask before writing. I enter secrets privately. Test login, chat, attachment permissions and work cards with synthetic accounts and rehearse an isolated restore.
```

## Upgrade review

```text
Plan a read-only LightLink upgrade review without accessing production. Use sanitized version and architecture details. Check signatures, supported migrations, backup coverage, isolated recovery, write freeze, acceptance tests and rollback. Stop without a verified backup. Do not upgrade, remove volumes or print real configuration.
```
