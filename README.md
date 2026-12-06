# 小零助手定制版更新

这个仓库通过 GitHub Releases 分发小零助手定制版。已有定制版用户请先下载 1.0.5 覆盖安装，随后可在 App 内检查更新。

- [下载最新版本](https://github.com/nanamitk/leap-updates/releases/latest)
- [客户端更新清单](https://github.com/nanamitk/leap-updates/releases/latest/download/latest.json)

## 发布新版

1. 构建 APK，沿用定制版签名证书和包名 `top.dreamforge.leapmotor`，递增 Android `versionCode`。
2. 使用签名后 APK 的 SHA-256 和实际字节数生成清单。将 `downloadUrl` 指向对应标签下的 APK 附件。
3. 创建与版本对应的 Release 草稿，把 APK 和 `latest.json` 作为附件上传。
4. 将 Release 作为正式最新版发布，再检查更新清单、下载链接和文件哈希。

更新清单使用 UTF-8 JSON。字段为 `platform`、`versionName`、`versionCode`、`downloadUrl`、`releaseNote`、`forceUpdate`、`sha256` 和 `fileSize`。普通版本的 `forceUpdate` 为 `false`。

