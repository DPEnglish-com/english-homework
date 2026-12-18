# 英语点读网页（发布版）

公开地址：https://dpenglish-com.github.io/english-homework/

## 目录

- `index.html`：家长入口，列出各周点读页。
- `2026-12-21/index.html`：12月21—24日“Hello, Good-bye”四页小书。
- `2026-12-21/Lesson-3-Story.pdf`：Lesson 3 手写纸（Hello、Good-bye、boys、girls、Story）。
- `2026-12-14/index.html`：12月14—17日点读页。
- `2026-12-14/Lesson-1-Toys.pdf`、`Lesson-2-Toys.pdf`：Lesson 1 / 2 手写纸。
- `2026-12-07/index.html`：12月7—10日点读页。
- `2026-11-16/index.html`：11月16—19日点读页。
- `2026-11-09/index.html`：11月9—12日点读页。
- `.nojekyll`：让 GitHub Pages 原样发布，不做 Jekyll 处理。

## 更新

1. 把新一周的点读页放到 `YYYY-MM-DD/index.html`。
2. 在 `index.html` 顶部加一张新卡片，旧的往下移。
3. 推送本目录到 GitHub 仓库 `DPEnglish-com/english-homework` 的 `main` 分支，GitHub Pages 自动发布。

## 为什么不再发 HTML 附件

iOS 微信不能把聊天里的 HTML 附件交给浏览器打开，也没有“用其他应用打开”的入口。发链接才能在微信里直接打开。图片和视频不受影响，仍可作为备用。

## 12月21—24日内容

| 日期 | 新词 | 故事句子 | 复习 | 当天任务 |
| --- | --- | --- | --- | --- |
| 周一 12/21 | Hello、Hi | Hi, boys and girls.；Hello, Mrs. Adams.；Hello! | train、boat | 和家人说 Hello! Hi! |
| 周二 12/22 | Good-bye、Bye | Bye, children.；Good-bye, Mrs. Adams.；Good-bye! | jet、car | 放学时说 Good-bye! |
| 周三 12/23 | boys、girls | Hi, boys.；Hi, girls.；Good-bye, boys. | 四个 Lesson 2 玩具 | 指着男孩说 boys，指着女孩说 girls |
| 周四 12/24 | Hello、Good-bye | Hi, boys and girls.；Hello, Mrs. Adams.；Good-bye, Mrs. Adams. | 四个 Lesson 2 玩具 | 和爸爸妈妈演一遍 |

人物：Julie、Danny、Emma、Mike、Mrs. Adams，均出自课本 Unit 2 Lesson 3 Story。

## 发音与制作

- 单词：有道 `dictvoice` 美音。
- 故事句子：DeepSeek TTS 整句生成，一共 22 条音频。
- 全部音频内嵌 base64，页面不请求外部音频；页面不写 API key。
- 生成与校验脚本在 `2026-12-21_课后作业/制作素材/`（`build_audio.py`、`build.py`、`verify.py`）。

## 往期

- 12月14—17日：玩具出发啦，Lesson 2 toys（train、boat、jet、car），句型 What is it? It's a...
- 12月7—10日：我的气球玩具箱，Lesson 1 toys（balloon、ball、doll、yo-yo），句型 What is this? This is a...
- 11月16—19日：我的彩色文具盒，美术用品、文具和七种颜色。
- 11月9—12日：我的英语小冒险，问候、动作、I / You。

## 发布记录

- 2026-12-21：发布 12月21—24日“Hello, Good-bye”四页小书；含 Lesson 3 手写 PDF；Chrome/桌面预览与 320、390、430 宽度检查通过。iPhone 实机请点开确认声音。
- 2026-12-14：发布 12月14—17日“玩具出发啦”四页小书；含 Lesson 1 / Lesson 2 手写 PDF。
- 2026-12-07：发布 12月7—10日“我的气球玩具箱”四页小书；含 A–D 手写 PDF 下载。
- 2026-12-05：首次发布，含 11月9—12日、11月16—19日两周。已在 iPhone 尺寸的 WebKit 中验证点读播放；320、390、430 像素宽度无横向溢出。
