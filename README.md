# 心血管健康管理

这是一个可以部署到 GitHub Pages 的个人健康追踪 PWA。

## 发布到 GitHub Pages

1. 新建一个 GitHub 仓库。
2. 上传本目录里的所有文件和文件夹，尤其是：
   - `index.html`
   - `manifest.webmanifest`
   - `sw.js`
   - `icons/`
3. 在 GitHub 仓库页面进入 `Settings` -> `Pages`。
4. `Build and deployment` 选择：
   - Source: `Deploy from a branch`
   - Branch: `main`
   - Folder: `/root`
5. 保存后等待 GitHub 生成网址。

## 添加到 iPhone 主屏幕

1. 用 iPhone 的 Safari 打开 GitHub Pages 网址。
2. 点击分享按钮。
3. 选择“添加到主屏幕”。
4. 确认名称后添加。

数据保存在手机本机浏览器里。换手机、清 Safari 数据或重新部署前，建议先在“追踪”页导出备份。
