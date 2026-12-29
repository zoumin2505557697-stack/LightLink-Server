# 备份、升级与恢复 · Operations

1. **盘点**　记录当前版本、镜像 ID、架构、迁移版本与启用的可选组件。核对目标版本支持的升级路径，保留旧安装包及配置。
2. **备份**　使用当前版本随附的备份工具生成加密归档。逐项核对业务库、聊天库、媒体、附件及外部存储的覆盖情况。独立保存配置、日历密钥、备份解密密钥及聊天签名密钥。不要把密钥放进归档所在的公开目录。
3. **演练**　在无外部推送和真实用户流量的隔离环境中验证备份可读性与恢复流程。核对记录数和文件可读性。不能恢复时停止升级。
4. **更新**　确认维护时间和回退负责人。校验新版本，按发行说明暂停写入、制作最终一致备份并执行迁移。验证健康、登录、消息、附件及权限后再开放。
5. **回退**　失败时停止写入并保留故障现场。按原版本恢复匹配的数据库、媒体、密钥与镜像到独立卷，验收后再切回。不能假设旧镜像兼容已迁移的数据库。不要删除原卷。

## English

Record current image IDs, migration levels and dependencies. Check the supported upgrade path. Keep the previous installer. Verify encrypted backup coverage for application and chat databases, attachments, media and external storage. Store configuration, calendar, decryption and chat signing keys separately.

Rehearse restoration in isolation with outbound notifications disabled. Stop if recovery fails. Schedule maintenance, pause writes, take a final consistent backup and apply only the verified release procedure. Test readiness, login, messages and permissions before reopening. To roll back, restore matching data, keys and images to separate volumes. Never assume an older image can read a migrated database.
