# 遗迹疾行 Android 打包工程（方案 A）

这是把现有 Three.js 浏览器原型封装为 Android APK 的 Capacitor 工程，不是 Unity 原生重制版。

## 用 GitHub 手机端云编译

1. 在 GitHub 创建一个 **Private** 或 Public 仓库，名称建议 `yiji-runner-android`。
2. 将本压缩包解压后，上传里面的所有文件和文件夹到仓库根目录。必须包含隐藏目录 `.github`。
3. 提交到 `main` 分支。
4. 打开仓库的 **Actions** 标签页，选择 **Build Android APK**。
5. 点击 **Run workflow**，分支选择 `main`，再点击绿色按钮确认。
6. 等待工作流变成绿色成功状态，打开该次运行记录。
7. 页面底部 **Artifacts** 中下载 `yiji-runner-debug-apk`，解压后得到 `app-debug.apk`。
8. 在安卓手机上打开 APK 安装。若系统提示，允许浏览器/文件管理器安装未知来源应用。

## 自动构建说明
GitHub Actions 使用 Node.js 20、Java 17、Capacitor 6 和 Gradle 生成 Debug APK。首次构建会下载依赖，可能需要几分钟。

## 当前原型的限制
- 这是现有 Three.js 原型的 APK 外壳，保留原有玩法，不代表商业级真实 3D 画面已经完成。
- 游戏仍使用原型里的几何体角色和场景；角色选择、性感女性角色、道具/任务/商店等尚未实现。
- 120 FPS 是目标，不是保证；需要在目标手机上实测。当前渲染器像素比上限为 2，实际帧率受设备和热管理影响。
- Three.js 已随工程本地打包，不依赖运行时 CDN，但构建时需要网络下载 npm 依赖。
- 此 APK 是 Debug 测试包；公开发布前还需要配置正式签名密钥并生成 Release APK/AAB。
