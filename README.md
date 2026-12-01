# 西综离线版更新源

这个仓库只存放西综离线复习系统的公开更新清单和加密更新包。

它不包含：

- 内容解密密钥
- 更新签名私钥
- 用户密码或账户数据库
- 可编辑源文件

更新清单：

https://raw.githubusercontent.com/Anderex21/xizong-offline-feed/main/feed/manifest.json

## 说明

- `feed/manifest.json`：带 Ed25519 签名的更新公告与版本信息。
- `feed/packs/`：AES-256-GCM 加密更新包。
- 买家应用只有在同时通过 SHA-256 和签名验证后才会缓存更新。
