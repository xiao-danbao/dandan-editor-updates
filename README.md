# 蛋蛋剪辑站更新仓库

本仓库仅用于发布蛋蛋剪辑站 Windows / Android 版本与自动更新清单，不包含客户端源码。

## 自动更新

客户端 v1.7.0 起不再使用 Supabase Storage 检查更新，更新清单与安装包全部来自本仓库的 GitHub Releases：

- 更新清单：`https://github.com/xiao-danbao/dandan-editor-updates/releases/latest/download/latest.json`（备用：`https://raw.githubusercontent.com/xiao-danbao/dandan-editor-updates/main/latest.json`）
- 更新清单按顺序尝试 GitHub Release、raw 与镜像站；下载优先 GitHub 官方，失败、长时间无数据或速度低于约 80 KB/s 时自动切换国内镜像：
  - https://ghproxy.io/
  - https://gh-proxy.org/
  - https://ghfast.top/
  - https://gh-proxy.com/
- 下载完成后校验文件大小与 SHA-256；全部候选失败才提示失败。

## 当前版本

- 版本：v1.7.1
- GitHub Release：https://github.com/xiao-danbao/dandan-editor-updates/releases/tag/v1.7.1
- Windows 自动更新包：`dandan-editor-windows-1.7.1.zip`（31793152 bytes，SHA-256 `12fd5a6d791b2485b6ee9be0ecb768100d83ae1cfaa6152307beb2d5345ffe76`）
- Windows 完整运行包：`dandan-editor-windows-full-1.7.1.zip`
- Android APK：`dandan-editor-android-1.7.1.apk`（34023217 bytes，SHA-256 `5015f6392d555be0f673cc082e4d96c2b0c98d7850fc25ff2ede8571597e951f`）

`latest.json` 同时保留在 main 分支与每个 Release 资产中。旧版客户端（v1.6.4 及之前）仍从 Supabase Storage 的过渡清单引导升级到 v1.7.1，之后完全走本仓库更新。
