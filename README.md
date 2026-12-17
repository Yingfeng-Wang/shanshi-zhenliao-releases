# 善识营养诊疗 · 更新发布仓库

本仓库**仅**存放 Release 产物（安装包、更新清单）

| 资产 | 用途 |
| --- | --- |
| `latest.json` | Windows 更新清单：版本号、更新说明、安装包地址、minisign 签名。客户端匿名拉取 `releases/latest/download/latest.json` |
| `ShanshiNutritionZhenliao_1.3.0_x64_zh-CN.msi` | Windows 安装包（资产名须为纯 ASCII —— GitHub 会整段剔除中文等非 ASCII 字符） |
| `ShanshiNutritionZhenliao_1.3.0_x64_zh-CN.msi.sig` | Windows 安装包的 minisign 签名。客户端下载后在本地验签，**验签不过即拒绝安装** |
| `latest-android.json` | Android 更新清单：版本号、`versionCode`、APK 地址、SHA256。运维/MDM 匿名拉取 `releases/latest/download/latest-android.json` |
| `ShanshiNutritionZhenliao_<版本>_android_arm64.apk` | Android 平板安装包（arm64-v8a，侧载/MDM 分发，不上应用商店） |
| `*.apk.sha256` | APK 的 SHA256（下载后先校验再安装） |

> Android **没有**应用内自动更新。
