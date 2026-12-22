# 饭否 · 现代屏自适应（Stylus 样式 v2.1.2）

为 <https://fanfou.com/> 做的一套 Stylus 外观增强，给老饭否换一套现代屏幕的浏览体验。

**安装**：先装好 [Stylus](https://add0x89.github.io/stylus/) 扩展，然后二选一：

- **推荐**：打开安装页 <https://userstyles.world/style/32216>，点 **Install**，Stylus 会自动接管安装与后续更新；
- **备用**：直接点 [安装 fanfou-modern.user.css](https://github.com/xaesay/fanfou-modern/raw/main/fanfou-modern.user.css)（或下载 `fanfou-modern.user.css` 拖进 Stylus 窗口 / 用 Stylus「导入」功能导入）。

装好后刷新 <https://fanfou.com/> 即生效，可在 Stylus 的「管理」里切换主题和字体。

> 所有配置都只存在你自己浏览器的 Stylus 设置里，不上传任何数据，也不需要账号。

![分享卡片：安装方法与链接](share.png)

![功能预览](preview.png)

| 文件 | 作用 |
| --- | --- |
| `fanfou-modern.user.css` | Stylus 样式本体（安装只需这一个文件）：宽窄屏自适应布局、浅色/深色/跟随系统主题、系统字体/思源黑体/思源宋体切换、相册页重写、灯箱修正 |
| `share.png` | 分享卡片：功能亮点、安装三步与安装页 / GitHub 二维码 |
| `preview.png` | 功能预览图（v2.1.0 版面） |
| `LICENSE` | MIT |

> **v2.1.2 变更**：真正修复相册页深色模式白底——抓取真实相册页源码后确认，白色圆角外壳实际是 `#body.ui-roundedbox > .ui-roundedbox-content`（四角还带 `radius.png` 贴图，页面里并没有 `#topbox`）；现在把 `.ui-roundedbox-content` 换成主题卡片并清掉四角贴图，深色下整块卡片跟随主题。
>
> **v2.1.0 变更**：移除了「随便看看」瀑布流与配套的油猴自动加载脚本（脚本文件已删除，若之前装过可在油猴里移除）；深色主题下的页头 logo 保留原色显示，不再整体反白；同时把上一版新增的时间线按钮对齐、侧栏统计不折行、隐藏 `#goodapp` 推广卡片等修正一并保留。

---

## 一、安装与切换设置

### 1. 安装 Stylus 样式（必需）

1. 浏览器安装 [Stylus](https://add0x89.github.io/stylus/) 扩展（Chrome / Edge / Firefox 均可）。
2. 打开安装页 <https://userstyles.world/style/32216> 点 **Install**（或点击上面的 [GitHub 安装链接](https://github.com/xaesay/fanfou-modern/raw/main/fanfou-modern.user.css)；也可以下载 `fanfou-modern.user.css` 拖进 Stylus 窗口 / 用 Stylus「导入」功能导入）。
3. 保存后打开或刷新 <https://fanfou.com/>，样式自动生效（只匹配 `fanfou.com`）。
4. 切换主题或字体：Stylus「管理」→ 本样式 → **设置**（齿轮/变量面板），有两个下拉项，改完自动重新编译、刷新页面即可：
   - **主题色调** `ff-theme`：跟随系统（默认）/ 浅色调 / 深色调；
   - **正文字体** `ff-font`：系统默认（无衬线）/ 思源黑体 / 思源宋体。

> 若之前装过旧版本（带头像配置的 v1，或带瀑布流的 v2.0.x），重新点安装链接 / 覆盖导入本文件即可；在 Stylus 里对样式点「检查更新」也能收到后续版本。

---

## 二、功能说明

### 1. 宽窄屏自适应布局

- 去掉官方固定的 775px 容器 / 500px 主栏，改为 `minmax(0, 1fr) + 固定侧栏` 的 CSS Grid：
  - 宽屏（≥1121px）：主栏自适应铺开，侧栏 300px；
  - 中等宽度（≤1120px）：侧栏收窄到 280px；
  - 窄屏（≤900px）：折成单栏，侧栏落到时间线下方；
  - 小屏（≤640px）：进一步压缩留白，操作按钮常显。
- 首页发消息输入框（真实页面容器是 `#phupdate`，旧版是 `#update`，两者都已覆盖）宽度 `100%` 随主栏自适应，操作栏为图标 + 字数 + 发送按钮的弹性布局，兼容 space-fanfou 注入的 `#sf-counter`。
- 顶栏与导航自动换行，侧栏宽屏下吸顶可独立滚动；时间线条目为圆角卡片，「回复 / 转发 / 收藏 / 删除」等操作文字化。
- 每条消息的「回复 / 收藏 / 转发 / 删除」放在消息**底部右侧**，与左侧「时间 · 来源 · 回复给谁」同一行平行（带配图的消息会自动排到图片下方，不会压在图上）；≤640px 时落到时间行下方独立一行。
- 侧栏的关注 / 粉丝 / 消息三项统计（`#user_stats`）改为等分三列的圆角卡片并禁止折行，「我关注的人 / 关注我的人 / 他关注的人 / 关注他的人」都保持一行。
- 首页右侧的推广卡片 `#goodapp`（电磁炉 / 用饭否机器人等）已隐藏。

### 2. 主题色调（`ff-theme`）

- **跟随系统（默认）**：用 `prefers-color-scheme: dark` 跟随操作系统；**浅色调 / 深色调**：手动固定。
- 全部颜色收敛为 `--ff-*` CSS 变量（浅色/深色各一套），背景、卡片、文字、边框、按钮、提示条、滚动条、输入框都会跟着变。
- 深色下页头 logo 保留原本的青色字与白色描边（只略微提亮并加一点柔光），不再整体反白；之前整体反白会让字和描边糊成一片，现在在深色背景上清晰可辨。
- 同时设置 `color-scheme`，让滚动条、输入框等原生控件也跟随明暗。

### 3. 字体切换（`ff-font`）

- **系统默认**：无衬线系统字体栈；**思源黑体**：优先用本机已安装的 `Source Han Sans SC / 思源黑体`，没有时通过 `fonts.loli.net` 加载 Noto Sans SC 网页字体（思源黑体的同源字体，约等于同一套字形），再没有回退系统黑体；**思源宋体**：同理，`Source Han Serif SC / 思源宋体` → Noto Serif SC（`fonts.loli.net`）→ 系统宋体。
- 选择思源字体时会联网请求网页字体；若离线且本机未安装思源字体，会自动回退到系统黑体/宋体，不会出现缺字。
- 代码块/等宽区域仍用等宽字体栈，不受影响。

### 4. 相册页重写（`/album/` 及 `/album/用户名`）

- 原来的 `#album table` 被重写为 CSS Grid 自适应方形缩略图网格：`repeat(auto-fill, minmax(168px, 1fr))`（≤900px 用 140px，≤640px 用 108px）。
- 缩略图统一 `aspect-ratio: 1/1` + `object-fit: cover` 圆角卡片，悬停抬升并轻微放大；GIF 角标统一美化；底部分页 `.paginator` 改为圆角胶囊按钮（当前页高亮）。
- 相册页是旧版「圆角外壳」模板：外层是 `#body.ui-roundedbox`，里面依次嵌套 4 个 `.ui-roundedbox-corner`（四角贴图）和 `.ui-roundedbox-content`（官方白底 `#fff`）。样式把 `#body .ui-roundedbox-content` 改成主题卡片（圆角、投影、卡片底色），四角 `.ui-roundedbox-corner` 去掉贴图和偏移，内部 `.inner-content.impact` 加上内边距，`.howto` 推荐栏改用主题分隔线和弱化文字；深色模式下整页（卡片底、标题、说明文字、分页、推荐栏）都跟随浅色/深色主题。

### 5. 图片灯箱修正

- `#imgbg` 遮罩层级提到 900 并改为带模糊的深色蒙层，`#ZoomBox` 1000、`#ZoomCapDiv` 1001、`#ZoomSpin` 1010；灯箱图片带圆角与投影，打开看图时不会再被页面底部的「更多」分页按钮压住。
- 灯箱的定位仍由饭否脚本控制（脚本会动效设置 left/top），样式只改层级和外观。

### 6. 已移除的功能

- v2.0 已按要求**全部删除「本地自定义头像」**：没有头像变量、没有头像匹配规则、文档里也不再提配置方法。
- v2.1 已按要求**删除「随便看看」瀑布流与配套油猴脚本**：`fanfou-browse-autoload.user.js` 已移除，「随便看看」页不再有独立样式，与搜索、私信、用户页一样使用通用单栏卡片样式。

---

## 三、已知边界

- 已在真实登录态站点核对：首页发帖框是 `#phupdate`（旧样式 `#update` 不命中导致输入框不随主栏变宽）、`/album/` 为 `#album table + ul.paginator`、灯箱由 `fanfou.js` 动态插入并内联控制 `#imgbg` 的 `display`。
- 视觉与交互的逐项回归是在依据线上 DOM 重建的模拟页上做的（无头 Chrome 截图），真实站点里的具体观感需你更新 Stylus 样式后确认；饭否若再改版，选择器可能需要跟进。
- 列表页（首页、搜索、私信、用户页、「随便看看」）共用同一套通用卡片样式。
- 相册页的 `#album table` 改写依赖现代浏览器（CSS Grid、`display: contents`、`aspect-ratio`，Chrome 88+ / Firefox 89+ / Safari 15+ 均可）。

---

## 四、开发与许可

- 样式采用 Stylus 的 `@preprocessor stylus` 编写：用 `ff-theme` / `ff-font` 两个 `@var select` 变量在 Stylus 设置里切换主题与字体，分别编译出浅色 / 深色两套 `--ff-*` CSS 变量。
- 仓库只收录成品文件；本地验证用的饭否线上样式/脚本快照、模拟页、编译脚本和截图没有入库。若饭否改版导致选择器失效，欢迎提 Issue 或 PR。
- 采用 MIT 许可，详见 [LICENSE](LICENSE)。
