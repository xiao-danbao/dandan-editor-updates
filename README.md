# 蛋蛋剪辑站更新仓库

本仓库仅用于发布蛋蛋剪辑站 Windows / Android 版本与自动更新清单，不包含客户端源码。

## 自动更新

客户端 v1.7.0 起不再使用 Supabase Storage 检查更新，更新清单与安装包全部来自本仓库的 GitHub Releases：

- 更新清单：`https://github.com/xiao-danbao/dandan-editor-updates/releases/latest/download/latest.json`（备用：`https://raw.githubusercontent.com/xiao-danbao/dandan-editor-updates/main/latest.json`）
- 更新清单按顺序尝试 GitHub Release、raw 与镜像站；下载优先 GitHub 官方，失败、长时间无数据或速度低于约 80 KB/s 时自动切换国内镜像：
  - https://gh-proxy.com/
  - https://gh-proxy.org/
  - https://ghproxy.io/
  - https://ghfast.top/
- 下载完成后校验文件大小与 SHA-256；全部候选失败才提示失败。

## 当前版本

- 版本：v1.7.0
- GitHub Release：https://github.com/xiao-danbao/dandan-editor-updates/releases/tag/v1.7.0
- Windows 自动更新包：`dandan-editor-windows-1.7.0.zip`（31783215 bytes，SHA-256 `e0390c9c6cfee97c430fc8068bd9356c3cff023df4d804ad867e92ebe0625931`）
- Windows 完整运行包：`dandan-editor-windows-full-1.7.0.zip`
- Android APK：`dandan-editor-android-1.7.0.apk`（34023217 bytes，SHA-256 `f958920d7f5e6cb8b2f4652e064a3ec75313422cf4308d264e849c64bd48d96a`）

`latest.json` 同时保留在 main 分支与每个 Release 资产中。旧版客户端（v1.6.4 及之前）仍从 Supabase Storage 的过渡清单引导升级到 v1.7.0，之后完全走本仓库更新。
