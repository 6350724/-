# 文字创意

# Text Creativity

## 图文介绍

## Illustrated Tutorial

> 对应软件版本 v9.39.315　·　全彩截图 13 张

> Based on software v9.39.315 · 13 full-color screenshots

「文字创意」是一款可视化文字冒险游戏（AVG）制作工具。你不用写代码，只要把一张张「演出卡」按顺序排好——台词、背景、立绘、音乐、选项、变量、交互点、物品、商店——就能拼出一部能玩的作品，最后导出成电脑版或安卓手机版。

Text Creativity (hereinafter referred to as "this software") is a visual text adventure game (AVG) creation tool designed for individual creators and small teams. Users need not write code; simply arrange performance cards in sequence within the editing interface to combine elements such as dialogue, character illustrations, backgrounds, music, choices, variables, interaction points, items, and stores with rules. This allows for the completion of a playable text adventure game, which can then be exported in one click as a Windows desktop version or an Android mobile version.

### 一个工程就是一个文件夹

### A Project Is a Single Folder

软件用「工程」来管理作品。一个工程对应磁盘上的一个文件夹，里面装着剧本数据（project.json）、按类型分好的素材（assets）、封面与图标（cover）。所以：

The software organizes your work as a "project". One project maps to one folder on disk, containing the script data (project.json), typed assets (assets), and cover and icons (cover). This means:

- 整个文件夹拷走就能换电脑继续做，不会丢素材；
- 图片、音频、视频不会被塞进数据文件里，工程再大也不会因为软件升级而损坏；
- 备份就是复制文件夹，没有第二套操作。

- Copy the whole folder to another computer and keep working — no assets are lost;
- Images, audio and video are never packed into the data file, so even a large project is not corrupted by software upgrades;
- To back up, just copy the folder — there is no separate backup step.

### 你能做出什么

### What You Can Make

| 导出方式 | 得到什么 | 适合 |
| --- | --- | --- |
| 电脑版 | 免安装的 Windows 桌面游戏（素材放在旁边的资源目录） | 发给朋友直接双击玩、投稿、展会演示 |
| 安卓版 | 一个 .apk 安装包（素材内嵌进包里） | 手机试玩、上架分发 |
| 网页可玩包 | 能在浏览器里打开的可玩包 | 体积很大、超过安卓 4GB 上限时的出路 |

| Export | What you get | Best for |
| --- | --- | --- |
| Desktop | A portable Windows desktop game (assets sit in the resource folder beside it) | Sending to friends to double-click and play, submissions, convention demos |
| Android | An .apk installer (assets embedded in the package) | Mobile playtesting and distribution |
| Web build | A playable build that opens in the browser | The fallback when the project is too large for the Android 4GB limit |

| 页面 | 管什么 |
| --- | --- |
| 剧情 | 章节、场景、演出卡的排序与编辑，用得最多的一页 |
| 角色 | 登场人物：显示名、名字颜色、立绘与表情 |
| 变量 | 全局数值（金币、好感……）与它们在哪被改过、判过 |
| 素材 | 全部图片、音频、视频的总库，按类型分类、按素材库分组 |
| 物品 | 物品定义，以及合成配方 |
| 交互 | 交互专用图片库，以及「这一场的交互」列表 |
| 界面 | 对话框、选项卡、标题卡、物品栏、图鉴、商店的外观 |
| 版本 | 历史留档列表，可以回退 |
| 设置 | 作品名、作者、起始场景、画布分辨率、打字速度 |
| 菜单 | 游戏启动后第一屏：标题、按钮文字、菜单音乐 |
| 接口 | 插件（mod）目录，给愿意写脚本的人扩展用，新手可以先不管 |

| Page | What it manages |
| --- | --- |
| Story | Ordering and editing chapters, scenes and performance cards; the most-used page |
| Characters | Cast: display name, name color, sprites and expressions |
| Variables | Global values (coins, affection…) and where they are modified or checked |
| Assets | Central library of all images, audio and video, grouped by type and asset folder |
| Items | Item definitions and crafting recipes |
| Hotspots | Interaction-only image library and the list of hotspots for this scene |
| Interface | Appearance of dialog boxes, choice cards, title cards, inventory, gallery and shops |
| Versions | Snapshot history list with rollback |
| Settings | Project name, author, start scene, canvas resolution, typewriter speed |
| Menu | First screen on launch: title, button labels, menu music |
| Plugins | Plugin (mod) directory for script-based extensions; beginners can ignore it |

### 新建工程

### Creating a New Project

1. 点顶栏的「新建项目」，弹出「先给游戏取个名字」窗口。
2. 填「游戏名」。这个名字会同时成为游戏窗口标题和工程文件夹名，尽量用中文或英文，别带 \ / : * ? 之类符号。
3. 选「画布分辨率」。默认 1280 × 720（16:9），横屏故事用它就对了；想做竖屏或 4:3 再下拉换。这个选项以后在「设置 → 画面」里还能改。
4. 确认「工作区」目录（默认是文档目录），要换位置点右边的「更改」。
5. 看一眼下方的「项目路径」，确认无误后点「创建项目」。

1. Click **New Project** in the top bar; the "Name your game first" window pops up.
2. Enter the **game name**. It becomes both the window title and the project folder name. Use Chinese or English; avoid symbols such as \ / : * ?.
3. Choose the **canvas resolution**. Default is 1280 × 720 (16:9), the right pick for landscape stories; switch to portrait or 4:3 from the dropdown if needed. You can change it later under **Settings → Display**.
4. Confirm the **workspace** folder (defaults to Documents); click **Change** on the right to move it.
5. Check the **project path** below, then click **Create Project** when it looks right.

![image01.png](images/image01.png)

*图 1　新建工程窗口：游戏名、画布分辨率、工作区、项目路径，四项确认完就点「创建项目」*

*Fig. 1 New Project window: game name, canvas resolution, workspace and project path — click Create Project once all four are confirmed.*

创建完成后，你会看到一张空剧本：一个章节、一个场景、零张卡。别急，先花两分钟认识界面。

Once created, you get an empty script: one chapter, one scene, zero cards. Take two minutes to get familiar with the interface before rushing in.

### 打开已有的工程

### Opening an Existing Project

点「打开项目」，选中工程文件夹即可。软件在打开时只登记素材路径、不逐张读图，所以十几 GB 的工程也是几秒打开；代价是第一次看到某张缩略图时会稍微等一下。

Click **Open Project** and select the project folder. On open the software only registers asset paths and does not read every image, so a project of ten-plus GBs still opens in seconds; the trade-off is a brief wait the first time a thumbnail is rendered.

### 保存、自动保存与留档

### Saving, Auto-save and Snapshots

- 「保存项目」把当前章节、场景、卡片、变量、物品、界面设置全部写回工程文件；修改时软件也会自动保存，状态栏有提示。
- 新建场景、批量录入台词、导出之前，软件会自动留一份「版本留档」。想手动留一份，去「版本」页点「立即留档」。
- 改坏了不要慌：进「版本」页，找到时间点，点回退。这是新手最该先学会的一招。

- **Save Project** writes the current chapters, scenes, cards, variables, items and interface settings back to the project file. The software also saves automatically as you edit, with a status-bar hint.
- Before you create a scene, bulk-enter dialogue or export, the software automatically keeps a **version snapshot**. To save one manually, go to the **Versions** page and click **Snapshot Now**.
- Broke something? Don't panic: open the **Versions** page, find the timestamp and roll back. This is the first skill beginners should learn.

## 主界面导览

## Main Interface Tour

图 2 是软件的主界面，也是使用中最常停留的一屏。把这张图上的六个位置记住，后面所有操作都是在这些位置上发生。

Figure 2 shows the main interface, the screen you will stay on most often. Memorize the six areas marked here — every later operation happens in one of them.

![image02.png](images/image02.png)

*图 2　主界面（剧情页）：① 顶栏　② 左导航　③ 章节栏　④ 场景条　⑤ 卡片区　⑥ 右侧预览与场景关系*

*Fig. 2 Main interface (Story page): ① top bar ② left navigation ③ chapter bar ④ scene strip ⑤ card area ⑥ preview and scene relations on the right*

### 顶栏九个按钮

### The Nine Top-bar Buttons

| 按钮 | 作用 |
| --- | --- |
| ☀ 主题 / EN | 切换深色与浅色配色；切换界面中英文 |
| 新建项目 | 创建一个全新工程 |
| 打开项目 | 从磁盘打开已有工程文件夹 |
| 保存项目 | 把当前编辑内容写回工程 |
| 导入素材 | 批量导入图片、音频、视频 |
| 批量录入台词 | 把整段剧本粘贴进来，自动拆成台词卡 |
| 导出游戏 ▾ | 导出面板：电脑版 / 安卓版 / 网页可玩包 |
| 运行 ▾ | 以玩家视角启动试玩；下拉可选「先显示菜单」或「直接进当前场景」 |

| Button | Function |
| --- | --- |
| ☀ Theme / EN | Toggle dark/light theme; switch interface language between Chinese and English |
| New Project | Create a brand-new project |
| Open Project | Open an existing project folder from disk |
| Save Project | Write current edits back to the project |
| Import Assets | Batch-import images, audio and video |
| Bulk Dialogue | Paste a whole script and split it into dialogue cards automatically |
| Export Game ▾ | Export panel: desktop / Android / web build |
| Run ▾ | Start a playtest from the player's view; dropdown chooses "show menu first" or "enter current scene directly" |

### 剧情页的四层结构

### The Four Layers of the Story Page

剧情页从上到下是四层，写剧本时眼睛基本只在这四层之间移动：

The Story page has four layers from top to bottom; while writing, your eyes mostly move between them:

1. 章节栏：左边下拉切章节，右边「+ 章节」「− 章节」和上下箭头调整章节顺序。
2. 场景条：横排的场景缩略图，点一下切换当前编辑的场景；末端的「+ 新建场景」新增一个。缩略图上的画来自该场景第一张场景卡。
3. 卡片区：当前场景的演出卡，从上到下就是播放顺序。每张卡左边是折叠箭头和 ↑↓ 移动，右边是 ✕ 删除。
4. 添加演出条：最底下一排按钮，点哪个就在「当前选中的卡」后面插一张那种卡。

1. **Chapter bar**: switch chapters from the dropdown on the left; use "+ Chapter" / "− Chapter" and the up/down arrows on the right to reorder chapters.
2. **Scene strip**: thumbnails laid out horizontally; click one to switch the scene you are editing. "+ New Scene" at the end adds one. The thumbnail image comes from the first background card of that scene.
3. **Card area**: the performance cards of the current scene, played top to bottom in this order. Each card has a collapse arrow and ↑↓ move buttons on the left, and ✕ delete on the right.
4. **Add-card bar**: the bottom row of buttons; clicking one inserts that card type right after the currently selected card.

### 卡片的四个基本动作

### Four Basic Card Actions

- 选中：点卡片空白处，卡片高亮，展开它自己的字段。
- 折叠：点左上角箭头。写完的句子折起来，一屏能看十几张卡。
- 移动：点右上 ↑ ↓ 微调；按住卡片拖到别处也可以。
- 删除：点右上 ✕。删错了去「版本」页回退。

- **Select**: click a card's empty area; it highlights and expands its own fields.
- **Collapse**: click the top-left arrow. Finished lines fold up so a screen can show a dozen cards.
- **Move**: use ↑ ↓ at the top-right for fine adjustment; you can also drag the card elsewhere.
- **Delete**: click ✕ at the top-right. If you delete by mistake, roll back on the Versions page.

### 右侧面板别忽略

### Don't Miss the Right Panel

右上「预览」会实时播放当前场景，「场景关系」列出本场出场角色、用到哪些素材、以及「本场景的去向」——哪张选项去了哪个场景，一眼能看出有没有断链。下方状态栏会写「结构完整，可以导出」或提示有问题，这句话比什么都直接。

The **Preview** at the top-right plays the current scene live. **Scene Relations** lists the characters on stage, the assets used, and "this scene's destinations" — which choice leads to which scene — so broken links are obvious at a glance. The status bar below states "Structure complete, ready to export" or flags a problem; this message is the most direct signal you have.

顺序很关键：先把图、音乐、视频都放进素材库，写剧本时才能在下拉框里选到它们。

Order matters: add images, music and video to the asset library first, so they are selectable in the dropdowns while writing.

![image03.png](images/image03.png)

*图 3　素材页：顶部分类与排序，中间是素材格子，每格右下有「记入图鉴」开关*

*Fig. 3 Assets page: categories and sorting at the top, asset tiles in the middle, each with an "Add to gallery" switch at its bottom-right*

### 两种导入方式

### Two Ways to Import

- 点顶栏「导入素材」，一次选中多个文件；
- 或者直接把文件拖进素材页中间的虚线框，支持批量拖入。

- Click **Import Assets** in the top bar and select multiple files at once;
- Or drag files straight into the dashed area in the middle of the Assets page; batch drag-and-drop is supported.

支持的格式：图片 PNG / JPG / JPEG / WebP；音频 MP3 / OGG / WAV；视频 MP4 / WEBM / OGG / OGV / MOV / MKV / AVI。软件会按内容判断类型，扩展名不规范也基本能认对。

Supported formats: images PNG / JPG / JPEG / WebP; audio MP3 / OGG / WAV; video MP4 / WEBM / OGG / OGV / MOV / MKV / AVI. The software judges type by content, so even nonstandard extensions are usually recognized correctly.

### 分类、素材库与排序

### Categories, Asset Folders and Sorting

- 顶部分类：全部、场景、立绘、物品、音乐、音效、语音、视频、界面。点一下只看这一类。
- 「+ 素材库」是自建文件夹，用来把同类素材分组，比如「第一章背景」「小南立绘」。图鉴的分组也取自素材库名，所以命名规范等于顺便把图鉴分好类。
- 「按名称」按钮切换排序方式（名称 / 导入时间）。素材多的时候，命名带前缀最省事：bg_教室、chara_小南、item_钥匙。

- Top categories: All, Backgrounds, Sprites, Items, Music, SFX, Voice, Video, UI. Click one to show only that type.
- **+ Asset Folder** creates a custom folder for grouping similar assets, e.g. "Chapter 1 Backgrounds" or "Xiaonan Sprites". Gallery groups also take their names from these folders, so a clear naming scheme organizes your gallery at the same time.
- The **By Name** button toggles sorting (name / import time). With many assets, prefixes save the most effort: bg_classroom, chara_xiaonan, item_key.

### 记入图鉴

### Adding to the Gallery

每个素材格子右下角有个「记入图鉴」开关。只有打开它的素材才会出现在玩家看到的图鉴里。想让玩家收集全部背景，就在素材页全选后统一勾选。

Each asset tile has an **Add to gallery** switch at its bottom-right. Only assets with it on appear in the player-facing gallery. If you want players to collect every background, select all on the Assets page and tick the switches together.

### 三层结构

### The Three-Layer Structure

章节 → 场景 → 演出卡。章节是第一层（幕、大段落），场景是实际演出的单位（一个地点、一段时间），演出卡是最小执行单元。运行的时候，卡片严格按从上到下的顺序执行。

Chapter → Scene → Performance Card. A chapter is the first layer (an act, a big segment); a scene is the actual unit of performance (a place, a stretch of time); a card is the smallest execution unit. At runtime, cards execute strictly in top-to-bottom order.

![image04.png](images/image04.png)

*图 4　剧情页卡片区局部：顶部是章节栏与场景条，中间是卡片区（场景卡 / 台词卡展开的样子），底部是添加演出条*

*Fig. 4 Close-up of the Story page card area: chapter bar and scene strip at top, card area in the middle (background card / expanded dialogue card), add-card bar at the bottom*

### 二十二种演出卡

### The Twenty-Two Performance Cards

添加演出条上一共 22 个按钮，可以按用途分三组来记：

The add-card bar has 22 buttons in total; group them by purpose:

| 组别 | 卡片 | 用途 |
| --- | --- | --- |
| 画面类 | 场景、立绘、视频、窗口、交互窗口、章节标题、效果 | 改变玩家看到的东西：换背景、让人物出现、播视频、弹窗、放大缩小震屏 |
| 台词类 | 台词、气泡台词 | 说一句话。台词走底部对话框，气泡台词在画面某处弹气泡 |
| 声音类 | 音乐、音效、关闭 | 换 BGM、播一次音效、关掉正在播的声音 |
| 玩法类 | 选项、交互、物品、商店 | 让玩家做选择、点画面、拿东西、买卖 |
| 逻辑类 | 功能、变量、条件跳转、跳转场景、结局、中断 | 不产生画面，只改数值、改走向、收尾 |

| Group | Cards | Purpose |
| --- | --- | --- |
| Visual | Background, Sprite, Video, Window, Interaction Window, Chapter Title, Effect | Change what the player sees: swap background, bring characters on stage, play video, pop windows, zoom and shake |
| Dialogue | Dialogue, Bubble Dialogue | Say a line. Dialogue goes through the bottom dialog box; bubble dialogue pops a bubble somewhere on screen |
| Audio | Music, SFX, Close | Switch BGM, play an SFX once, stop the currently playing sound |
| Gameplay | Choice, Hotspot, Item, Shop | Let players choose, click the screen, take items, buy and sell |
| Logic | Function, Variable, Conditional Jump, Scene Jump, Ending, Interrupt | No visuals; only change values, redirect the flow, or wrap up |

### 台词卡：逐项看懂

### The Dialogue Card, Field by Field

台词卡是写得最多的一张卡。字段从上到下：

The dialogue card is the one you write with most. Its fields from top to bottom:

| 字段 | 怎么用 |
| --- | --- |
| 说话人 | 从角色列表里选，选中后对话框上方显示角色名；留空就是旁白 |
| 台词正文 | 这一句要说的话。长段落分行写，运行时按段依次显示 |
| 立绘 / 位置 / 远近 / 缩放 | 这句话出现时人物怎么站：舞台立绘还是只露对白头像，左中右、近中远、大小与偏移 |
| 配音 / 音效 | 选已有音频、用内置拟声，或不要声音；音效可以叠一次环境声 |
| 这一句样式 | 字体、字号、字重、行距、字距、颜色、不透明度。留空就用「界面」页的默认值 |
| 变量附赠 | 这句话出现时顺带加/减一个变量，比如说到某句好感 +1 |

| Field | How to use |
| --- | --- |
| Speaker | Pick from the character list; the name shows above the dialog box. Leave empty for narration |
| Line | The line to say. Write long passages in separate paragraphs; they display in order at runtime |
| Sprite / Position / Depth / Scale | How the character stands for this line: stage sprite or dialogue avatar only; left/center/right, near/mid/far, size and offset |
| Voiceover / SFX | Pick existing audio, use a built-in sound cue, or stay silent; one ambient SFX can be layered |
| Line Style | Font, size, weight, line spacing, letter spacing, color, opacity. Empty uses the Interface page defaults |
| Variable Bonus | Add or subtract a variable when this line appears, e.g. affection +1 at a certain line |

一句写完，按「+ 添加台词」继续下一句。连续台词超过六句，建议中间插一次画面变化（换立绘表情、换背景），玩家的眼睛会累。

Finish a line and click **+ Add Line** for the next. After more than six consecutive lines, insert a visual change (switch sprite expression or background) — players' eyes get tired otherwise.

### 场景卡：五种显示方式

### The Background Card: Five Display Modes

场景卡就是换背景。图 2 里那张场景卡上有「覆盖 / 包含 / 按宽 / 按高 / 拉伸 / 原图」这几个按钮，区别只有一个：图片和画布不是一个比例时，怎么补：

A background card swaps the backdrop. The background card in Fig. 2 has "Cover / Contain / Fit Width / Fit Height / Stretch / Original" buttons. They differ in only one respect: how to fill when the image and canvas are not the same ratio:

- 覆盖：铺满画布，超出的部分裁掉。绝大多数情况选它，画面不留黑边。
- 包含：整张图完整放进来，四周可能留边。
- 按宽 / 按高：只按一个方向对齐，另一个方向留白。
- 拉伸：强行拉满，比例会变形。
- 原图：按 1:1 原始像素放，适合像素画或 UI 图。

- **Cover**: fill the canvas, crop the overflow. Choose this in most cases; no black bars remain.
- **Contain**: fit the whole image; bars may remain around the edges.
- **Fit Width / Fit Height**: align on one axis only; the other axis leaves empty space.
- **Stretch**: force-fill; the aspect ratio distorts.
- **Original**: place at 1:1 original pixels; suits pixel art and UI images.

下面还有过渡效果（直接切换 / 交叉淡化）和时长，450 毫秒左右最像幻灯片的换场。

Below are the transition effect (cut / cross-fade) and its duration; around 450 ms feels like a slide-change.

### 选项卡：分支从这里开始

### The Choice Card: Where Branches Begin

选项卡弹出若干按钮，玩家点之前剧本会停住。每个选项可以设四件事：

A choice card pops up several buttons; the script pauses until the player picks one. Each option has four settings:

1. 文字：按钮上写什么，尽量控制在八个字以内。
2. 跳转目标：本场景的某张卡、其它场景、其它章节开头，或者「打开商店」这类特殊目标。
3. 变量效果：选了它加减什么变量，比如加 好感_小南 +1。
4. 显示条件：变量不满足时这个选项变灰不可点，并给出提示——用来做「好感不够就选不了」。

1. **Label**: the button text; keep it within eight characters if possible.
2. **Destination**: a card in this scene, another scene, the start of another chapter, or a special target such as "open shop".
3. **Variable effect**: which variable to add/subtract when chosen, e.g. Affection_Xiaonan +1.
4. **Show condition**: when the variable fails, the option greys out and is unclickable, with a hint — for "not selectable when affection is too low".

### 收尾三件套：跳转、条件跳转、结局

### The Closing Trio: Jump, Conditional Jump, Ending

- 跳转场景：换到另一个场景，可以指定目标卡片、是否保留当前音乐。
- 条件跳转：按变量判断走 A 还是 B，可以叠成判断链。大于、小于、等于、大于等于、小于等于、不等于六种比较。
- 结局：一条线的终点，可以写结局名、放结局画面、选择是否回菜单。通关记录会写进存档与图鉴。

- **Scene Jump**: switch to another scene; you can specify the target card and whether to keep the current music.
- **Conditional Jump**: follow A or B based on a variable; conditions can chain into a decision chain. Six comparisons: >, <, =, ≥, ≤, ≠.
- **Ending**: the end of a route; set an ending name, ending image, and whether to return to the menu. Completion records are written to saves and the gallery.

## 角色与立绘

## Characters & Sprites

![image05.png](images/image05.png)

*图 5　角色页：每个角色一张卡，显示名、名字颜色、立绘与表情都绑在这里*

*Fig. 5 Characters page: one card per character; display name, name color, sprites and expressions are bound here*

角色页登记的是「谁在说话」。每个角色包含：显示名、内部标识、头像、默认立绘、名字颜色、是否在对话框显示名字。

The Characters page registers "who is speaking". Each character has: display name, internal ID, avatar, default sprite, name color, and whether the name shows in the dialog box.

- 显示名是玩家看到的；内部标识是卡片里记的东西。以后改显示名不会弄坏已有台词——这是把名字和标识分开的原因。
- 一个角色可以绑多张立绘当不同表情。台词卡的「立绘」字段里选具体表情；不选就用这里的默认立绘。
- 立绘建议用透明底 PNG，人物高度约占画面七成，底部留一点空白，运行时看起来才不像是被裁掉的。
- 名字颜色决定对话框上方名字标签的颜色。两个角色对戏时，颜色分开，玩家一眼知道谁在说。

- The **display name** is what players see; the **internal ID** is what cards record. Renaming later won't break existing lines — that's why name and ID are kept separate.
- A character can bind several sprites as different expressions. Pick the specific expression in the dialogue card's Sprite field; otherwise this default sprite is used.
- Sprites should be transparent-background PNGs; the character should take about 70% of the image height with a little empty space at the bottom, so it doesn't look cropped at runtime.
- The name color sets the label above the dialog box. When two characters trade lines, separate colors let players tell who is speaking at a glance.

## 变量：让选择有后果

## Variables: Making Choices Matter

![image06.png](images/image06.png)

*图 6　变量页：每个变量一张卡，下面按章节列出「在哪里被改过、判断过」*

*Fig. 6 Variables page: one card per variable, listing by chapter where it was modified or checked*

### 建一个变量

### Creating a Variable

在「变量」页点「新建变量」，填变量名、初始值、说明。「合并到」决定它显示在哪里：单独显示为画面左上角的小牌，或合并进「状态」这个整合 UI 里。勾「显示名称」玩家才看得见。

On the Variables page click **New Variable** and fill in the name, initial value and description. **Merge into** decides where it shows: as a small badge at the top-left of the screen, or merged into the consolidated "Status" UI. Tick **Show name** for players to see it.

### 它在哪里被改过，一眼能查

### See Where It Was Changed at a Glance

每个变量卡下面会自动列出使用位置，并按章节分组，例如「第一章 · 雨夜　1 处」，点标题能展开/折叠。右边还有「去看」直接跳到那张卡。页面右上「全部收起」一次收完——几十个变量的大工程，这个功能能省很多时间。

Each variable card automatically lists usage locations, grouped by chapter, e.g. "Chapter 1 · Rainy Night · 1 place". Click a heading to expand/collapse. **Go to** on the right jumps straight to that card. **Collapse all** at the top-right closes them at once — in a big project with dozens of variables, this saves a lot of time.

### 怎么加、怎么减、怎么判

### How to Add, Subtract and Check

- 加：变量卡、台词卡的变量附赠、选项效果、交互动作，四个地方都能改。
- 减：同样四个地方，但受下限保护——减到下限就停住并提示，不会出现负数。
- 判：条件跳转卡、选项显示条件、交互点的可点条件，读的都是同一份数值。

- **Add**: four places can change it — variable card, dialogue card's variable bonus, choice effect, interaction action.
- **Subtract**: same four places, but protected by a floor — it stops at the floor with a hint and never goes negative.
- **Check**: conditional jump cards, choice show conditions and hotspot click conditions all read the same value.

### 命名建议

### Naming Suggestions

- 按用途加前缀：好感_、金币、进度_、标记_。
- 一个含义只用一个变量，不要「好感」和「好感度」并存。
- 变量名定下来就别轻易改：旧卡片里记的是名字，改了会丢失引用。

- Prefix by purpose: Affection_, Coins, Progress_, Flag_.
- One meaning gets one variable; don't keep both "Affection" and "Affection Score".
- Once named, don't rename lightly: old cards record the name; renaming loses references.

## 物品与商店

## Items & Shops

![image07.png](images/image07.png)

*图 7　物品页：左侧是物品定义，右侧是物品栏预览与排序方式*

*Fig. 7 Items page: item definitions on the left, inventory preview and sorting on the right*

### 新建物品

### Creating an Item

填物品名、图标、描述。图标建议用正方形 PNG，运行时按等比完整显示，不会被裁切。

Fill in the item name, icon and description. The icon should be a square PNG; it displays fully and proportionally at runtime without cropping.

### 物品栏长什么样

### What the Inventory Looks Like

玩家点左下角「物品」按钮打开物品栏：格子按名称排序，每页 15 个，超出自动分页。鼠标悬停显示名称与描述，点开看大图。

Players open the inventory via the **Items** button at the bottom-left: tiles sort by name, 15 per page with automatic pagination. Hover shows name and description; click to view a large image.

### 三种发放方式

### Three Ways to Grant Items

- 物品卡：直接给或收回。勾「显示物品按钮」后，玩家才能随时打开物品栏；没选具体物品时，这张卡只负责让按钮出现，不发放任何东西、也不弹提示——这是有意设计的用法。
- 交互点动作：点画面某处拿到物品。
- 商店购买 / 合成：花钱买，或用材料合成。

- **Item card**: grant or take back directly. With **Show Items Button** ticked, players can open the inventory anytime. With no specific item selected, the card only reveals the button — it grants nothing and shows no prompt; this is an intentional use.
- **Hotspot action**: obtain an item by clicking a spot on the screen.
- **Shop purchase / Craft**: buy with money, or craft from materials.

### 商店卡

### The Shop Card

商店卡在运行时弹出一个货架面板，玩家可以买也可以卖。货品在卡片里逐条添加，每条设：物品、单价、初始库存、库存上限。

At runtime the shop card pops up a shelf panel where players can buy and sell. Add goods one by one on the card; each entry sets: item, unit price, initial stock, stock cap.

- 库存为 0 时货架变灰显示「售罄」，点了没反应。
- 库存上限用来堵住「反复买卖无限刷」的漏洞。
- 买和扣的是同一个变量（默认叫「金币」），可以在商店卡里改成别的变量名。
- 关闭商店后回到打开前的位置，不会打断当前演出。

- At stock 0 the shelf greys out showing "Sold out" and clicking does nothing.
- The stock cap closes the loophole of infinite farming through repeated buying and selling.
- Buying and spending use the same variable (default "Coins"); you can rename it on the shop card.
- Closing the shop returns to where it was opened, without interrupting the current performance.

## 交互点：让画面能点

## Interactive Hotspots

到目前为止，玩家只能往下读。想让玩家真的去「点画面某处」——摸抽屉、敲门、翻书包——就靠交互点。交互点的本质是「一块透明的可点区域」，贴上交互图片只是方便你对位。

So far players can only read onward. To let them actually "click somewhere on screen" — touch a drawer, knock a door, flip a backpack — you need hotspots. A hotspot is essentially "a transparent clickable area"; the interaction image is only there to help you align it.

![image08.png](images/image08.png)

*图 8　交互页：左边是交互专用图片库，右边是「这一场的交互」，点「给这一场加交互」直接在剧本里插卡*

*Fig. 8 Interaction page: interaction-only image library on the left, "hotspots for this scene" on the right; "add hotspot to this scene" inserts a card straight into the script*

### 交互图片是独立的一库

### Interaction Images Are a Separate Library

交互页的图片专门给热区用，不会出现在素材页的常规分类里，避免和背景、立绘混在一起。可以直接拖图片进左边那一栏导入，也能建文件夹、按名称排序、改名。

Images on the Interaction page are dedicated to hotspots and do not appear in the regular Assets categories, keeping them separate from backgrounds and sprites. Drag images into the left column to import; you can also create folders, sort by name and rename.

### 做一个交互点

### Making a Hotspot

1. 进到要加交互的场景，在底部添加演出条点「交互」；或直接在交互页点「给这一场加交互」。
2. 在卡片里选一张交互图片，它会以半透明显示在画面上。
3. 拖动图片调位置，拖角点调大小。要做不规则热区，打开「自由绘制范围」，在画面上逐点画出多边形。
4. 设置点击后的动作：跳转、给物品、改变量、开商店、弹交互窗口、播音效……可以一次挂多个动作。
5. 点「运行」实测热区位置对不对，不对再回来微调。

1. Go to the scene that needs the hotspot, click **Interaction** in the bottom add-card bar; or click **Add Hotspot to This Scene** on the Interaction page.
2. Pick an interaction image on the card; it appears semi-transparent on screen.
3. Drag the image to position it; drag a corner handle to resize. For an irregular hotspot, turn on **Free-draw Range** and trace the polygon point by point on screen.
4. Set the click actions: jump, grant item, change variable, open shop, pop interaction window, play SFX… several actions can be attached at once.
5. Click **Run** to test whether the hotspot lands correctly; come back and fine-tune if not.

### 三个常见毛病

### Three Common Issues

- 点了没反应：动作列表是空的，或者目标卡片被删了。
- 热区被挡住：交互卡排在了立绘卡前面，把它拖到后面。
- 位置对不上：编辑器预览的比例和运行窗口不一致，用同一个画布分辨率校对。

- **No response on click**: the action list is empty, or the target card was deleted.
- **Hotspot blocked**: the interaction card sits before the sprite card; drag it later in the order.
- **Position mismatch**: the editor preview ratio and the run window differ; check against the same canvas resolution.

## 菜单页：玩家的第一屏

## Menu Page: The Player's First Screen

![image09.png](images/image09.png)

*图 9　菜单页：左边全是表单，右边是实时预览，改哪个都能立刻看到*

*Fig. 9 Menu page: forms on the left, live preview on the right; every change shows immediately*

### 先决定「打开游戏后是什么」

### Decide "What Happens on Launch"

最上面的「打开游戏时」有两个选择：先显示菜单 或 直接进游戏。做完整作品选前者，做片段测试选后者。

The topmost **On launch** setting has two choices: show the menu first, or enter the game directly. Pick the former for a full work, the latter for a fragment test.

### 左边三块表单

### The Three Form Panels on the Left

- 画面：菜单背景图、菜单音乐、音量、底色与不透明度、压暗画面。压暗能把背景图压下去，让标题和按钮浮起来。
- 标题：标题文字（留空就不显示）、字号、颜色。
- 菜单面板：横向/纵向位置、面板宽度、圆角、底色、不透明度、边框颜色、线型（实线/虚线/点线/双线）、粗细。想做成「一窄条靠右」就调横向位置与宽度。

- **Visuals**: menu background image, menu music, volume, base color and opacity, background dimming. Dimming pushes the background down so the title and buttons float above it.
- **Title**: title text (empty = hidden), font size, color.
- **Menu panel**: horizontal/vertical position, panel width, corner radius, base color, opacity, border color, line style (solid/dashed/dotted/double), thickness. For a narrow strip on the right, adjust the horizontal position and width.

### 菜单项与菜单文字

### Menu Items and Menu Labels

「菜单项」管按钮本身的样子：文字颜色、选中颜色、大小、间距、圆角、按钮底图。

**Menu Item** controls the button itself: text color, selected color, size, spacing, corner radius, button background image.

「菜单文字」管有哪几个按钮、叫什么：开始、继续、图鉴、读档、设置、结束，每项前面的圆钮是开关，决定它显不显示；右边的 ↑ ↓ 调顺序；输入框改文字。所以想让玩家只能「开始 / 图鉴」，把其它四项关掉就行。

**Menu Labels** controls which buttons exist and their names: Start, Continue, Gallery, Load, Settings, End. The circle switch in front of each item toggles visibility; ↑ ↓ on the right reorder; the input box edits the text. To leave players only "Start / Gallery", turn off the other four.

注意：「继续」和「读档」要有存档才点得动，没有存档时自动变灰；「设置」打开的是游戏里那个设置面板。这些是刻意设计，不是坏了。

Note: **Continue** and **Load** are clickable only with a save; they grey out automatically without one. **Settings** opens the in-game settings panel. These are deliberate designs, not bugs.

## 界面外观：一次改好所有卡

## Interface Appearance: Style Every Card at Once

![image10.png](images/image10.png)

*图 10　界面页：顶上一排是整体配色预设，下面按卡片类型分组，逐项调对话框、选项卡、标题卡的外观*

*Fig. 10 Interface page: global color presets along the top, then groups by card type for dialog box, choice card and title card appearance*

### 先选一套配色

### Pick a Color Scheme First

最上面五个预设：琥珀夜色、靛蓝夜色、咖啡旧纸、墨绿苔色、机械军工。点一下整套外观就换过去，做风格判断最快。不满意就自己往下调，右上「恢复默认外观」一键还原。

The five presets at the top: Amber Night, Indigo Night, Coffee Paper, Moss Green, Military. One click swaps the whole look — the fastest way to judge a style. If none fits, adjust below; **Restore Default Appearance** at the top-right resets everything in one click.

### 按卡片类型分组调

### Adjust by Card Type

每一组只管一种卡，改完右侧预览立刻变。以台词卡为例：对话框底色、圆角、边框颜色/线型/粗细，正文颜色、名字颜色，再往下可以上传对话框边框图、对话框底图、名字牌——想要木框、羊皮纸这类质感，就靠这三张图。

Each group handles one card type; the preview on the right updates immediately. Take the dialogue card: dialog box base color, radius, border color/style/weight, body text color, name color; further down you can upload a dialog border image, dialog background image and name plate — wood frames, parchment and similar textures come from these three images.

优先级要记住：卡片自己设过颜色或字号，以卡片为准；卡片里留空，才用界面页这里的值。所以「改了这里却没变化」，先去那张卡里看看是不是覆盖了。

Remember the priority: if a card set its own color or size, the card wins; empty fields fall back to the Interface page. So if "changing here has no effect", check whether that card overrides it.

### 几个最值得先调的地方

### What to Tune First

- 对话框：圆角大一点、透明度低一点，长台词在 720p 下读起来更舒服。
- 选项按钮：宽度模式、间距、可用与不可用的配色。不可用态要够明显，玩家才知道为什么点不动。
- 物品栏与图鉴：格子大小、列数、锁定位样式。
- 全局：点击音效、过渡时长、自动播放的默认状态。

- **Dialog box**: larger radius, lower opacity; long lines read more comfortably at 720p.
- **Choice buttons**: width mode, spacing, enabled/disabled colors. The disabled state must be clear, so players know why it is unclickable.
- **Inventory & gallery**: tile size, column count, locked-slot style.
- **Global**: click SFX, transition duration, default autoplay state.

### 三个「一改就好看」的数值

### Three Numbers That Instantly Improve the Look

不用配色天赋，先调这三组，画面立刻不像默认模板：

No design talent needed; tune these three first and the look stops feeling like the default template:

| 位置 | 建议值 | 为什么 |
| --- | --- | --- |
| 对话框 圆角 / 不透明度 | 圆角 12–16px，不透明度 70–80% | 太方像表格，太透会看不清字 |
| 对话框 正文 字号 / 行距 | 720p 下 20–22 号、行距 1.8–1.9 | 一行不超过两行半，读起来不累 |
| 选项卡 按钮 间距 / 圆角 | 间距 8–12px，圆角 6–10px | 按钮之间留缝，手指和鼠标都不易点错 |

| Location | Suggested | Why |
| --- | --- | --- |
| Dialog box radius / opacity | Radius 12–16px, opacity 70–80% | Too square looks like a table; too transparent makes text hard to read |
| Body font size / line height | 20–22 pt at 720p, line height 1.8–1.9 | No more than two-and-a-half lines per row; easier to read |
| Choice button spacing / radius | Spacing 8–12px, radius 6–10px | Gaps between buttons reduce mis-clicks by finger and mouse |

## 试玩：把作品跑起来

## Playtest: Running Your Work

顶栏「运行」会在一个独立窗口里启动作品。这个窗口和最终导出的成品表现一致，所见即所得，所以每次改完都值得跑一遍。

**Run** in the top bar launches the work in a separate window. This window matches the final exported build — what you see is what you get — so it's worth running after every change.

![image11.png](images/image11.png)

*图 11　运行窗口的第一屏：菜单页。这里是「先显示菜单」的样子，按钮来自菜单页的设置*

*Fig. 11 First screen of the run window: the Menu page. This is the "show menu first" look; buttons come from the Menu page settings*

### 控制条

### The Control Bar

画面底部一排按钮，从左到右：A 自动（自动推进台词，再点取消）、▶ 快进（快速跳过文本，遇到选项自动停）、S 存档、L 读档、C 历史（看已经播过的台词）、⚙ 设置、↻ 重来。左下角「物品」按钮只在剧本让它出现时才可用。

The bottom row of buttons, left to right: A Auto (advance dialogue automatically, click again to cancel), ▶ Fast-forward (skip text quickly, stops automatically at choices), S Save, L Load, C History (lines already played), ⚙ Settings, ↻ Restart. The Items button at the bottom-left is available only when the script reveals it.

![image12.png](images/image12.png)

*图 12　选项出现时演出暂停，按钮自上而下排列，鼠标悬停高亮*

*Fig. 12 Performance pauses when a choice appears; buttons stack top to bottom and highlight on hover*

### 几个典型画面

### Typical Screens

图 13 是正常演出中的一帧：左上角是变量小牌（金币 60、好感_小南 0），画面中间弹出「获得【铜钥匙】」的提示，左下角出现了「物品」按钮，对话框上方是角色名「阿岚」。一张画面里同时出现了变量、物品、角色名三种系统，这就是它们协同工作的样子。

Figure 13 is a frame from normal play: the variable badge at top-left (Coins 60, Affection_Xiaonan 0), a "Got [Copper Key]" popup in the middle, the Items button at bottom-left, and the character name "Alan" above the dialog box. Variables, items and character name all appear in one frame — this is how they work together.

![image13.png](images/image13.png)

*图 13　运行中的一帧：变量、获得物品提示、角色名、物品按钮同时生效*

*Fig. 13 A frame at runtime: variables, item pickup notice, character name and item button all in effect*

### 试玩时该看什么

### What to Check During Playtest

- 每条分支都走一遍，特别是有条件跳转的地方。
- 换场景后音乐有没有叠在一起——这是最常见的毛病。
- 选项的不可点状态、物品数量的增减、商店库存是否对得上。
- 「场景关系」里的「本场景的去向」有没有断链。

- Walk every branch, especially spots with conditional jumps.
- Check whether music stacks up after a scene change — the most common issue.
- Verify choice disabled states, item count changes, and that shop stock adds up.
- Check Scene Relations for broken links under "this scene's destinations".

## 导出与发布

## Export & Publish

### 电脑版

### Desktop Build

1. 点顶栏「导出游戏 ▾」，在面板里选「电脑版」。
2. 选输出目录、填成品名，点开始导出。
3. 完成后得到可执行文件 + 一个资源目录。这两个必须一起打包，只拷 exe 会打不开。

1. Click **Export Game ▾** in the top bar and choose **Desktop** in the panel.
2. Pick the output folder, enter the build name, and start the export.
3. You get an executable plus a resource folder. These must be packaged together; copying only the exe won't open.

### 安卓版

### Android Build

1. 在同一面板切到「安卓版」，设应用名、包名、版本号、图标。
2. 软件会先算素材总体积。超过 4GB 会拦下来，提示先精简视频。
3. 导出需要 Java。第一次导出时软件会引导下载或让你指定已装的路径，只装一次。
4. 导出前不合规的视频（OGV、部分 MKV）会自动转码成 MP4，这一步慢一点是正常的。

1. Switch to **Android** in the same panel; set app name, package name, version code and icon.
2. The software first computes total asset size. Over 4GB it blocks the export and asks you to trim videos first.
3. Export needs Java. On the first export the software guides you to download it or point to an existing install; only set up once.
4. Noncompliant videos (OGV, some MKV) are transcoded to MP4 before export; this step being slower is normal.

| 我想…… | 去哪里 |
| --- | --- |
| 新建 / 打开 / 保存工程 | 顶栏对应按钮 |
| 加一个章节或场景 | 剧情页章节栏「+ 章节」、场景条「+ 新建场景」 |
| 插一张卡 | 剧情页底部添加演出条 |
| 导入图片音乐视频 | 顶栏「导入素材」，或拖进素材页 |
| 改角色名字颜色立绘 | 角色页 |
| 新建金币 / 好感这类数值 | 变量页「新建变量」 |
| 做物品与合成 | 物品页 |
| 让玩家能点画面某处 | 交互页 / 剧情页加「交互」卡 |
| 改游戏第一屏 | 菜单页 |
| 改对话框、按钮、图鉴外观 | 界面页 |
| 改作品名、起始场景、画布 | 设置页 |
| 改坏了想回退 | 版本页，选时间点回退 |
| 试玩 | 顶栏「运行」 |
| 导出给别人玩 | 顶栏「导出游戏」 |

| I want to… | Where to go |
| --- | --- |
| Create / open / save a project | Corresponding top-bar button |
| Add a chapter or scene | "+ Chapter" in the Story chapter bar, "+ New Scene" in the scene strip |
| Insert a card | Bottom add-card bar on the Story page |
| Import images, music, video | "Import Assets" in the top bar, or drag onto the Assets page |
| Edit character name, color, sprite | Characters page |
| Create a value like coins / affection | "New Variable" on the Variables page |
| Make items and recipes | Items page |
| Let players click a spot | Interaction page / add an "Interaction" card on the Story page |
| Change the first screen | Menu page |
| Style dialog, buttons, gallery | Interface page |
| Change project name, start scene, canvas | Settings page |
| Roll back after a mistake | Versions page; pick a timestamp to revert |
| Playtest | "Run" in the top bar |
| Export for others | "Export Game" in the top bar |

### 已验证的键盘快捷键

### Verified Keyboard Shortcuts

目前软件里实装的只有这三个，其余的请用界面按钮：

Only these shortcuts are currently implemented; use interface buttons for everything else:

- Ctrl + S：保存项目。
- Ctrl + Z：撤销上一步（光标在输入框里时，交给输入框自己撤销文字）。
- Ctrl + A：在素材页全选可见素材。
- Esc：关闭弹窗。

- Ctrl + S: Save project.
- Ctrl + Z: Undo last step (when the cursor is in an input box, the box handles text undo).
- Ctrl + A: Select all visible assets on the Assets page.
- Esc: Close popup.

*教程基于 v9.39.315 的真实界面截图编写。软件更新后界面若有微调，以软件内的即时文字提示为准。*

*This tutorial is based on real interface screenshots of v9.39.315. If the interface shifts after updates, follow the in-app on-screen prompts.*

## 捐赠支持

## Support the Project

您的捐赠将用于支持开发和维护工作，包括但不限于服务器维护、域名续费等。如果这个工具对您有帮助，欢迎请我喝杯咖啡。

Your donations support ongoing development and maintenance, including but not limited to server upkeep and domain renewal. If this tool has been helpful, feel free to buy me a coffee.

**💚 请我喝咖啡**

**💚 Buy Me a Coffee**

| 支付宝收款码 | 微信收款码 |
| --- | --- |
| ![支付宝收款码](images/qr-alipay.jpg) | ![微信收款码](images/qr-wechat.jpg) |

| Alipay QR Code | WeChat QR Code |
| --- | --- |
| ![Alipay QR Code](images/qr-alipay.jpg) | ![WeChat QR Code](images/qr-wechat.jpg) |
