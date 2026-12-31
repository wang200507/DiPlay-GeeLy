# GeeLy Play — 吉利远景X6 适配说明

本仓库基于 [DiPlay](https://github.com/shihabal3amri/DiPlay)（GPL-3.0 / AGPL-3.0 组件，
见 `LICENSE` 与 `docs/THIRD_PARTY_NOTICES.md`）改造，面向吉利远景X6 2016款车主的
个人使用场景。保留原项目的版权与许可声明。

## 改动内容（相对上游）

| 改动 | 文件 | 说明 |
| --- | --- | --- |
| 应用名改为「GeeLy Play」 | `mobile/src/main/res/values*/strings.xml` | 启动器显示名，中英文环境一致 |
| 移除 BYD 分屏元数据 | `mobile/src/main/AndroidManifest.xml` | `BYD_SUPPORT_SPLIT_ACTIVITY` 仅对比亚迪 DiLink 固件有意义 |
| CI 上传调试 APK 产物 | `.github/workflows/android.yml` | 推送后 Actions 自动构建并产出 `mobile-debug.apk` |
| 本说明 | `docs/GEELY-ADAPTATION.md` | 适配范围与安装前提 |

未改动的部分：BYD 专属功能（仪表盘 HUD 导航、方向盘轮速等）保留在代码中，但在非
BYD 车机上处于休眠状态，不影响使用；核心 CarPlay 接收器本身不区分车型。

## 重要：原厂屏（Android 4.4）无法安装

远景X6 2016款原厂车机为 Android 4.4（API 19）。本应用：

- UI 层基于 Jetpack Compose，**最低要求 Android 5.0（API 21）**；
- 整包 `minSdk = 24`，即 **最低要求 Android 7.0**；
- 无线/有线 CarPlay 的网络与 USB 能力按 Android 7+ 车机设计与验证。

Android 4.4 低于所有相关框架的最低版本，无法通过降低 `minSdk` 解决，需要整体重写
界面层，本仓库不做此改造。

**可行路径：** 更换后装安卓大屏（建议 Android 9 及以上、带 Wi-Fi 的专车专用机型，
远景X6 有对应面板与线束），即可直接安装本 APK 使用有线 CarPlay；无线 CarPlay 需要
车机 Wi-Fi 支持（Wi-Fi Direct / 车机热点 / 同一路由器三种方式均可在应用内选择）。

## 构建

与上游一致，见 `docs/BUILD.md`。推送代码到 `main` 分支后，GitHub Actions 会自动
构建并在 Artifacts 中提供 `debug-apks`（含 `mobile-debug.apk`）。

注意：源码构建不含 CarPlay 认证身份文件。安装后连接 iPhone 需要：

1. 使用 USB/CH341 认证适配器（应用内：设置 → 连接 → 连接设置 → MFI 证书与签名目标
   选 USB/CH341）；或
2. 参照 `docs/BUILD.md` 的「Build a standalone car-test APK」章节，在本地构建时提供
   运行时身份文件（不入库）。
