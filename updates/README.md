# 应用内更新配置目录

仓库里这个目录放两份**在线配置**，客户端每次「检查更新」都会重新拉取（并缓存上一份可用配置）。
改完直接提交到默认分支即可生效，**不需要重新打包客户端**。

## 1. `mirrors.json` — 下载加速节点（可随时在线增删 / 停用 / 调整）

```json
{
  "version": 1,
  "mirrors": [
    {
      "id": "gh_proxy",
      "name": "加速节点 1",
      "prefix": "https://gh-proxy.org/",
      "enabled": true
    },
    {
      "id": "gh_proxy_cdn",
      "name": "加速节点 2",
      "prefix": "https://cdn.gh-proxy.org/",
      "enabled": true
    }
  ]
}
```

- `prefix`：镜像前缀，最终地址 = `prefix` + 原始 GitHub 地址
  （例：`https://gh-proxy.org/https://github.com/<owner>/<repo>/releases/download/android-v0.21.16/yingjie-android-v0.21.16.apk`）。
  **必须以 `/` 结尾**，且一般是 `https://` 或 `http://` 开头。
- `enabled`：`false` 暂时停用该节点（保留配置，客户端不再展示与尝试）。
- `id`：客户端用来记住用户选择的节点（`[A-Za-z0-9._-]`），改显示名不用改 id。
- `name`：客户端弹窗里展示的名字，可随时改。
- 至少需要一条有效节点；全部失效时客户端会退回内置默认节点（同一份 `mirrors.json` 的初始内容）。

客户端拉 `mirrors.json` 时会同时尝试 raw.githubusercontent.com、jsDelivr 与各加速节点，谁先返回合法配置就用谁；
都失败才使用本地缓存 / 内置节点。

## 2. `latest.json` — 各平台最新版本清单

由脚本 `npm run release:update` 自动生成，**不要手写**：

```json
{
  "schema": 1,
  "platforms": {
    "android": {
      "versionName": "0.21.16",
      "versionCode": 117,
      "packageName": "com.yingjie.android",
      "tag": "android-v0.21.16",
      "assetName": "yingjie-android-v0.21.16.apk",
      "size": 28685883,
      "sha256": "…64 位十六进制…",
      "publishedAt": "2026-12-15T13:40:00Z",
      "notes": "本次更新说明（来自 CHANGELOG 顶部一节）"
    },
    "android-tv": { "…字段同上…" },
    "windows": { "…字段同上…" }
  }
}
```

- 平台键固定：`android`（手机）、`android-tv`（电视）、`windows`（桌面）。
- 安装包本体放 GitHub Release，tag 约定：`android-v<versionName>` / `tv-v<versionName>` / `windows-v<portable>`；
  `assetName` 必须与 Release 里的资产文件名**完全一致**（下载地址由 `tag` + `assetName` 拼出）。
- 客户端下载完会用 `size` 与 `sha256` 校验安装包，不符自动换下一路，所以清单里的这两个值必须对应真实文件。
- `notes` 为空时客户端只显示版本号与大小。

## 发新版步骤

1. 改三端版本号（移动 / 电视改 `app/build.gradle.kts` 的 `versionCode` + `versionName`，桌面改 `package.json` 的 `version`），`versionCode` 必须递增。
2. 打包：
   - 移动端 `clients/android-public` → `assembleRelease`，归档 `dist/yingjie-android-v<ver>.apk`
   - 电视端 `clients/android-tv` → `assembleRelease`，归档 `dist/yingjie-tv-v<ver>.apk`
   - 桌面端 `npm run build:win`，产物在 `release/yingjie-<ver>-x64.exe`
3. 在 `CHANGELOG.md` 顶部写本次说明。
4. 运行 `npm run release:update`（先 `--dry-run` 预览）：生成 `updates/latest.json` 并打印要执行的命令。
5. 按脚本打印的 `gh release create …` 上传安装包，再 `git add updates/latest.json && git commit && git push`。

> 只换了加速节点？只改 `updates/mirrors.json` 并提交推送即可，已完成发版的 `latest.json` 不用动。
