# 雷霆战机 Android APK

本分支把原微信小游戏包装为 Android WebView + HTML5 Canvas 应用，复用仓库根目录的 `js/`、`images/` 和 `audio/` 原始资源。

## 构建

1. 打开 GitHub 仓库的 Actions。
2. 选择 **Build 雷霆战机 APK**。
3. 点击 **Run workflow**，分支选择 `android-apk`。
4. 构建成功后，在运行记录底部的 Artifacts 下载 `ThunderFighter-debug-apk`。
5. 解压并安装 `app-debug.apk`。

首版为 debug 签名测试包。正式长期升级前需要固定 release keystore。首版还需要真机验证触控、音频和游戏逻辑。
