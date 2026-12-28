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

- 版本：v1.8.0
- GitHub Release：https://github.com/xiao-danbao/dandan-editor-updates/releases/tag/v1.8.0
- Windows 自动更新包：`dandan-editor-windows-1.8.0.zip`（31836139 bytes，SHA-256 `007d6c1127c507f61e082c27b2b6404dc5facef24a3dd11b7815e43c3edaf252`）
- Windows 完整运行包：`dandan-editor-windows-full-1.8.0.zip`
- Android APK：`dandan-editor-android-1.8.0.apk`（34039637 bytes，SHA-256 `5bdfac9e1e39063c4fe256423fbd3f9c6b74135c8fd040d2192d3574dc618ac8`）

`latest.json` 同时保留在 main 分支与每个 Release 资产中。旧版客户端（v1.6.4 及之前）仍从 Supabase Storage 的过渡清单引导升级到 v1.7.1，之后完全走本仓库升级到最新版本。
