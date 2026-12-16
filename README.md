# 映界 应用内更新配置仓库

本仓库只存放应用内检查更新所需的在线配置，**不放源码**。

- `updates/latest.json` —— 各平台最新版本清单（版本号、SHA-256、更新说明）
- `updates/mirrors.json` —— 国内加速节点配置（改这个文件即可换节点，客户端无需发新版）

安装包放在 GitHub Release 里，下载地址由 `latest.json` 的 `tag` 与 `assetName` 拼出。
