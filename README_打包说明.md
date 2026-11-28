# 减脂训练助手（Android APK 打包工程）

本压缩包是一个完整的 Android Studio WebView 工程，已内置你最新的 6～7 小时档减脂训练与智能纠偏程序（`app/src/main/assets/www/index.html`），并已配置本地数据持久化（`localStorage`）与应用图标。

## 方式一：Android Studio 本地一键生成 APK（推荐）
1. 解压本压缩包。
2. 打开 **Android Studio**，选择 **Open**，选中解压后的 `fat_loss_coach_android` 文件夹。
3. 等待 Gradle 自动同步完成（首次可能需要 1～3 分钟）。
4. 点击顶部菜单：**Build → Build Bundle(s) / APK(s) → Build APK(s)**。
5. 编译完成后，点击右下角提示的 **locate**，将 `app/build/outputs/apk/debug/app-debug.apk` 发送到安卓手机直接安装即可。

## 方式二：不想装 Android Studio？用 GitHub 云端免费自动打包
1. 在 GitHub 新建一个仓库，把解压后的所有文件（包含 `.github/workflows/build-apk.yml`）上传进去。
2. 打开仓库顶部的 **Actions** 页面，等待 **Build Android APK** 自动运行完成（约 2 分钟）。
3. 点进该次运行记录，在底部的 **Artifacts** 区域直接下载 `fat-loss-coach-apk`，解压后把 `.apk` 发到手机安装。

## 方式三：使用 HBuilderX / Website 2 APK 等免代码工具
如果你习惯用国产 **HBuilderX**，直接新建 5+App 项目，把本工程里的 `app/src/main/assets/www/index.html` 复制替换进去，点「发行 → 原生 App-云打包」即可生成 APK。

## 后续修改网页内容
以后如果调整了食物或训练计划，只需替换 `app/src/main/assets/www/index.html` 后重新打包即可。
