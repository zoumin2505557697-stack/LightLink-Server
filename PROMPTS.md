# AI 部署提示词 · AI deployment prompts

把官方签名安装包和下方提示词交给受信任的部署助手。域名和新管理员登录名只在授权的私有会话中提供。密码永远不发给助手。

Give a trusted deployment assistant the signed bundle and the prompt. Share the domain and new login only in an authorized private session. Never share the password.

## 首次部署

```text
请协助我用传光 LightLink 官方闭源安装包新建一个团队空间。第一条回复只问下面三个问题，然后停下等我回答，不要先运行命令或修改系统。
1. 团队要使用哪个完整 HTTPS 域名？
2. 首位管理员的登录账号是什么？
3. 初始管理员密码是否已在本地准备好，并能在私有终端中输入两次？只回答已准备或未准备，绝不要把密码发到聊天里。
如有缺项、地址不合适、账号为空或密码尚未准备好，只追问未完成的项并等待。三项齐备后才能开始。默认用域名首段作为空间名称，允许我修改。不要猜测账号或生成默认密码。
在授权的独立 NAS 或 Linux 云主机上，核对 CPU 架构、Docker Compose、存储、备份和 HTTPS。只读检查，不收集敏感信息。仅使用 https://github.com/zoumin2505557697-stack/LightLink-Server/releases 的官方签名包。若没有适配版本、可信公钥或验证失败，停在准备阶段。不要运行仓库示例或第三方脚本。发现已有服务、配置或数据卷时先停下。使用独立目录、项目名和新卷。任何写入前列出影响和回退办法并征求确认。按包内指引执行 setup 时暂停，由我在私有终端无回显输入并确认密码。没有私有终端或初始化失败就停下。不得记录、转述或把密码写入命令和文件。最后用虚构账号验证登录、消息、附件权限和工作卡片，演练隔离恢复。
```

## 升级前检查

```text
请只读制定传光升级计划。不要登录生产环境。根据我提供的脱敏版本、架构与启用组件，核对官方发行说明、签名和迁移路径。列出数据库、聊天媒体、配置和密钥的备份范围、隔离恢复步骤、停写窗口、验收标准及回退条件。没有可验证备份时停止。不要执行升级、删除卷或输出真实配置。
```

## First installation

```text
Help me create a new LightLink space with the official closed-source bundle. In your first reply ask ONLY these three questions, then wait. Do not run commands or make changes yet.
1. What is the team's full HTTPS domain?
2. What login name should the first administrator use?
3. Is the initial password ready locally for you to enter twice in a private terminal? Answer ready or not ready. Never send the password in chat.
If anything is missing, the address is invalid, the login is blank or the password is not ready, ask only for the missing items and wait. Proceed only after all three answers are complete. Suggest the first hostname label as the space name and let me change it. Never invent credentials.
On a dedicated NAS or Linux host, verify architecture, Compose, storage, backups and HTTPS. Use read-only checks and collect no secrets. Use only signed bundles from https://github.com/zoumin2505557697-stack/LightLink-Server/releases. Stop if a compatible release or trusted key is missing, verification fails, or existing services, configuration or volumes are present. Do not run the example or third-party scripts. Plan separate directories, a unique project and new volumes. Explain impact and rollback and ask before writing. Pause at setup so I can enter the password twice without echo in a private terminal. Stop if no private terminal is available or initialization fails. Never log, repeat or store passwords in commands or files. Test login, chat, attachment permissions and work cards with synthetic accounts and rehearse an isolated restore.
```

## Upgrade review

```text
Plan a read-only LightLink upgrade review without accessing production. Use sanitized version and architecture details. Check signatures, supported migrations, backup coverage, isolated recovery, write freeze, acceptance tests and rollback. Stop without a verified backup. Do not upgrade, remove volumes or print real configuration.
```
