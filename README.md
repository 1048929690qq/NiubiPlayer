# 牛逼播放器 · 安卓更新库

这个仓库只做一件事：存放 **牛逼播放器安卓端安装包与版本信息**。不包含 App 源码。
安装过 App 的用户不用每次重新找安装包：打开 App →「设置」→「软件更新」→「检查更新」，即可下载并安装最新版。

> 说明：GitHub 的仓库地址和 Release 资产文件名只支持英文字母、数字和 `-`、`_`、`.`，不支持中文，所以仓库标识和安装包文件名用拼音 `NiubiPlayer`（即“牛逼播放器”），Release 标题、应用名、界面文字全部是“牛逼播放器”。

## 用户怎么更新

1. 打开「牛逼播放器」→ 底部「设置」→ 滑到最下方「软件更新」→ 点「检查更新」。
2. 发现新版本后点「下载更新」（可看到进度，可取消）。
3. 下载完成后点「安装更新」→ 系统弹出“是否更新此应用”→ 点「更新」。
4. 第一次更新时系统会要求“允许安装未知应用”，选「始终允许」后返回 App 再点一次「安装更新」即可。
5. 也可以直接到本仓库的 Releases 页面下载最新 `NiubiPlayer-Android-<版本号>.apk` 手动覆盖安装（数据保留）。

App 启动时也会静默检查一次（每 12 小时最多一次），有新版本会在「设置」上显示红点提示。

## 更新是怎么工作的

App 默认的更新源就是本仓库，检查新版本的顺序：

| 顺序 | 来源 | 说明 |
| --- | --- | --- |
| 1 | GitHub Releases API | 取最新 Release 的安装包地址、大小、GitHub 计算的 SHA-256 与更新说明 |
| 2 | 版本清单 `update.json` | 当 API 被限流（HTTP 403，匿名每 IP 每小时 60 次）或不可用时自动回退；同时读取 jsDelivr 与 raw.githubusercontent 两份镜像，取发布时间较新的一份 |
| 3 | 自定义更新源 | 在「设置 → 软件更新 → 更新源 → 修改」里可填写自己的清单地址或 Releases API 地址，留空保存即恢复默认 |

下载完成后 App 会校验安装包的 SHA-256，校验通过才交给系统安装器；系统还会校验签名，只有同一签名的安装包才能覆盖安装。

## 仓库里有什么

- **Releases**：每个版本一个 Release（标签形如 `v1.2.22`，标题“牛逼播放器 v1.2.22”），资产固定命名为 `NiubiPlayer-Android-<版本号>.apk`，并附带更新说明。
- **update.json**：最新版本的清单文件（版本号 `version` / `versionCode`、下载地址 `url`、大小 `size`、`sha256`、更新说明 `notes`、`publishedAt`、`releaseUrl`）。

## 发布新版本（维护者）

在源码项目根目录：

1. 改完代码后修改 `versions.json`，把 `android.version` 和 `android.versionCode` 调大（例如 `1.2.23` / `23`）。
2. （可选）在 `release-notes/android-<版本号>.md` 写好本次更新说明。
3. 运行：

   ```bash
   npm run release:android -- --build --notes-file release-notes/android-1.2.23.md
   ```

   脚本会自动：构建前端与 Release APK → 创建（或更新）GitHub Release `v<版本号>` → 上传 `NiubiPlayer-Android-<版本号>.apk` 并核对远端 SHA-256 → 写入 `update.json` → 请求刷新 jsDelivr 缓存并等待生效。

   常用参数：`--build` 先构建再发布；`--notes "说明"` 或 `--notes-file 文件` 指定更新说明；`--apk 路径` 指定已构建好的安装包；`--force` 允许覆盖同一版本已发布的安装包（不推荐）。
4. 发布完成后打开旧版 App 点「检查更新」，就能看到新版本并升级。

注意事项：

- **不要用同一个版本号覆盖安装包**：已经缓存了旧清单（旧 SHA-256）的客户端会校验失败。脚本默认会拒绝，确实要覆盖时才加 `--force`，并先刷新 jsDelivr 与 raw 清单。
- jsDelivr 的仓库镜像同步新提交可能有延迟（几分钟到数小时），`raw.githubusercontent.com` 是实时的；App 会同时读两份清单并取较新的一份，一般不受影响。
- 发布脚本的 GitHub 凭据：优先读环境变量 `GH_TOKEN` / `GITHUB_TOKEN`，否则使用本机「Git 凭据管理器」里保存的 GitHub 登录（git credential fill）。

## 常见问题

- **提示“更新源返回 HTTP 403”**：GitHub API 匿名限流，App 会自动改用 update.json 镜像，通常仍能查到新版本；若镜像也不可用，稍后再试，或在更新源里改成 `https://raw.githubusercontent.com/1048929690qq/NiubiPlayer/main/update.json`。
- **提示“安装包下载或校验失败”**：多半是 CDN 清单还没同步完（同一版本被覆盖发布时会出现），重新点「检查更新」再下载，或改用 raw 清单地址。
- **系统安装器报签名不一致**：安装包与此前安装的版本不是同一签名，无法覆盖，只能卸载重装。
- **旧版 App 还能更新吗**：可以。更新库改名后旧地址会由 GitHub 自动跳转到本仓库，v1.2.21 及之前的版本点「检查更新」会直接收到 v1.2.22 并升级。