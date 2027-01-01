# 用 GitHub Actions 云端编译 APK（无需本地 Android 开发环境）

本项目已经包含 `.github/workflows/build.yml` 自动构建配置。上传到 GitHub 后，GitHub Actions 会在云端配置 JDK/Gradle、编译 APK，并把 APK 保存为可下载的 Artifact。

## 一、准备

1. 注册或登录 GitHub：https://github.com/
2. 在 Windows 电脑安装 GitHub Desktop：https://desktop.github.com/
   - 这只是用于上传源码的工具，不需要安装 Android Studio、JDK 或 Android SDK。
3. 解压整个源码 ZIP。请保留项目根目录中的隐藏文件夹 `.github`，不要只复制 `app` 文件夹。

## 二、创建并发布仓库

1. 打开 GitHub Desktop，登录 GitHub。
2. 选择 `File` → `Add local repository...`，选择解压后的项目根目录。
3. 如果提示该目录不是 Git 仓库，选择 `create a repository`，并将本目录设为本地仓库。
4. 在 GitHub Desktop 中填写提交说明，例如 `Add external video player option`，点击 `Commit to main`。
5. 点击 `Publish repository`，发布到自己的 GitHub 账号。
   - 可以选择 Private（私有仓库）；GitHub Actions 对私有仓库也可用，但受账号额度限制。

## 三、启动云端编译

1. 在浏览器打开刚发布的 GitHub 仓库。
2. 点击顶部 `Actions`。
3. 左侧选择 `build` 工作流。
4. 点击 `Run workflow` → 再点击绿色的 `Run workflow`。
5. 等待任务完成。首次编译可能需要较长时间，因为云端需要下载 Gradle 和 Android 依赖。

仓库有新提交时也会自动触发构建；手动点击 `Run workflow` 可随时重新编译。

## 四、下载 APK

1. 在 `Actions` 页面打开最新一次成功的 `build` 运行记录（绿色对勾）。
2. 页面下方找到 `Artifacts`。
3. 下载 `app-debug.apk`，解压后即可得到 APK。
4. 将 APK 传到手机安装测试。

## 重要说明

- 当前工作流执行 `./gradlew assembleDebug`，然后上传 `app/build/outputs/apk/debug/app-debug.apk`。
- Debug 构建的包名带有 `.dev` 后缀（`org.lineageos.glimpse.dev`），因此通常可以与系统版图库并存安装；它不是原版签名的升级包。
- 这是 Debug APK，适合测试。若要发布正式 Release APK 或覆盖已有同包名应用，需要另行配置签名密钥。
- 云端构建成功只代表编译通过，仍需在手机上测试外部播放器调用、视频权限及系统“仅一次/始终”选择行为。
- 不要把个人签名密钥或密码提交到公开仓库。
