# 牛逼播放器 · 安卓更新库

这个仓库只做一件事：存放 **牛逼播放器（PandaTv）安卓端安装包与版本信息**。
安装过 App 的用户不需要重新下载安装包：打开 App →「设置」→「软件更新」→「检查更新」，即可下载并安装最新版（启动时也会静默自动检查，每 12 小时最多一次）。

## 目录说明

- **Releases**：每个版本一个 Release（标签形如 `v1.2.21`），资产文件固定命名为 `Panda-Android-<版本号>.apk`。
- **update.json**：最新版本的清单文件（版本号、下载地址、大小、SHA-256、更新说明），可用于「自定义更新源」或镜像加速。

## 发布新版本（维护者）

在源码项目中：

1. 修改 `versions.json`，把 `android.version` 和 `android.versionCode` 调大（例如 1.2.21 / 21）。
2. 运行 `npm run release:android -- --build --notes "本次更新说明"`，脚本会自动构建并上传到本仓库的 Releases，同时刷新 `update.json`。

完成后再打开 App 检查更新，就能收到新版本。
