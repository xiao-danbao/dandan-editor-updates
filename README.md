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

- Windows 版本：v1.9.3
- Android 版本：v1.9.11（versionCode 36）
- Web 版本：v1.8.10（https://xiao-danbao.github.io/）
- GitHub Release：https://github.com/xiao-danbao/dandan-editor-updates/releases/tag/v1.9.16
- Windows 自动更新包：`dandan-editor-windows-1.9.3.zip`（32411012 bytes，SHA-256 `345b867d9c168868482d6f62c39cc9ca5b2a1dff2e9088b3671e393f423415cc`）
- Windows 完整运行包：`dandan-editor-windows-full-1.9.3.zip`
- Android APK：`dandan-editor-android-1.9.11.apk`（34236241 bytes，SHA-256 `fc7c9b6f2b721ea9fba19c388d68ff200673de7598a29b321b4e3aabd9a58c4c`）

`latest.json` 同时保留在 main 分支与每个 Release 资产中。
