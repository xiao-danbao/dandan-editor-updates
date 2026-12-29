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

- Windows 版本：v1.8.7
- Android 版本：v1.8.2（versionCode 17）
- Web 版本：v1.8.5（https://xiao-danbao.github.io/）
- GitHub Release：https://github.com/xiao-danbao/dandan-editor-updates/releases/tag/v1.8.7
- Windows 自动更新包：`dandan-editor-windows-1.8.7.zip`（32304091 bytes，SHA-256 `e2e79fa379472eaa249683613f7cbc96659485ed27cd23d51ced5def4959a503`）
- Windows 完整运行包：`dandan-editor-windows-full-1.8.7.zip`
- Android APK：`dandan-editor-android-1.8.2.apk`（34072405 bytes，SHA-256 `0aed57df1230dd0d86745d2d43bfd35426e604f5770c0f656e83badc5242b8fe`）

`latest.json` 同时保留在 main 分支与每个 Release 资产中。
