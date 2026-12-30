# Website — PixelBlue LLC 公司官网

> 先读总文件夹的 `../CLAUDE.md`（工作规则），再读本文件。**进度和待办看 Google Sheets「PixelBlue 排期表」**（链接在 `../CLAUDE.md` 第 3 节）。
> 最后更新：2026-12-30（TandemDock 价格到期自动切换、About 页补 Uponvo 和 Portus、首页搜索简介）

---

## 1. 这是什么

pixelbluellc.com 的源码。纯静态 HTML，**没有构建步骤**，推到 `main` 后 GitHub Pages 自动发布（1–2 分钟）。

| 项目 | 值 |
|---|---|
| 网址 | https://pixelbluellc.com （HTTPS 已强制） |
| GitHub 仓库 | `PixelBlue-LLC/PixelBlue-LLC.github.io`（**公开**，组织主页仓库） |
| 本机路径 | `~/PixelBlue-LLC/Website` |
| 托管 | GitHub Pages，`main` 分支 `/ (root)`，免费 |
| DNS | Cloudflare（免费版），记录见 `docs/HOSTING.md` |
| 域名注册商 | Northwest Registered Agent（随注册代理服务附送） |

## 2. 文件结构

```
Website/
├── index.html  services.html  about.html  contact.html  404.html  legal.html（Privacy and Terms 总页，列出每个产品的隐私政策和条款）
├── products/             产品列表 index.html + 每个产品一个详情页（prec.html、tandemdock.html）
│                         + TandemDock 的隐私政策 tandemdock-privacy.html 和授权条款 tandemdock-terms.html
│                         + Uponvo（iOS 小组件 App，原名 Aheadly）的详情页 uponvo.html 和隐私政策 uponvo-privacy.html，
│                           App 付费墙和 App Store Connect 的 Privacy Policy URL 都指向它；条款用 Apple 标准 EULA
│                         + aheadly-privacy.html：只做跳转到 uponvo-privacy.html（1.0 版 App 里还链着旧地址，所有用户更新到 1.0.1 以后可以删）
├── blog/                 博客列表 index.html + 每篇一个 .html
├── assets/               style.css、logo.svg（像素 PB）、favicon.svg
│   └── products/         每个产品的图标：prec/icon.svg、tandemdock/icon.svg
│                         + uponvo/screenshots/：Uponvo 的 5 张商店截图和付费墙截图（2026-11-12 改名后更新；原件在 Aheadly 仓库 store/）
├── tandemdock/appcast.xml  TandemDock 的 Sparkle 更新源（App 每天读一次）；条目由 TandemDock 仓库的 scripts/publish.sh 加，`<!-- items -->` 标记不能删
├── CNAME                 pixelbluellc.com —— 不要删，删了自定义域名会失效
├── _config.yml           把 README.md、CLAUDE.md、docs/ 排除在发布之外
├── README.md             英文简介
├── CLAUDE.md             本文件
└── docs/HOSTING.md       域名、DNS、托管的配置记录和变更历史
```

`/prec-privacy/privacy-policy.html` 不在这个仓库，来自另一个仓库 `PixelBlue-LLC/prec-privacy`（项目页，自动挂在同一域名下）。

## 3. 怎么改网站

- **页头导航和页脚在每个页面里各复制了一份**（共 15 个 HTML 文件）。导航顺序：Home / Products / About / Blog / Services / Contact（2026-11-05 把 Services 挪到后面，弱化接外包）。**页脚所有页面一样**（2026-10-23 统一）：版权 · 公司邮箱 · “Privacy and Terms”（`/legal.html`）。新产品的隐私政策、条款加到 `legal.html`，不要再往页脚里加产品链接；产品页正文里可以直接链自己的政策。改导航、页脚、邮箱时要把所有页面一起改，可以用 `grep -rl` 找到再批量替换。
- 样式全部在 `assets/style.css`，顶部 `:root` 是颜色变量：
  - `--ink #14213D`（正文）、`--deep #16388A`（主色/按钮）、`--blue #2F64D6`（强调）、`--pale #DCE8FA`（浅底）、`--line #D8E1EE`（分隔线）
  - 字体：Schibsted Grotesk（Google Fonts）
- 首页右侧的像素 PB 是内联 SVG，`rect.on` 是字母像素（加载时有一次动画，尊重“减少动态效果”设置）。
- **博客**：现有三篇——Hello from PixelBlue（2026-10-12，末尾加了 11 月 TandemDock 上线的更新说明）、Why we’re building Prec（10-19）、TandemDock is here（11-05，发布公告；11-17 开放 Pro 购买后在原句下面加了一段 “Update, November 17”）。
- **加博客文章**：复制一篇 `blog/*.html` 改内容，再在 `blog/index.html` 的列表最上面加一条。日期写 `<time datetime="YYYY-MM-DD">`。
- **Products 页**（`products/index.html`）刻意保持简洁：每个产品一行（图标、名字、一句话、链接或状态），不放截图和参数。
  - **Portus**（2026-11-17 由 Loadline 改名；拉丁语「港口」）：开源的多券商账户持仓看板，在浏览器里跑，数据不离开用户设备。`/portus/` 是 `PixelBlue-LLC/portus` 仓库的 GitHub Pages 项目页，自动挂在本域名下，不在这个仓库里。改名当天从页面底部的 Archived 一节挪回产品列表（Archived 一节已删，`style.css` 里的 `.archive` 样式留着备用），首页 “What we're building” 也加了一行，状态写 “Open source”。图标 `assets/products/portus/icon.svg`（图拉真港的六边形港池，左下角留一个口当港口入口）。隐私和条款在 portus 仓库的 `docs/`，`legal.html` 链过去。
  - 2026-11-18 Portus 阶段二上线（中英双语、粘贴券商持仓导入含债券、盘中自动刷新、ETF 穿透、相关性热力图、事件日历、观望列表）：首页那一行的介绍和 Products 页的一句话按新功能改了（写「in English or Chinese」），legal.html 的 Portus 隐私说明补了观望列表和「请求直接发给用户选的服务商」。Portus 的隐私说明本身在 portus 仓库 `docs/PRIVACY.md`。
  - 2026-12-23 Portus 新布局（Portfolio / Insights / Activity 三页、按买入日期回推走势、情景模拟、⌘K 搜索，Portus 仓库 a1dc1e7 + 0103c4f）：加了博客 `blog/portus-new-layout.html`，首页那一行的介绍按新布局改了，legal.html 的 Portus 隐私说明补了笔记和每日总值快照（对应 portus 仓库 `docs/PRIVACY.md` 12-15 版）。
  - `loadline/index.html` 是旧网址 `/loadline/` 的跳转页（带上 `#/...` 路由跳到 `/portus/`），给改名前收藏的链接用，不要删。
- **产品详情页**不要做成 App Store 那种样式（图标 + 参数栏 + 截图条）。详情页**统一用公司配色**（2026-10-19 用户决定，不用产品自己的配色）；`body.theme-prec` 只是把页面变量映射到公司颜色。文案用该产品品牌文档的语气，首屏是一个可以勾选和点“Ready for Next Time”的小清单演示（页面底部的内联脚本）。
- **Prec 发新版本时**改 `products/prec.html` 两处：首屏下方的版本号，以及“Release notes”最上面加一条（版本号、月份、一句话概括、App Store 的 What's New 条目）。What's New 原文在 `../Prec/docs/RELEASE-x.x.md`。
- **TandemDock 页**（`products/tandemdock.html`，`body.theme-tandemdock`，和 Prec 共用公司配色的详情页样式）：首屏右边是可互动的 Dock 演示（鼠标划过放大、切换底/左/右），脚本在页面底部，样式在 `style.css` 末尾 `.ed-*`。**2026-11-05 已发布**（`tandemdock-launch` 分支已合并进 `main`）：首屏 “Download for Mac”（`https://github.com/PixelBlue-LLC/TandemDock-releases/releases/latest/download/TandemDock.dmg`，永远是最新版）、版本号、Install 三步、Release notes。**2026-11-17 起（1.5.3）开放 Pro 购买**：首屏 “Buy Pro · $4.99”（次要按钮）、Pro 节的购买按钮、Install 下面的授权码说明（在收据邮件点 Access purchase 复制授权码；找回链接 `https://polar.sh/pixelblue/portal`）。两个按钮都链到 Polar 结账链接 `https://buy.polar.sh/polar_cl_A9i0Djy2ftbDeS2ZlsxPb9a4a7rHm62hSiYaR0V6K7d`（自动带首发价折扣）。
  - **下载感谢页**（2026-11-16，`products/tandemdock-download.html`，noindex）：所有 “Download” 按钮（首页、Products 页、TandemDock 页、发布博客）都先进这页，页面 0.8 秒后自动跳到最新版 dmg 开始下载，并写三步安装（含辅助功能权限怎么开）和问卷链接（Google 表单「TandemDock feedback」，留邮箱送 Pro 授权）。以后 dmg 地址变了要改这页的 `#dl-link`。
  - 以后每发一个 TandemDock 版本：首屏下方的版本号和 Release notes 最上面加一条（内容同 TandemDock 仓库 `docs/releases/<版本>.html`）；`tandemdock/appcast.xml` 由 `publish.sh` 改，不要手改。
  - **隐私政策和条款**（2026-10-23）：`products/tandemdock-privacy.html`、`products/tandemdock-terms.html`，TandemDock 页正文 “Stays on your Mac” 和 `legal.html` 链到这里，App 的 About 页也链到这里。条款里的数字是用户定的：一人最多 3 台 Mac、14 天无理由退款、加州法律。App 联网行为变了（如接入 Sparkle）要一起改隐私政策。
  - 价格：Pro 原价 $9.99，首发价 $4.99 到 2026-12-31（用户 2026-11-05 定，Polar 的 “Launch price” 折扣同一天结束）。2026-12-30 起页面**自动切换**：HTML 里写的是 $9.99，页面底部的脚本在 2027-01-01 0 点（太平洋时间）之前显示 $4.99 和首发价那句，过了就不再显示（见 `LAUNCH PRICE:` 注释）。之后可以删掉这段脚本和 `.launch-note`。博客里的首发价写明了截止日期，当历史记录保留。
  - 图标 `assets/products/tandemdock/icon.svg` 和 App 图标是同一张图（2026-10-22 定稿方案 F4，原稿在 TandemDock 仓库 `Support/AppIcon.svg`）。App 图标改了，这里要一起换。
- **加新产品**：`products/` 下新建详情页（参考 `prec.html` 的结构，同样用公司配色），在 `products/index.html` 加一行，首页“What we're building”也加一行。
- 产品状态（首页“What we're building”和 Products 页的“In the works”）要和实际一致：
  - Prec：On the App Store，链接 https://apps.apple.com/us/app/prec/id6771575207
  - Family Care Coordination：In research（还没代码）
  - TandemDock：**已发布（2026-11-05 首发 1.5.2，免费下载 + 14 天 Pro 试用；2026-11-17 发 1.5.3 开放 Pro 购买，收款用 Polar，2026-11-13 从 Lemon Squeezy 换过来，隐私政策和条款已改）**。首页状态写 “Free for Mac”；Products 页不放状态标志（2026-11-05 用户要求删掉 Available，和 Prec 一样只留链接）
  - Housekeeping Route Scheduling：Planned
  - Portus：开源网页，首页状态写 “Open source”；Products 页不放状态标志，只留 Open Portus 和 GitHub 链接
  - **Uponvo**（原名 Aheadly，iOS 日历/提醒小组件，App Store 名 "Uponvo: Calendar Widget"）：2026-11-12 因同名冲突（F4 Software 的 Aheadly）改名，网站上不能再用 Aheadly 这个名字。首页状态写 “On the App Store”，Products 页一行（和 Prec 一样只留链接），App Store 链接 `https://apps.apple.com/us/app/id6826461962`。
  - **产品页** `products/uponvo.html`（`body.theme-uponvo`，公司配色，2026-11-12 做好）：首屏右边是可切换 Both / Events / Reminders 的主屏小组件演示（倒计时按当前时间算，样式在 `style.css` 末尾 `.up-*`），下面是 How it works、Free / Pro（价格 $1.99 月 / $12.99 年 / $20.99 终身）、隐私、Release notes、联系。图标 `assets/products/uponvo/icon.svg`（和 App 图标 A2 同一构图）。2026-11-17 上线（1.0.2 过审、给 F4 Software 的确认邮件发出后从 `uponvo-page` 分支合并）。以后每发一个版本：首屏版本号 + Release notes 最上面加一条。
- TandemDock（原名 MultiDock）的上架计划见 `../TandemDock/docs/LAUNCH-PLAN.md`。名字中间考虑过 Everydock，因 GitHub 上已有同名开源 App 放弃，网站上从未出现过。
- 网站文字用英文；`CLAUDE.md` 和 `docs/` 用中文。
- **地点**（2026-11-05 用户要求）：只有 Contact 页写具体城市（Sacramento、San Marcos）；其他所有地方（页脚、首页、About、博客、隐私政策和条款的联系方式）只写 “California”。
- **About 页的重点**是“我们做自己的软件”（产品、做法、What we’ve made），不讲接外包；接项目的内容只放 Services 页。首页也以产品为主：简介只说做自己的 App，第二个按钮是 About us，底部是 “Follow along”（博客），接项目只留一行小字链到 Services。Contact 页不放某个产品的支持说明。

## 4. 发布流程

1. 改文件（本机或云端 clone）。
2. 用户说“提交/推送”后 commit 并 push 到 `main`。云端代理可以推分支到这个仓库。
3. 等 1–2 分钟，打开 https://pixelbluellc.com 检查。
4. 本机副本同步：用户在终端 `cd ~/PixelBlue-LLC/Website && git pull`（本机已用 `gh` 登录）。

本地预览：`cd Website && python3 -m http.server 8000`，浏览器开 http://localhost:8000 。页面用的是 `/assets/...` 绝对路径，直接双击 HTML 文件打开会没有样式。

## 5. 注意事项

- **仓库是公开的**：不要放密码、token、个人住址/个人电话/个人邮箱、财务信息。联系方式只用公司邮箱 info@pixelbluellc.com 和网站上已公开的公司电话。
- GitHub Pages 不能跑后端，联系方式只能用 `mailto:` 链接。将来要表单需接第三方服务（如 Formspree）。
- GitHub Pages 不允许用作电商/SaaS 主站；展示公司、产品介绍、隐私政策、支持页面没问题。卖 TandemDock Pro 的付款走 Polar 托管的结账页（2026-11-13 从 Lemon Squeezy 换成 Polar，Lemon 开店审核一直没结果）。
- Cloudflare 里 GitHub Pages 的 5 条记录必须是 **DNS only（灰色云）**，否则 HTTPS 证书续期会失败。
- **Cloudflare Web Analytics**（2026-11-16 接入，token cafe3ebed31d4c3cb8e5ef5532d6a553，设置是 “Enable with JS Snippet installation”）：DNS 是灰色云，Cloudflare 不会自动注入，要在每个页面 `</body>` 前手动放统计代码（token 是公开的，可以放进仓库）。legal 页和 TandemDock、Uponvo 隐私政策的「Our website」已写明用 Cloudflare Web Analytics（不设 cookie、只记汇总数据）。**这些文字和统计代码要一起上线**。

## 6. 待办

已移到 Google Sheets「PixelBlue 排期表」的「公司官网」页（2026-10-26）。

## 7. Git 提交署名

提交作者一律用 `Jianxiao Cai <93627186+ShawnCai223@users.noreply.github.com>`（这是公开仓库，所以用 GitHub 的 noreply 邮箱，不用 gmail，免得邮箱公开），这个邮箱绑定 GitHub 账号 ShawnCai223，提交才会计入他的贡献图。不要用 Claude（noreply@anthropic.com）或 PixelBlue LLC（info@pixelbluellc.com）做作者；Claude 参与的提交只在提交信息末尾加 `Co-Authored-By:` 行。云端会话提交时用 `git -c user.name="Jianxiao Cai" -c user.email=93627186+ShawnCai223@users.noreply.github.com commit …`。只有默认分支 `main` 上的提交计入贡献图，其他分支用完要合并回 `main`。
