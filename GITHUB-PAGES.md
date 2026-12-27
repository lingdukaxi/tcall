# 部署 + 打包 APK 手册

## 第一步：部署到 GitHub Pages

1. 在 github.com 新建一个仓库，名字随意（如 `talk`），选 **Public**，不要勾选 README。
2. 把下面 5 个文件拖进仓库网页（Add file → Upload files）：
   - `index.html`
   - `manifest.webmanifest`
   - `sw.js`
   - `icon-192.png`
   - `icon-512.png`
3. 仓库页 → **Settings → Pages** → Source 选 **Deploy from a branch**，Branch 选 **main / (root)** → Save。
4. 等 1~2 分钟，页面上会显示网址，形如：
   `https://你的用户名.github.io/talk/`
5. 手机打开这个网址试一次：生成邀请码 → 用另一台设备打开同样网址接听，确认能连。

## 第二步：生成 APK（云端打包）

1. 打开 <https://www.pwabuilder.com>，把上面那个网址填进去，点 Start。
2. 选 **Android** 打包，下载生成的 zip。
3. zip 里有一个可以直接安装的 APK（测试签名）。传到手机安装即可。
4. 打开 App = 打开你的网页，功能与网页完全一致（语音识别走 Chrome 内核，可用）。

## 注意（重要）

- TWA 型 APK 依赖手机上有 **Chrome 浏览器**（或完整的 WebView）。若安装后打不开或退回浏览器标签页，请先装 Chrome。
- 若想要「全屏无地址栏」的正式形态，PWABuilder 会要求把它生成的 `assetlinks.json` 放进仓库的 `.well-known/` 目录重新部署；测试签名版可以先跳过这步。
- 兜底方案：不装 APK，用 Chrome 打开网址 → 菜单 → **添加到主屏幕**，同样有图标、全屏，效果接近 App。
