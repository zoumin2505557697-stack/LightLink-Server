# 更新记录 · Changelog

## [0.1.0-r183](https://github.com/zoumin2505557697-stack/LightLink-Server/releases/tag/v0.1.0-r183) · 2026-12-29

- Linux ARM64 新建空间安装包。已在独立环境验证建站、管理员登录、备份与恢复。请勿覆盖现有部署。
- For fresh Linux ARM64 installations only. Setup, administrator login, backup and restore were tested in isolation. Do not overwrite an existing deployment.

## [0.1.0-r169](https://github.com/zoumin2505557697-stack/LightLink-Server/releases/tag/v0.1.0-r169) · 2026-12-29

- Linux ARM64 首次安装。包含编译后的团队空间服务、数据库迁移和备份恢复工具。首次构建从上游获取依赖，不含官方后台或可选 Matrix 服务。
- 仅限新建空间。已有部署请勿覆盖。试装回退时停止专属项目并保留数据卷，勿删除或重用原有数据。
- Fresh Linux ARM64 installs only. Includes the native space service, migrations and backup tools. Dependencies are downloaded during installation. Hosted services and Matrix are separate. Do not upgrade an existing space with this bundle. To roll back a trial, stop its dedicated project and retain its volumes.

## 部署资料首版 · Documentation preview

- AI 首先确认域名、管理员账号和本地密码准备状态。AI waits for the domain, admin login and local password readiness.
- 发布中英文部署、备份与升级指引、AI 提示词及 Compose 配置示例。
- Published bilingual setup and recovery guides, AI prompts and an illustrative Compose configuration.

[服务端发行记录 / Server releases](https://github.com/zoumin2505557697-stack/LightLink-Server/releases)

