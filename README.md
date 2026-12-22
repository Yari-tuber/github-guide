# GitHub 从入门到进阶 · 资料手册

配合亚里的视频《GitHub 从入门到进阶》。命令、提示词、模板、快捷键、报错对照、推荐项目，都在这一页，往下翻或者用右上角的目录跳。

- PDF 版：右边栏 Releases 里下载
- 可以直接拿去用的文件：[templates](templates)
- 视频里做的演示项目：https://github.com/Yari-tuber/first-commit-mv

2026 年 12 月 22 日核对。

## 先看这一张

整节课就这十三件事，从上往下，由浅入深。不知道做什么的时候，照着第三列跟 AI 说。

| 想做什么 | 在 GitHub 上看哪里 | 跟 AI 这么说 | 怎么检查 |
|---|---|---|---|
| 看懂一个项目 | 说明书 README | 这是干什么的？我要准备什么？我的电脑能用吗？ | 和说明书开头几句对得上 |
| 判断能不能用 | 许可证、最近更新 | 看一遍它的说明书和许可证：我能不能改一改拿去商用？有没有风险？ | 打开许可证，找到那一句 |
| 自己找工具 | 搜索框、Trending | 我想要一个能……的免费工具。给我三个英文搜索词，再比一比最靠前的三个项目 | 收藏数、更新时间、许可证再看一眼 |
| 挑安装包 | 右边的 Releases | 这里这么多文件，我是 Windows 电脑，该下哪一个？ | 只从项目自己的页面下 |
| 装 AI 技能 | 仓库的网址 | 先看一遍说明书，告诉我它会在我电脑上做什么，我同意了再装 | 问它装在哪，让它先做个小的 |
| 报错了 | Issues，把 open 改成 closed | 去这个项目的 Issues 里找找，有没有人碰到过，怎么解决的？别人贴的命令先别跑 | 先问清命令是干什么的 |
| 放上去变网址 | Settings 里的 Pages | 帮我建一个公开仓库，把这个文件夹传上去，打开 GitHub Pages，把网址给我 | 用手机打开，看画面出没出来 |
| 存一版、退一版 | Commits | 提交一次，说明写清楚改了什么 / 回到上一版，也推上去 | 看最上面那条提交 |
| 守住密码 | 公开还是私有 | 推送之前检查一遍，有没有密钥、密码、手机号，有就挡住 | 看这次传了哪几个文件 |
| 写成清单派活 | Issues | 看一下第 2 个 Issue，查清楚是什么原因 | 做完一条，关一条 |
| 放心试新做法 | Pull requests | 开个分支把它修好，再开一个 PR，合并以后自动关掉那条 Issue | 看它动了几个文件 |
| 给 AI 立规矩 | AGENTS.md、Actions | 写一份 AGENTS.md：先开分支，改完开 PR 给我看，不许传密码，改完跑一遍检查 | 看提交旁边是不是绿勾 |
| 改造别人的项目 | 右上角 Fork | 把这个项目复制到我名下，改成…… | 先看许可证允不允许改 |

## 名词，一句话一个

不用背。看到不认识的，回来查一眼。

| 英文 | 中文 | 一句话 | 在哪看到 |
|---|---|---|---|
| Git | 记版本的软件 | 装在你电脑上，把每一次修改按顺序记下来 | 你的电脑里 |
| GitHub | 放项目的网站 | 把 Git 记好的项目放到网上，给人看、一起改 | github.com |
| Repository / Repo | 仓库 | 一个项目的页面，文件和历史都在里面 | 每个项目的首页 |
| README | 说明书 | 作者写的：这是什么，怎么装，怎么用 | 仓库页往下滚 |
| Star | 收藏 | 多少人收藏了它，k 是千 | 右上角 |
| Watch | 盯更新 | 选 Custom 只勾 Releases，出新版才通知你 | 右上角 |
| Fork | 复制一份 | 把别人的整个仓库复制到你名下，随便改 | 右上角 |
| Releases | 发布页 | 作者打包好的成品，软件从这里下 | 右边栏 |
| License | 许可证 | 作者允许你怎么用 | 右边栏 |
| Issues | 问题区 | 报错、提建议、派活 | 顶部标签 |
| Commit | 提交 | 记下这一次改了什么，线上多一个点 | Commits 页 |
| Diff | 改动对比 | 红的是删掉的，绿的是加上的 | 点开一次提交 |
| Revert | 撤销 | 新加一次提交，把之前那次改回去，历史不会丢 | PR 页、Desktop |
| Branch | 分支 | 从主线分出去的一条线，在旁边改不影响主线 | 文件列表左上角 |
| main | 主线 | 默认的那条线，别人看到的就是它 | 同上 |
| Pull request / PR | 请求合并 | 我在旁边改好了，请你看一看再合进来 | 顶部标签 |
| Merge | 合并 | 把分支合回主线 | PR 页 |
| Conflict | 冲突 | 两边改了同一行，要你决定留哪个 | PR 页 |
| Clone | 克隆 | 把网上的整个仓库拿到电脑上 | 绿色 Code 按钮 |
| Push | 推送 | 把电脑上的提交送到网上 | 你的电脑里 |
| Pull | 拉取 | 把网上的新东西拿回电脑 | 你的电脑里 |
| Public / Private | 公开 / 私有 | 谁都能看 / 只有你和你请的人能看 | 建仓库时选 |
| GitHub Pages | 免费网页 | 把仓库变成一个网址 | Settings 里 |
| Actions | 自动干活 | 每次推送自动检查，也能定时跑 | 顶部标签 |
| AGENTS.md | 给 AI 的规矩 | 写给 AI 看的说明书，换哪个 AI 都照着来 | 仓库最外层 |
| .gitignore | 不上传的名单 | 写在里面的文件，Git 当没看见 | 仓库最外层 |
| Skill | 技能 | 写给 AI 的操作手册，装上就多会一样本事 | 很多仓库本身就是 |
| Trending | 热榜 | 今天、这周、这个月涨得最快的项目 | github.com/trending |

## 看懂一个仓库页

第一次来，只看三处：说明书、最近更新、右边栏。其他的认得就行。

![仓库页的上半截（LocalSend，2026 年 12 月）](images/repo_top.png)

|   | 写着什么 | 是干什么的 | 要不要看 |
|---|---|---|---|
| 1 | 作者 / 项目名 | 斜杠前面是谁做的，后面是叫什么 | 看一眼 |
| 2 | Code　Issues　Pull requests… | 一排标签。平时只认 Code（现在这页）和 Issues（问题区） | 认两个 |
| 3 | Watch　Fork　Star | 盯更新、复制一份、收藏 | 看收藏数 |
| 4 | 绿色的 Code | 下的是原材料。要软件别点这里 | 资料才用 |
| 5 | 最近一次更新 | 几天前、几个月前，说明有没有人在管 | 一定要看 |
| 6 | About | 一句话简介，下面是许可证和收藏数 | 一定要看 |
| 7 | Releases | 打包好的成品，软件从这里下 | 一定要看 |

> README 在文件列表下面，往下滚就是。先找有没有截图，再找 Download、Install、Quick start 这几个词。说明书顶上常有「中文」两个字，点一下就换成中文版。

## 能不能用，靠不靠谱

下载之前花一分钟，能躲开大部分坑。

| 看什么 | 放心 | 多留个心眼 |
|---|---|---|
| 最近更新 | 几天到几个月内有人改 | 一两年没动过 |
| 收藏怎么涨的（star-history.com） | 慢慢往上爬 | 一夜之间竖起来 |
| Issues | 有人问，也有人答 | 一堆报错没人理 |
| 下载的地方 | 项目自己的 Releases | 网盘、「加速站」、评论区里的链接 |
| 压缩包 | 直接能解压 | 要输密码才能解压：不下 |
| 让你跑的命令 | 写在作者的说明书里 | 陌生人贴在评论区里：先问 AI 它是干什么的 |

### 许可证怎么看

| 写着 | 能不能用 | 要记得 |
|---|---|---|
| MIT | 随便用，商用也行 | 保留作者的名字和许可证 |
| Apache-2.0 | 随便用，商用也行 | 保留名字和许可证，改过的地方要注明 |
| GPL-3.0 | 能用能改 | 改了再发布出去，也要用同样的许可证公开 |
| AGPL-3.0 | 能用能改 | 比 GPL 更严：放在网上给别人用，也算发布 |
| Unlicense / CC0 | 随便用，不用署名 | 作者放弃了权利 |
| 什么都没写 | 不能随便用 | 默认所有权利都归作者 |
| All rights reserved | 只能看 | 比如 Claude Code：仓库公开，权利保留 |

> 这是帮你快速判断用的，不是法律意见。要拿去做生意，把许可证原文看一遍，拿不准就问作者。

## 自己找到好东西

搜索框里能加条件。下面每一条都能直接复制。

| 加上这个 | 意思 | 例子 |
|---|---|---|
| `stars:>1000` | 一千人以上收藏的 | `pdf stars:>1000` |
| `stars:500..5000` | 五百到五千之间，找小而好的 | `agent stars:500..5000` |
| `pushed:>2026-06-01` | 这天以后还更新过的 | `notion pushed:>2026-06-01` |
| `created:>2026-01-01` | 今年新出的 | `skill created:>2026-01-01` |
| `in:name` | 只搜项目名字 | `skills in:name` |
| `in:readme` | 只搜说明书 | `中文教程 in:readme` |
| `topic:mcp` | 按作者打的标签找 | `topic:mcp stars:>1000` |
| `license:mit` | 只要 MIT 许可证的 | `photo license:mit` |
| `language:python` | 按编程语言 | `scraper language:python` |
| `archived:false` | 去掉已经停更归档的 | `editor archived:false` |

### 直接复制就能搜

**还在更新的 AI 技能**

```text
skills in:name stars:>1000 pushed:>2026-06-01
```

**今年新出的 MCP 项目**

```text
topic:mcp stars:>1000 created:>2026-01-01
```

**中文教程**

```text
教程 in:name,description stars:>2000 pushed:>2026-01-01
```

**别人整理好的精选清单**

```text
awesome 加上你要的东西，比如 awesome chatgpt
```

**某个软件已经解决的报错（在 Issues 里搜）**

```text
repo:localsend/localsend is:issue is:closed 报错里的英文词
```

### 改一下网址，就有新用法

| 怎么改 | 会看到什么 |
|---|---|
| github.com 换成 deepwiki.com | AI 写好的图文说明，还能接着问（大一点的项目才有） |
| 仓库网址后面加 /releases/latest | 永远跳到最新一版，存成书签就行 |
| github.com 换成 gitingest.com | 整个仓库变成一份纯文字，复制给 AI 看 |
| 仓库页按键盘上的句号 | 打开网页版编辑器，能看能改（要先登录） |
| 提交或 PR 的网址后面加 .diff | 只剩改动的文字，发给 AI 帮你看改了什么 |
| star-history.com 贴上项目名 | 看收藏数是怎么涨起来的 |
| download-directory.github.io 贴上文件夹网址 | 只下载这一个文件夹 |

> gitingest、deepwiki 这类是第三方网站，只拿来看公开的项目，别把私有的东西交给它们。

## 拿回来：该下哪个文件

先分清你要的是软件、资料，还是给 AI 用的技能。

| 要的是 | 去哪拿 | 怎么用 |
|---|---|---|
| 软件 | 右边栏 Releases → Assets | 照下面这张表挑安装包 |
| 资料、菜谱、提示词 | 绿色 Code → Download ZIP | 解压就能看 |
| 其中一个文件 | 点进那个文件，右上角的下载图标 | 直接下 |
| 其中一个文件夹 | 网址贴到 download-directory.github.io | 下来是压缩包 |
| AI 技能、只有源代码的 | 把网址发给能动手的 AI | 让它自己装 |

### 安装包对照

| 你的设备 | 文件名里找 | 结尾是 |
|---|---|---|
| Windows 电脑 | windows 或 win，加 x86-64 / x64 / amd64 | .exe 或 .msi；.zip 是解压就用的 |
| Windows，高通芯片的本子 | windows，加 arm64 | .exe 或 .zip |
| 苹果电脑，M 系列芯片 | macos 或 darwin，加 arm64 / aarch64 | .dmg |
| 苹果电脑，英特尔芯片 | macos 或 darwin，加 x64 / x86-64 | .dmg |
| 安卓手机 | android，加 arm64-v8a | .apk |
| Linux | linux，加 x86-64 | .AppImage、.deb 或 .rpm |
| 都不要点 | Source code | 这是源代码，不是安装包 |

### 装的时候弹出安全提示

| 系统 | 写着什么 | 确认来源没问题以后 |
|---|---|---|
| Windows | Windows 已保护你的电脑 | 点「更多信息」，再点「仍要运行」 |
| 苹果电脑 | 无法验证开发者 | 系统设置 → 隐私与安全性 → 往下拉 →「仍要打开」 |

> 很多免费软件的作者没有花钱买签名，就会弹这个。前提是你确定它来自项目自己的 Releases；来路不明的，直接删掉。

## AI 技能：装上就能用

技能（Skill）是写给 AI 的操作手册。把网址发给能动手的 AI，让它自己装。

**装之前先问清楚**

```text
先看一遍这个项目的说明书和脚本，告诉我它会在我电脑上做什么、要联网吗、要不要花钱，我同意了再装：
<仓库网址>
```

**装好以后**

```text
装在哪了？以后我怎么叫它？先用它做一个最小的例子给我看。
```

**不想要了**

```text
把刚才装的 <名字> 卸掉，它放过哪些文件，一起清干净，先列给我看。
```

能动手的 AI，指的是能读写你电脑上的文件、能运行命令的那种，比如 Codex、Claude Code、Pi、OpenCode。只能聊天的 AI 装不了，但可以让它帮你看懂说明书。

### 去哪找

| 地方 | 有什么 |
|---|---|
| `anthropics/skills` | Anthropic 官方的技能，看看一个技能长什么样 |
| `obra/superpowers` | 一整套教 AI 怎么按步骤干活的技能 |
| `Yari-tuber/mv-director` | 视频里用的：给一首歌，用代码做出 MV |
| `搜索框里搜` | skills in:name stars:>1000 pushed:>2026-06-01 |

## 值得先收藏的项目

收藏数是 2026 年 12 月 22 日查的。许可证写着「看原文」的，用之前点进去看一眼。

| 项目 | 是什么 | 收藏 | 许可证 |
|---|---|---|---|
| `localsend/localsend` | 手机和电脑互传文件 | 10.5 万 | Apache-2.0 |
| `Anduin2017/HowToCook` | 程序员写的做菜指南，中文 | 10.5 万 | Unlicense |
| `jgraph/drawio-desktop` | 画流程图，免费 | 6.5 万 | GPL-3.0 |
| `excalidraw/excalidraw` | 手绘风格的白板 | 13.8 万 | MIT |
| `obsproject/obs-studio` | 录屏、直播 | 8.1 万 | GPL-2.0 |
| `ShareX/ShareX` | Windows 截图、录屏 | 4.3 万 | GPL-3.0 |
| `Stirling-Tools/Stirling-PDF` | 处理 PDF 的工具箱 | 9.9 万 | 看原文 |
| `upscayl/upscayl` | 把图片变清楚 | 5.5 万 | AGPL-3.0 |
| `siyuan-note/siyuan` | 中文笔记软件 | 4.8 万 | AGPL-3.0 |
| `microsoft/markitdown` | 把 Word、PDF 变成 AI 好读的文字 | 20.3 万 | MIT |
| `ollama/ollama` | 在自己电脑上跑 AI 模型 | 19.1 万 | MIT |
| `open-webui/open-webui` | 自己搭一个聊天 AI 界面 | 16.2 万 | 看原文 |
| `openai/codex` | OpenAI 的 AI 编程工具 | 14.0 万 | Apache-2.0 |
| `earendil-works/pi` | 视频里演示用的 AI 工具 | 12.8 万 | MIT |
| `farion1231/cc-switch` | 给 AI 编程工具换模型 | 16.3 万 | MIT |
| `openclaw/openclaw` | 能替你干活的 AI 助手 | 39.7 万 | MIT |
| `obra/superpowers` | 教 AI 按步骤干活的技能包 | 34.2 万 | MIT |
| `anthropics/skills` | Anthropic 官方技能 | 21.1 万 | 看原文 |
| `punkpeye/awesome-mcp-servers` | 能接进 AI 的工具大全 | 9.9 万 | MIT |
| `microsoft/generative-ai-for-beginners` | 微软的 AI 入门课，21 节 | 12.6 万 | MIT |
| `dair-ai/Prompt-Engineering-Guide` | 提示词指南 | 8.1 万 | MIT |
| `f/prompts.chat` | 大家分享的提示词 | 18.1 万 | 看原文 |
| `521xueweihan/HelloGitHub` | 中文，每月推荐一批入门项目 | 19.7 万 | 看原文 |
| `sindresorhus/awesome` | 精选清单的总目录 | 55.7 万 | CC0-1.0 |

## 建一个自己的仓库

在网页上就能做完，一条命令都不用。

### New repository 每一格怎么填

| 格子 | 填什么 |
|---|---|
| `Repository name` | 名字。用英文，单词之间用短横线，不要空格。它会出现在网址里 |
| `Description` | 一句介绍，中文也行，空着也行 |
| `Choose visibility` | Public 谁都能看；Private 只有你和你请的人能看。都免费，默认是 Public |
| `Add README` | 打开。自动带上一份说明书 |
| `Add .gitignore` | 先不动，以后让 AI 加 |
| `Add license` | 想让别人放心用，选 MIT License |

> 电脑上已经有一个文件夹、想整个传上去的，建仓库时 README、.gitignore、License 都先别加，免得两边对不上。用 GitHub Desktop 的 Publish repository 最省事。

### 把文件放进去

Add file → Upload files → 把文件夹里面的文件全选拖进去 → 写一句说明 → Commit changes。网页上传，一个文件最大 25 MB；用命令或 Desktop 推送，最大 100 MB。再大的视频，放到 Release 的附件里。

### 变成网址（GitHub Pages）

Settings → 左边的 Pages → Source 选 Deploy from a branch → Branch 选 main，文件夹选 /(root) → Save。等一两分钟，最慢可能要 10 分钟。网址是：你的用户名.github.io/仓库名

| 打不开、显示 404 | 怎么办 |
|---|---|
| 刚保存完 | 再等几分钟，刷新 |
| 首页文件名 | 必须是小写的 index.html，放在最外层，不能在子文件夹里 |
| 仓库是私有的 | 免费账号只有公开仓库能开 Pages |
| 网页出来了，图片没出来 | 把 /img/a.png 这种斜杠开头的地址，改成 img/a.png |

### 改错了也能救

名字：Settings 第一格能改。公开还是私有、删掉整个仓库：Settings 拉到最底下的 Danger Zone。删掉仓库撤不回来，先想清楚。

## 写一份像样的说明书

README 是门面。让 AI 写，你读一遍再放上去。

**跟 AI 说**

```text
看一遍这个项目，写一份中文 README.md：第一句说清它是什么，再写怎么用（一步一步），放一张截图，最后写许可证。别夸，别写用不到的。
```

**模板**

```text
# 项目名字

一句话说清它是什么，给谁用。

![截图](screenshot.png)

## 怎么用
1. 打开网址：<你的网址>
2. 点……
3. 看到……

## 想自己改
- 主要的文件是 index.html
- 改完提交一次，网址会自己更新

## 许可证
MIT
```

### 排版用这几个就够

| 这样写 | 出来是 |
|---|---|
| `# 标题` | 大标题。两个 # 是小标题 |
| `- 一条` | 列表 |
| `1. 第一步` | 带数字的列表 |
| `**重点**` | 加粗 |
| `[文字](网址)` | 链接 |
| `![说明](图片.png)` | 图片 |
| `> 引用的话` | 引用 |
| `- [ ] 没做　- [x] 做完了` | 可以打勾的清单 |

## 常用的 Git 命令

不用背。左边是命令，右边是跟 AI 怎么说。知道它在干什么，看得懂 AI 替你敲了什么，就够了。

### 第一次用，报上名字

| 命令 | 是干什么的 |
|---|---|
| `git config --global user.name "你的名字"` | 以后每次提交，写的就是这个名字 |
| `git config --global user.email "你的邮箱"` | 会公开。想藏起来，用 GitHub 给的 noreply 邮箱 |

### 每天都用

| 命令 | 是干什么的 | 跟 AI 说 |
|---|---|---|
| `git clone <网址>` | 把网上的整个仓库拿到电脑上 | 把这个仓库拿下来 |
| `git status` | 看看改了哪些、还没提交哪些 | 现在改了哪些，还没提交的有哪些 |
| `git add .` | 把改动都放进这次提交 | （和下一条一起说） |
| `git commit -m "说明"` | 记下这一版 | 提交一次，说明写清楚改了什么 |
| `git push` | 送到网上 | 推送到 GitHub |
| `git pull` | 把网上的新东西拿回来 | 先把网上最新的拉下来 |
| `git log --oneline` | 看这条线上的每一个点 | 最近几次都改了什么 |
| `git diff` | 看具体改了哪几行 | 这次动了哪几行，讲给我听 |

### 分支

| 命令 | 是干什么的 | 跟 AI 说 |
|---|---|---|
| `git switch -c 名字` | 开一条新的线，并走过去 | 开个新分支来改 |
| `git switch main` | 回到主线 | 回到主线 |
| `git branch` | 看现在有哪几条线 | 现在有哪几个分支 |
| `git merge 名字` | 把那条线合进来 | 把它合进主线 |
| `git branch -d 名字` | 合完了，删掉那条线 | 合完把分支删掉 |

### 改坏了，按走到哪一步来救

| 走到哪了 | 命令 | 会怎样 |
|---|---|---|
| 改乱了，还没提交 | `git restore 文件名` | 回到上次提交的样子。没提交的改动找不回来 |
| 还没提交，但加错了文件 | `git restore --staged 文件名` | 只是拿出来，内容不丢 |
| 提交了，说明写错了，没推送 | `git commit --amend -m "新说明"` | 改掉上一条说明 |
| 提交了，没推送，想重来 | `git reset --soft HEAD~1` | 撤回这次提交，改动都还在 |
| 已经推送了 | `git revert HEAD` | 新加一次「撤销」，历史不丢。最安全 |
| 以为东西没了 | `git reflog` | 列出你走过的每一步，提交过的多半能找回来 |
| 改到一半，要先干别的 | `git stash　再用 git stash pop` | 先收起来，回头再拿出来 |

> 看到 --hard 和 --force 先停一下。git reset --hard 会丢掉没提交的改动，git push --force 会盖掉网上的历史。AI 要用这两个，先让它说清楚会丢什么。

## 不想碰命令：GitHub Desktop

官方的免费软件，desktop.github.com。命令能做的日常操作，它都有按钮。

| 想做什么 | 点哪里 |
|---|---|
| 登录 | Sign in to GitHub.com，跳到浏览器授权一次 |
| 把网上的仓库拿下来 | File → Clone repository |
| 把电脑里的文件夹传上去 | File → Add local repository → create a repository → Publish repository |
| 看改了什么 | 左边 Changes，点文件，右边红的是删掉、绿的是加上 |
| 提交 | 左下角写一句说明 → Commit to main |
| 推送 | 顶上的 Push origin |
| 看网上有没有新的 | 顶上的 Fetch origin，有就变成 Pull origin |
| 开分支 | 顶上 Current branch → New branch |
| 还没提交，不要了 | 在文件上点右键 → Discard changes |
| 提交了，没推送，撤回 | 左下角的 Undo |
| 推送过了，撤销某一次 | History → 在那条上点右键 → Revert changes in commit |

> 第一次 Publish 的时候有一个勾：Keep this code private，默认勾着。要做成网址、要给别人看，先去掉。

## 守住密码和密钥

公开的仓库，谁都能看，机器人也在看。

**.gitignore 模板：放在仓库最外层**

```text
# 密钥和密码
.env
.env.*
!.env.example
*.pem
*.key
secrets/
credentials*
id_rsa*
id_ed25519*

# 装出来的、跑出来的，不用传
node_modules/
.venv/
__pycache__/
dist/
*.log

# 系统自己生成的
.DS_Store
Thumbs.db
```

**跟 AI 说**

```text
加一个 .gitignore，有密钥、密码的文件都别传。推送之前检查一遍这次要传的文件，有没有密钥、密码、手机号、身份证号，列给我看。
```

### 已经传上去了，按这个顺序来

|   | 做什么 | 为什么 |
|---|---|---|
| 1 | 马上去发密钥的平台，把它作废，换一把新的 | 删文件没用，往回翻一次提交还在 |
| 2 | 把新的写进 .env，加进 .gitignore | 以后都不会再传上去 |
| 3 | 看一眼账单和用量 | 有没有被别人用过 |

> 放笔记、合同、简历，建仓库的时候选 Private。先公开、后来才改成私有的，之前可能已经有人存过。

## 写成清单派活：Issue

一条只写一件事。写清楚，人看得懂，AI 也看得懂。

**Issue 模板**

```text
标题：手机上打开要等好久，一直黑屏

在哪：用手机打开 <网址>
看到什么：黑屏，圈一直在转，过了很久才出画面
希望怎样：几秒内能看到画面，等的时候有提示
我的设备：安卓手机，用流量
```

**让 AI 去查**

```text
看一下第 2 个 Issue，先查清楚是什么原因，告诉我打算怎么改，我同意了再动手。
```

**去别人的项目提问之前**

```text
去这个项目的 Issues 里找找，有没有人碰到过我这个问题，怎么解决的？别人贴的命令先别跑，告诉我它是干什么的。
```

去别人那里提问，写清三样：你做了什么，看到了什么（报错整段贴上），用的什么系统和版本。先搜再问，把 state:open 改成 state:closed，看已经解决的。

## 放心试：分支和 PR

在旁边改，看过再合。不满意就扔，线上一点不受影响。

|   | 谁来做 | 做什么 |
|---|---|---|
| 1 | 你说 | 开个分支把它修好，再开一个 PR，说明里写上 Fixes #2 |
| 2 | AI 做 | 开分支，改，提交，推送，开 PR |
| 3 | 你看 | PR 页的 Files changed：动了几个文件，和你要的对不对得上 |
| 4 | 你说 | 哪一行不满意，点那一行左边的加号写意见，再说：看一下 PR 上我写的意见，照着改 |
| 5 | 你说 | 合并吧，分支删掉。Fixes #2 会让那条 Issue 自己关上 |
| 或者 | 你说 | 不要了，关掉这个 PR，分支也删掉，线上的不要动 |

**让两个方案打擂台**

```text
开两个分支，按两种思路各做一版，各开一个 PR，把两版的区别列给我，我来挑。
```

**碰到冲突**

```text
把冲突讲给我听：两边各改了什么，改的是哪几行，你建议留哪个。我定了你再改。
```

## 给 AI 立规矩：AGENTS.md

放在仓库最外层。Codex、Cursor、Gemini CLI 会自己去读，新版的 Claude Code 也会（仓库里没有 CLAUDE.md 的时候）。

**模板：照着改**

```text
# 给 AI 的规矩

## 这个项目是什么
一句话。首页是 index.html，网址是 <你的网址>。

## 必须遵守
1. 先开分支，不许直接推到 main。
2. 改完开 PR，写清楚：改了什么，怎么验证的，会不会影响线上。
3. 等我看过、说合并，才能合并。
4. 不许把密钥、密码、.env 传上来。
5. 改完一定要在浏览器里真的打开看一眼，不能只看文件在不在。

## 不要做
- 不要顺手改我没提的地方。
- 不要装新的依赖，非装不可先问我。
- 不要用 --force、--hard。

## 我的习惯
- 说明用中文写。
- 一次只做一件事。
```

**跟 AI 说**

```text
看一遍这个项目，照上面的格式写一份 AGENTS.md。写好给我看，我改过再提交。
```

**检验一下：开一个全新的对话，只说要改什么**

```text
把副歌那几句歌词的字再放大一点。
```

规矩管不管用，看它有没有自己先开分支、改完开 PR。没照做，就把那一条写得更具体。

## 让检查自己跑：Actions

每次推送，GitHub 自动替你查一遍。绿勾是通过，红叉是有问题。

**放在 .github/workflows/check.yml**

```text
name: 检查网页
on:
  push:
  workflow_dispatch:
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: 首页在不在
        run: test -f index.html
      - name: 有没有把密钥文件传上来
        run: test ! -f .env
```

**跟 AI 说**

```text
加一个 GitHub Actions 自动检查：每次推送，检查网页要用的文件都在、网页能正常打开，有问题标红提醒我。加好推上去，跑一次给我看结果。
```

**定时干活：把 on 换成这样，每天北京时间早上 9 点跑一次**

```text
on:
  schedule:
    - cron: "0 1 * * *"
  workflow_dispatch:
```

> cron 用的是世界标准时间，比北京时间晚 8 小时，所以 1 点就是北京的 9 点。

## 改造别人的项目：Fork

看中一个项目，差一点合心意，就复制一份，让 AI 改成你的。

|   | 做什么 | 注意 |
|---|---|---|
| 1 | 看许可证 | MIT、Apache、Unlicense 可以放心改；GPL 改了发布要跟着公开；没写的别动 |
| 2 | 点右上角 Fork | 复制到你名下，原来的不受影响 |
| 3 | 跟 AI 说要改成什么样 | 开分支改，改完看过再合 |
| 4 | 说明书里写清楚是从哪改来的 | 留着原作者的名字和许可证 |
| 5 | 原项目更新了，点 Sync fork | 你这份也跟着更新 |
| 6 | 改得好，开 PR 送回去 | 先读对方的 CONTRIBUTING，一次只送一件事，自己先用过 |

想练手，去 firstcontributions/first-contributions：任务只有一个，把自己的名字加进名单。不写代码也能出力：改错别字，补一段中文翻译，写清楚一个 Issue。

## 进阶：用 gh 指挥 GitHub

gh 是 GitHub 官方的命令行工具。AI 替你操作 GitHub，多半用的就是它。装上、登录一次，后面交给 AI。

| 命令 | 是干什么的 |
|---|---|
| `winget install GitHub.cli　/　brew install gh` | Windows / 苹果电脑上安装 |
| `gh auth login` | 登录。选 GitHub.com → HTTPS → 用浏览器登录 |
| `gh repo create 名字 --public --source=. --push` | 把当前文件夹建成公开仓库，直接推上去 |
| `gh repo clone 作者/项目` | 把仓库拿到电脑上 |
| `gh repo fork 作者/项目 --clone` | 复制到自己名下，再拿到电脑上 |
| `gh issue create　/　gh issue list` | 写一条 Issue / 看有哪些 |
| `gh pr create --fill` | 开 PR，标题和说明用提交里写的 |
| `gh pr diff 3` | 看 3 号 PR 改了什么 |
| `gh pr merge 3 --merge --delete-branch` | 合并 3 号 PR，顺手删掉分支 |
| `gh release create v1.0 文件 --notes "说明"` | 发一个正式版，附上文件 |
| `gh run watch` | 盯着自动检查跑完 |
| `gh search repos 关键词 --stars=">1000"` | 在命令行里搜仓库 |
| `gh browse` | 在浏览器里打开当前仓库 |

## 键盘快捷键

先切到英文输入法，光标别停在输入框里。两个字母的，先按一个，松开，再按下一个。

| 按键 | 会怎样 |
|---|---|
| `/` | 跳到顶上的搜索框 |
| `?` | 弹出这一页所有的快捷键 |
| `t` | 按名字找文件 |
| `.` | 打开网页版编辑器（要登录） |
| `g 再按 c` | 回到 Code，仓库首页 |
| `g 再按 i` | 去 Issues |
| `g 再按 p` | 去 Pull requests |
| `g 再按 a` | 去 Actions |
| `g 再按 n` | 去看通知 |
| `c` | 在 Issues 列表里新建一条 |
| `e` | 在文件页直接改这个文件 |
| `y` | 把网址换成永远不会变的那种，发给别人用 |
| `b` | 看这个文件每一行是谁、什么时候改的 |
| `l` | 跳到第几行 |
| `w` | 换一个分支看 |
| `Ctrl + Enter` | 发出评论（苹果是 Command + Enter） |

## 常见报错，对号入座

看到红字先别慌，把整段发给 AI，再对一眼这张表。

| 看到这句 | 是什么意思 | 怎么办 |
|---|---|---|
| `Support for password authentication was removed` | 2021 年起，命令行不能再用密码登录 | 跑一次 gh auth login，或者用 GitHub Desktop |
| `Permission denied (publickey)` | 走的是 SSH，密钥没配好 | 新手改用 HTTPS 的网址 |
| `Updates were rejected … fetch first` | 网上有你电脑里没有的东西 | 先 git pull，再 git push |
| `fatal: not a git repository` | 走错文件夹了 | 进到项目文件夹里再试 |
| `Please tell me who you are` | 还没报名字和邮箱 | 跑那两句 git config |
| `src refspec main does not match any` | 还没提交过，或者分支不叫 main | 先提交一次，再看看分支名 |
| `exceeds GitHub's file size limit of 100.00 MB` | 有个文件超过 100 MB | 拿掉它再提交；大视频放 Release 附件 |
| `CONFLICT (content)` | 两边改了同一行 | 让 AI 把两边讲给你听，你来定 |
| `Repository rule violations … secret` | GitHub 发现你要传密钥，拦住了 | 别点跳过。拿掉密钥，换一把新的 |
| `404（打开自己的网址）` | Pages 没好，或者首页名字不对 | 看「变成网址」那张检查表 |

## 跟 AI 说的话，复制就能用

尖括号里换成你自己的。

### 看懂和挑选

```text
<网址> 这个项目是干什么的？我要准备什么？我的电脑能用吗？用大白话讲，短一点。
```

```text
<网址> 看一遍它的说明书和许可证：我能不能改一改拿去商用？有没有风险？
```

```text
我想要一个能<做什么>的免费工具。给我三个在 GitHub 上搜的英文搜索词，再帮我比一比最靠前的三个项目：多少人收藏、最近有没有更新、能不能随便用。
```

```text
<发布页网址> 这里这么多文件，我是<Windows / 苹果 / 安卓>，该下哪一个？告诉我文件名，再说一句为什么。
```

### 装和用

```text
先看一遍说明书，告诉我它会在我电脑上做什么，我同意了再装：<网址>
```

```text
这个项目没有安装包，照它的说明书帮我跑起来。要装什么先列给我看。
```

```text
<报错整段贴上> 去这个项目的 Issues 里找找，有没有人碰到过，怎么解决的？别人贴的命令先别跑，告诉我它是干什么的。
```

### 放上去和存好

```text
帮我在 GitHub 上建一个公开仓库，名字叫 <名字>，把 <文件夹> 传上去，再打开 GitHub Pages，最后把网址给我。
```

```text
把<哪里>改成<什么样>，然后提交一次，说明写清楚改了什么，推送到 GitHub。
```

```text
算了，还是原来的好。回到上一版，也推上去。
```

```text
以后要是有密钥、密码这类文件，别传上去。帮我加一个 .gitignore，提交并推送。
```

### 让它自己干

```text
GitHub 上有人给这个项目提了个 Issue，你看一下是什么问题。开个分支修好，再开一个 PR，在 PR 里写上：合并以后自动关掉这个 Issue。
```

```text
我想试一个完全不一样的做法，但不想弄乱现在线上的版本。开一个新分支在上面改，改好推上去，再开一个 PR，让我在网页上看看改了什么。
```

```text
我看了，不好看。这个 PR 关掉，分支也删掉，线上的不要动。
```

```text
给这个项目发一个正式版本 v1.0，把 <文件> 附上去，写几句更新说明。写好先给我看。
```

> 说「提交」，别说「存个档」。我试过说存个档，它打了个压缩包。

## 接着学

由易到难，都免费。

| 资料 | 适合什么时候 | 网址 |
|---|---|---|
| GitHub 官方入门：Hello World（中文） | 刚注册，照着走一遍 | `docs.github.com/zh/get-started` |
| GitHub Skills（英文） | 想动手练，在自己的仓库里一步步做 | `learn.github.com/skills` |
| Learn Git Branching（中文） | 想弄懂分支，像闯关一样 | `learngitbranching.js.org` |
| Oh Shit, Git!?!（中文） | 搞砸了，照着救 | `ohshitgit.com/zh` |
| Pro Git（中文，整本书） | 想系统地学 | `git-scm.com/book/zh/v2` |
| Choose a License | 给自己的项目选许可证 | `choosealicense.com` |
| AGENTS.md 官网 | 看别人怎么给 AI 立规矩 | `agents.md` |
| HelloGitHub（中文） | 每个月看看有什么新鲜的 | `hellogithub.com` |

视频里做的东西都公开放着，可以打开看每一次提交、那条 Issue、那几个 PR：github.com/Yari-tuber/first-commit-mv

> 数字和界面会变。这份手册是 2026 年 12 月 22 日核对的；对不上的时候，以 GitHub 页面为准。

---

文字内容用 MIT 许可证，随便拿去用。截图里的项目归各自的作者。
