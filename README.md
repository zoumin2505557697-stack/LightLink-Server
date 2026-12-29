# LightLink 传光 · Self-hosted server

**让团队掌握自己的协作空间。** 在自己的服务器上管理成员、消息、文件、工作卡片和排班。管理员负责部署和备份，成员只需安装客户端并加入团队。

[官网](https://www.conveylight.top/) · [客户端下载](https://www.conveylight.top/download/) · [版本发布 / Releases](https://github.com/zoumin2505557697-stack/LightLink-Server/releases)

> **0.1.0-r183 · Linux ARM64**　[下载签名安装包](https://github.com/zoumin2505557697-stack/LightLink-Server/releases/download/v0.1.0-r183/LightLink-Server-0.1.0-r183-linux-arm64.tar.gz) · [验签与安装](DEPLOY.md) · [AI 提示词](PROMPTS.md)
>
> 仅适用于新空间，首次安装需要联网。x86 主机暂不支持。Matrix 聊天组件需单独部署。请勿将 GitHub 自动生成的 Source code 压缩包当作安装包。

### 用 AI 部署

准备好官方签名安装包，复制[首次部署提示词](PROMPTS.md)。AI 会先问 **空间域名、初始管理员账号、密码是否已准备好**。三项缺一就等待。密码只在部署主机的私有终端输入。

| 你的任务 | 从这里开始 |
| --- | --- |
| 首次在 NAS 或 Linux 云主机部署 | [部署与验收](DEPLOY.md) |
| 请 AI 帮忙检查环境、制定计划 | [复制部署提示词](PROMPTS.md) |
| 了解容器与配置 | [Compose 示例](compose.example.yaml) |
| 更新、备份或恢复 | [运维指南](OPERATIONS.md) |
| 查看版本与变更 | [更新记录](CHANGELOG.md) |

传光服务端免费自托管、闭源分发。团队自行承担设备、网络、域名及托管费用。仓库公开部署资料，不包含服务端源码，不授予软件开源许可。软件使用条件以对应发行包为准。

**请保护团队资料。** 公开讨论区不要粘贴日志原文、配置、密钥、邀请链接、成员信息或数据库。只提供脱敏后的复现步骤。需要私下联系时请前往[官方支持](https://www.conveylight.top/support/)。

---

## English

Host your team's messages, files, work cards and schedules on infrastructure you control. One administrator runs the space and maintains backups. Members install the [client](https://www.conveylight.top/en/download/) and join by invitation.

**Linux ARM64 · 0.1.0-r183** · [Download](https://github.com/zoumin2505557697-stack/LightLink-Server/releases/download/v0.1.0-r183/LightLink-Server-0.1.0-r183-linux-arm64.tar.gz) · [Verify and install](DEPLOY.md). For new spaces only. Initial setup requires internet access. Matrix is separate. No x86 build in this release.

Give the signed bundle and [first installation prompt](PROMPTS.md) to a trusted assistant. It must ask for the HTTPS domain, first admin login and password readiness before starting. Enter the password only in a private terminal.

[Installation](DEPLOY.md) · [AI prompts](PROMPTS.md) · [Compose example](compose.example.yaml) · [Backup and upgrades](OPERATIONS.md) · [Changes](CHANGELOG.md)

LightLink is free to self-host and distributed as closed-source software. Infrastructure costs are yours. See each release for its terms. Never post private configuration, logs, credentials or user data. Contact [support](https://www.conveylight.top/en/support/) privately.
