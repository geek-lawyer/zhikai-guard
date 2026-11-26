<div align="center">

# 知凯守卫战 · Zhikai Guard

**一位律师 + AI，把自己的律所做成了一款 3D 射击网页游戏。**
*A lawyer and an AI turned a real law office into a 3D browser shooter.*

### [▶ 立即试玩 / Play now](https://brbrhu.com/zhikai-guard/)

电脑和手机浏览器都能玩，无需下载 · Desktop & mobile browser, no install

![实机画面：街口开火、庭院里闯入者闪身步、律所前台交火、夜街炮击、律所招牌](screenshots/gameplay.gif)

</div>

---

## 这是什么

开庭前一天，上午 10:17，律所的警报响了。一群失控的机器闯了进来，你独自守在律所里。

- **19 关**，从开庭前一天上午守到第二天天亮：前十二关在白天，之后入夜，最后两关是破晓和清晨
- 场景照着江西萍乡一间真实律所的临街二楼建模：前台、楼梯间、电梯、主任室、咖啡角
- 第一人称射击：多种枪械、狙击镜、敌人分部位受伤、电台语音和字幕；临街窗口有机炮、大炮和导弹，对付坦克、直升机、运输机和伞兵
- 中文、英文、法文三种语言：界面、台词和配音都换，每个人只下载自己语言的文件
- 第一次开局有新手训练，跟着做一遍就会玩
- 手机可玩：虚拟摇杆、视角跟随路线、刘海和灵动岛避让、折叠屏和 iPad 适配（按钮按拇指摆，不随屏幕等比放大）

| | |
|---|---|
| ![律所前台](screenshots/02-reception.jpg) | ![街口：请上二楼](screenshots/03-street.jpg) |
| ![主任室保险柜](screenshots/04-safe.jpg) | ![律所各处](screenshots/05-office.jpg) |

## 怎么做出来的

- **作者不是程序员。** 游戏由律师本人提出想法、写剧本、试玩把关，代码由 AI（Claude Code）编写。
- **小步快跑。** 2026 年 11 月 12 日首次上线，头 4 天从 1.0 迭代到 2.17（24 个版本），两周后是 2.32（共 39 个版本）。每个小版本都能一句话说清，每次上线都留有一键回滚。
- **技术栈**：three.js + Draco 压缩模型，没有用游戏引擎；电台语音由开源 TTS 模型合成；纯静态网页部署。

想知道过程中踩过哪些坑，看 👉 [开发故事](docs/devlog.md)
想看每个版本的玩家向说明，看 👉 [更新日志](https://brbrhu.com/zhikai-guard/changelog.html)
想照着做一款自己的，看 👉 [方法论](docs/methodology.md)

## 为什么这里没有源码

这是一个**展示仓库**。游戏源码、三维模型和品牌素材不在这里公开：

- 部分第三方模型的许可不允许公开分发原文件，或不允许商用；
- 律所名称、标志和场景属于律所；
- 游戏计划上架国内小游戏平台，先保护好原作。

素材作者见 [CREDITS.md](CREDITS.md)。

---

## English

**Zhikai Guard** is a first-person 3D shooter that runs in the browser. You are the lawyer on duty at a real law office in Pingxiang, China. At 10:17 on the day before a hearing the alarm goes off and a swarm of rogue machines breaks in. Hold the office from that morning until dawn the next day, across 19 chapters.

- Built by a lawyer with no programming background, with all code written by an AI (Claude Code)
- First release on 12 November 2026; 24 small versions in the first four days and 39 in the first two weeks (v1.0 to v2.32), every release with a one-step rollback
- three.js + Draco, no game engine, static hosting
- Plays on desktop and mobile (touch joystick, notch-safe layout, foldables and iPads)
- Chinese, English and French: interface, dialogue and voice

This is a **showcase repository**: source code, 3D assets and brand materials are not published here. See [the devlog](docs/devlog.md) (Chinese) for how it was built.

---

⭐ 如果你喜欢这个故事，点个 Star。 If you like the story, a star helps.

© 2026 知凯守卫战 · 游戏及截图保留所有权利，文档采用 [CC BY 4.0](LICENSE)。
