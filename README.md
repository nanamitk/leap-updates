# 小零助手定制版更新

1.0.6 开始使用多个更新镜像。客户端会验证更新清单的签名，并继续校验 APK 的 SHA-256 和签名。

- [下载 1.0.7（镜像一）](https://gh-proxy.org/https://github.com/nanamitk/leap-updates/releases/download/v1.0.7/xiaoling-1.0.7.apk)
- [下载 1.0.7（镜像二）](https://ghproxy.net/https://github.com/nanamitk/leap-updates/releases/download/v1.0.7/xiaoling-1.0.7.apk)
- [GitHub 发行版](https://github.com/nanamitk/leap-updates/releases/latest)

## 发布新版

1. 构建 APK，沿用包名 `top.dreamforge.leapmotor` 和定制版签名证书，递增 Android `versionCode`。
2. 用 [清单生成脚本](tools/New-UpdateManifest.ps1) 在本机对签名后 APK 生成更新清单。密钥留在发布设备上。
3. 将 APK 上传到对应标签的 GitHub Release，然后把已签名的清单发布为 `main/latest.json`。1.0.5 使用 Release 中的普通 `latest.json`，可在过渡期间保留该附件。
4. 验证至少两个镜像能读取新版清单，并完整下载 APK 核对文件大小和 SHA-256。CDN 的分支缓存可能延迟反映更新。

新版的清单格式是 UTF-8 JSON，其中 `payload` 是以 Base64 编码的版本元数据，`signature` 是对该元数据字节计算的 `SHA256withRSA` 签名。

