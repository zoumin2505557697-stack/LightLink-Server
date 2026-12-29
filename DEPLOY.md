# 部署与验收 · Installation

> 当前可完成第 1 步。后续步骤须等待与主机架构匹配的签名发行包。以包内 SELF_HOST_INSTALL.md 为准。

使用 [AI 提示词](PROMPTS.md) 时，先确认 HTTPS 域名、首位管理员登录名和密码已在本地准备好。三项确认前不运行命令。创建管理员时，部署者在私有终端无回显输入两次密码，AI 不接触密码。

### 1　准备独立环境

在 Linux 云主机或支持 Docker Compose v2 的 NAS 上准备空目录和独立持久卷。确认 CPU 架构、可用磁盘、备份位置和团队可访问的 HTTPS 域名。安装工具需要 Bash、GNU coreutils、OpenSSL 3 和 Docker Engine。以下命令仅查询本机，请勿公开输出。

```bash
uname -m
docker --version
docker compose version
openssl version
df -h .
```

NAS 上检查目录权限、容器卷和反向代理的网络位置。云主机上只向成员开放所需的 HTTPS 入口。保留数据库在容器内部网络。示例假设反向代理运行在宿主机。若代理也在容器中，先核实隔离网络，避免将数据库或内部 API 直接暴露到公网。

### 2　取得可信版本

从 [Releases](https://github.com/zoumin2505557697-stack/LightLink-Server/releases) 选择标明支持本机架构的附件。核实独立渠道提供的公钥指纹和发行签名，确认清单覆盖全部文件，再按包内说明核对镜像 ID 和架构。缺少可信公钥或校验失败时停止。不要直接执行未验证的脚本。

### 3　首次配置

- 使用发行包附带的 Compose 和脚本。[示例](compose.example.yaml) 只展示业务 API 与数据库，不包含完整聊天、代理和维护组件。
- 将 space.env.example 复制到安装目录外的私有路径，权限设为 600。每个空间使用唯一项目名、全新卷和独立强密码。
- LL_ORIGIN 使用团队的完整 HTTPS 地址。LL_SPACE_API_IMAGE 使用已核验的版本。LL_PERSONAL_KEY_PATH 指向该空间独立的日历密钥。仅在新建时生成一次，另行保管。
- 依照发行包说明在私有终端执行 setup 并交互输入管理员密码，再启动服务。按需完成 Matrix 聊天组件配置。不要把真实凭据发给 AI。

### 4　邀请成员前

检查 HTTPS 和 /readyz，确认管理员初始化完成。用两个虚构账号验证登录、双向消息、附件权限和工作卡片。完成一次隔离恢复演练后再邀请团队。另见[运维指南](OPERATIONS.md)。

## English

Before running commands, the assistant must ask for the HTTPS domain, first admin login and local password readiness. Wait for all three answers. Enter the password twice privately at setup. Only step 1 is available until a signed release ships.

1. Use the read-only checks above on a clean Linux host or Docker-capable NAS. Plan dedicated volumes, an HTTPS hostname and separate backups. Keep PostgreSQL internal. The example assumes a host reverse proxy.
2. Choose an official release for your architecture. Authenticate the signing key independently, verify the signed manifest and all files before executing scripts, then check image IDs. Stop on any mismatch.
3. Follow SELF_HOST_INSTALL.md in that release. Use its full Compose stack. Keep space.env outside the bundle with mode 600. Set a unique project name, HTTPS origin, verified image, database password and a separately backed-up calendar key. Create that key once only. Initialize the administrator interactively in a private terminal. Configure Matrix if using chat.
4. Test HTTPS, /readyz, administrator access, messaging, file permissions and work cards with synthetic accounts. Rehearse a restore in isolation before inviting anyone.
