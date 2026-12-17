---
title: "我给 Z.A.T.O. 做了一个简体中文汉化补丁"
description: "12,113 条文本、两轮盲审、402 条争议逐条裁定：Z.A.T.O. 简体中文增强汉化补丁 v1.0.0 的制作记录。"
date: "2026-12-17"
updated: "2026-12-17"
categories: ["Journal"]
tags: ["ZATO", "汉化", "视觉小说", "开源", "RenPy"]
type: story
image: "https://raw.githubusercontent.com/win8Morean/ZATO-Simplified-Chinese/main/assets/menu.png"
permalink: "/zato-chinese-patch"
---

> **前言**
> 博客好久没更新了，上一篇还是 8 月的。这次复活的原因很简单：我折腾了大半个月的汉化项目，终于能见人了。

## 起因

《Z.A.T.O. // I Love the World and Everything In It》是一款氛围非常对我胃口的视觉小说：黑白画面、后苏联式的阴郁日常、诗一样的文本。唯一的问题是，它只有英文。

啃生肉不是不行，但这种靠氛围和文字质感吃饭的作品，读得磕磕绊绊，体验直接打对折。既然没有现成的汉化，那就自己来。

![汉化后的主菜单](https://raw.githubusercontent.com/win8Morean/ZATO-Simplified-Chinese/main/assets/menu.png)

## 成品

补丁 v1.0.0 已于 2026 年 12 月 16 日发布到 GitHub：[win8Morean/ZATO-Simplified-Chinese](https://github.com/win8Morean/ZATO-Simplified-Chinese)。

- **12,113 条文本**全部翻译校对：11,951 条对白 + 56 条 UI + 104 个补充键 + 2 首场景诗
- **中英即时切换**：设置里随时切换语言，主菜单、对话、历史记录都不用重启，切换后对话历史也会跟着变
- **40 个术语词条**：随存档进度逐步解锁，防剧透设计，按 C 键或点击提示打开注释卡
- **字体**：单一复古思源宋体混排原版等宽英文字体，尽量贴合原作气质
- 适用于 Windows 版 Steam 英文原版（Ren'Py 8.0.3）

安装很简单：把压缩包里的 `game` 文件夹合并到 `ZATO.exe` 所在目录即可；卸载则删掉 `game/tl/zato_schinese/`，存档不受影响，卸载后能继续用英文玩。下载地址在 [GitHub Release](https://github.com/win8Morean/ZATO-Simplified-Chinese/releases) 页面。

![序章中文画面](https://raw.githubusercontent.com/win8Morean/ZATO-Simplified-Chinese/main/assets/prologue.png)

![设置页中英切换](https://raw.githubusercontent.com/win8Morean/ZATO-Simplified-Chinese/main/assets/settings.png)

![防剧透术语图鉴](https://raw.githubusercontent.com/win8Morean/ZATO-Simplified-Chinese/main/assets/glossary.png)

## 过程：这不是机翻直出

先把话说清楚：翻译用了 AI 辅助（主要是 Gemini 和 Codex），但流程不是「丢给模型、导出、打包」。

整个项目按 P0–P6 分阶段推进，每条文本都留了 ID 和数据指纹。审校时先依据英文原文和相邻上下文独立释义，再去对照已有译本的 A、B 两个参考版本，避免被参考译文带偏；每条按语义、语境、角色、文学、自然、术语六个维度打分，歧义、伏笔、诗歌、反话一律保留候选，不冒充定稿。

第二轮是全篇独立英文盲审加四方交叉对照，12,113 条 100% 过完，筛出 1,903 条修改建议，再按证据分流。最后 402 条争议项逐条裁定，其中 27 条是 Major 级错译——比如术语前后不一致、意象误读这类，不盲审根本发现不了。终审收口时全篇达成：未分流 0、未裁定 0、Major 0。

有个设计决策值得一提：早期版本做过持续双语对照和按住 Z 看英文原文，后来全砍了，改成设置内即时切换。原因很简单——玩的时候没人想按着键读字，切换应该是无感的。字体菜单也一并精简成单一字体，少即是多。

## 测试

汉化补丁最怕的不是翻译不好，是把游戏搞崩。所以测试做得比较较真：

- Ren'Py lint 差量校验，新增诊断 0
- 720p 全套功能实机测试：自动播放、快进、存读档、图鉴滚动、语言切换
- 900p / 1080p 缩放布局回归
- 纯净隔离副本里完整跑安装 → 游玩 → 存档 → 卸载 → 纯英续玩 → 重装
- 正文 2,497 + 图鉴 1,245 个渲染字符，逐字查缺字，0 缺字

中间还闹过一个乌龙：卸载测试的截图全黑，查了半天发现不是游戏黑屏，是 Windows 后台启动时窗口最小化导致的截图读到全零帧。虚惊一场，但也顺手把测试探针补成了双通道截图加像素校验。

## 后续

发布后在小黑盒发了[推荐帖](https://www.xiaoheihe.cn/bbs/post_share?link_id=d31972fc0b70)，没想到收藏比点赞还多，还有人直接在评论区求补丁。有人愿意玩，这大半个月就不算白干。

如果你也喜欢这种阴郁又温柔的作品，欢迎去 [GitHub 仓库](https://github.com/win8Morean/ZATO-Simplified-Chinese) 下载试试。翻译上有不顺的地方欢迎[提 issue](https://github.com/win8Morean/ZATO-Simplified-Chinese/issues)，v1.0.0 只是个开始。
