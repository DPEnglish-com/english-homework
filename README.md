# 英语点读网页（发布版）

公开地址：https://dpenglish-com.github.io/english-homework/

## 目录

- `index.html`：家长入口，列出各周点读页。
- `2026-12-07/index.html`：12月7—10日四页小书。
- `2026-12-07/A-D-手写作业.pdf`：A–D 手写纸，家长打印用。
- `2026-11-16/index.html`：11月16—19日点读页。
- `2026-11-09/index.html`：11月9—12日点读页。
- `.nojekyll`：让 GitHub Pages 原样发布，不做 Jekyll 处理。

## 更新

1. 把新一周的点读页放到 `YYYY-MM-DD/index.html`。
2. 在 `index.html` 顶部加一张新卡片，旧的往下移。
3. 推送本目录到 GitHub 仓库 `DPEnglish-com/english-homework` 的 `main` 分支，GitHub Pages 自动发布。

## 为什么不再发 HTML 附件

iOS 微信不能把聊天里的 HTML 附件交给浏览器打开，也没有“用其他应用打开”的入口。发链接才能在微信里直接打开。图片和视频不受影响，仍可作为备用。

## 12月7—10日内容

| 日期 | 玩具 | 句子 | 字母 | 当天任务 |
| --- | --- | --- | --- | --- |
| 周一 12/7 | balloon、ball | What is this? / This is a balloon.；Do you have a ball? / Yes, I do.；Who is she? / She is Julie. | Aa apple、Bb baby | 指球问家长 Do you have a ball? |
| 周二 12/8 | doll、yo-yo | What is this? / This is a doll.；Do you have a yo-yo? / No, I don't.；Who is he? / He is Mike. | Cc cat、Dd dog | 指娃娃问家长 Do you have a doll? |
| 周三 12/9 | 四个玩具 | What is this? / This is a ball.；Do you have a doll? / Yes, I do.；Who is she? / She is Emma. | A–D | 和家长互相问 Do you have a...? |
| 周四 12/10 | 四个玩具 | What is this? / This is a yo-yo.；Do you have a balloon? / Yes, I do.；Who is he? / He is Danny. | A–D | 录 20–30 秒小展示 |

人物：Julie（balloon）、Danny（ball）、Emma（doll）、Mike（yo-yo），均出自课本 Unit 2 Lesson 1。

## 发音与制作

- 单词、字母、人名：有道 `dictvoice` 美音。
- 整句：有道能整句则用；`Do you have a balloon?`、`He is Danny.` 等读不了的句子用分段拼接；DeepSeek TTS 余额恢复后可一键重生成。
- 全部音频内嵌 base64，页面不请求外部音频；页面不写 API key。
- 生成与校验脚本在 `2026-12-07_课后作业/制作素材/`（`build_audio.py`、`build.py`、`verify.py`）。

## 发布记录

- 2026-12-07：发布 12月7—10日“我的气球玩具箱”四页小书；含 A–D 手写 PDF 下载；Chrome/桌面预览与 320、390、430 宽度检查通过。iPhone 实机请点开确认声音。
- 2026-12-05：首次发布，含 11月9—12日、11月16—19日两周。已在 iPhone 尺寸的 WebKit 中验证点读播放；320、390、430 像素宽度无横向溢出。
