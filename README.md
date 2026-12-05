# 英语点读网页（发布版）

公开地址：https://dpenglish-com.github.io/english-homework/

## 目录

- `index.html`：家长入口，列出各周点读页。
- `2026-11-16/index.html`：11月16—19日点读页。
- `2026-11-09/index.html`：11月9—12日点读页。
- `.nojekyll`：让 GitHub Pages 原样发布，不做 Jekyll 处理。

## 更新

1. 把新一周的点读页放到 `YYYY-MM-DD/index.html`。
2. 在 `index.html` 顶部加一张新卡片，旧的往下移。
3. 推送本目录到 GitHub 仓库 `DPEnglish-com/english-homework` 的 `main` 分支，GitHub Pages 自动发布。

## 为什么不再发 HTML 附件

iOS 微信不能把聊天里的 HTML 附件交给浏览器打开，也没有“用其他应用打开”的入口。发链接才能在微信里直接打开。图片和视频不受影响，仍可作为备用。

## 发布记录

- 2026-12-05：首次发布，含 11月9—12日、11月16—19日两周。已在 iPhone 尺寸的 WebKit 中验证点读播放；320、390、430 像素宽度无横向溢出。
