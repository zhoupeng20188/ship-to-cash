# 内容策略修订：暂停对比文（2026-09-04）

> 决策：新站（DR 低 / 域名年龄 < 1 年）**不再新增「X vs Y」对比类选题**，直到域名权重起来。
> 原 `cluster-1-deploy-topics.md` 中的对比类选题暂停，选题池按本文重排。

## 1. 为什么停

对比类关键词（vercel vs netlify、paddle vs lemon squeezy、gumroad vs kofi）的 SERP 有三个特征，对新站全是劣势：

1. **商业意图最强 → 大站内容军备竞赛**。2026-09-04 实测 `Stripe vs Paddle vs Lemon Squeezy`：前 5 位是 dev.to 长文、fintechspecs、comparisonmath、startupik，全是 3000+ 词、带对比表格和 FAQ schema 的站点。
2. **E-E-A-T 门槛高**。要"评测"多个产品，Google 期望作者真的用过。新站没有历史内容支撑这个信号。
3. **CPC 高 → 竞品投放**。同一批词基本都有付费竞争，排名位被挤。

对照实测：报错类长尾 `404 on refresh vercel` 前 5 位 = **2 条 Stack Overflow 线程** + 1 个 AI 内容小站 + CSDN + jsschools.com。**这个 SERP 新站能打穿。**

## 2. 选题判别规则（以后每篇都过一遍）

打开目标关键词的 Google 前 5 位：

| SERP 前 5 组成 | 判定 | 动作 |
|---|---|---|
| ≥2 条 UGC（Reddit / Stack Overflow / GitHub Discussions / 论坛帖） | **可打** | 写，用"步骤 + 可复制代码 + 为什么报错"的结构 |
| 前 5 有 1 条个人博客 / 小站 | **可打** | 写，做得比它更细、更新 |
| 全是 DR70+ 媒体站 / 厂商内容营销页 | **放弃** | 换词，别陪跑 |
| 出现 "vs" 且前 3 都是商业站 | **放弃** | 拆成单平台 how-to |

## 3. 替代打法：三级阶梯

- **Tier 1（现在做）—— 报错/长尾排查**：搜索意图极准，用户带着报错信息来，SERP 被论坛占据。写"症状 → 原因 → 修复代码"。
- **Tier 2（现在做）—— 单平台操作教程**：`how to add X to Y`，不是 `X vs Y`。同样能挂 affiliate 链接，且**转化比对比文更高**（读者已在实施阶段，不是调研阶段）。
- **Tier 3（以后做）—— 对比横评**：等 DR ≥ 25、站内已有 5+ 篇单平台教程做内链支撑时，再回头写对比文，那时它是"收割页"而不是"陪跑页"。

## 4. 修订后的选题池（全部非对比）

| # | 标题（工作稿） | 集群 | 目标关键词 | SERP 类型 | 优先级 |
|---|---|---|---|---|---|
| 1 | 404 on Refresh: Fixing Client-Side Routing on Vercel, Netlify & Cloudflare Pages | deploy | spa 404 on refresh | 2×Stack Overflow | **P0** |
| 2 | CORS Errors on Vercel: What `Access-Control-Allow-Origin` Means and Where to Add It | deploy | cors error vercel production | 论坛为主 | **P0**（换框架，见 §4.1） |
| 3 | ~~How to Add Lemon Squeezy Checkout to an Astro/Next.js Site~~ → **已发 2026-09-09**：Lemon Squeezy Checkout on an Astro Site (No Backend)（`lemon-squeezy-checkout-astro-static-site.md`） | payments | lemon squeezy astro integration | 官方文档为主，博客位有空间 | ✅ 已发 |
| 4 | How to Submit Your Vercel Site to Google Search Console (and Submit a Sitemap) | deploy | vercel google search console sitemap | 官方 + 博客 | P1 |
| 5 | How to Roll Back a Bad Deploy on Vercel in 30 Seconds | deploy | vercel rollback deployment | 官方文档 | P1 |
| 6 | Vercel Serverless Function Timeout: Why It Works Locally and 504s in Production | deploy | vercel function timeout 504 | GitHub Issues 为主 | P1 |
| 7 | How to Accept Payments on a Static Site with No Backend | monetize | accept payments static site | 混合 | P1（开簇） |
| 8 | EU VAT for a Solo Seller With No Company: What You Actually Owe | payments | vat digital products no company | 会计站为主，慎选 | P2 |

## 4.1 症状分工表（防站内内耗）

查库确认（2026-09-04）：**没有写过 404-on-refresh 专题**，但已发文章里擦边两处，且 deploy 集群已有 4 篇共用「本地能跑 / 线上不行」这一叙事框架。继续按同一框架写会造成关键词内耗（Google 把多个页面判为同一意图，只挑一个排）。

因此新增报错类文章必须用**症状**而不是**框架**来切分，并在文首放一张区分表：

| 症状 | 归属文章 | 状态 |
|---|---|---|
| 首页也 404 / `No Output Directory` | `vercel-build-failed.md` Cause 4 | 已覆盖 |
| 首页正常，点进子路由正常，**刷新子路由才 404** | `client-side-routing-404-vercel-netlify-cloudflare.md` | 已发 |
| **页面能加载，随后白屏，控制台有 JS 报错** | `application-error-client-side-exception-vercel.md` | **已发 2026-09-11（升为专题，取代 `deploy-first-app-vercel.md` 里的一句话排查）** |
| 构建阶段 `Module not found` | `vercel-module-not-found-works-locally.md` | 已覆盖 |
| 环境变量加了但还是 undefined（页面仍能渲染） | `vercel-environment-variables.md` | 已覆盖 |
| 页面能加载但 fetch 被浏览器拦下 | `cors-error-vercel.md` | 已发 |

配套要求：
- 新文的「3 个原因」必须排除已覆盖项，不再重复讲输出目录/文件大小写/环境变量。
- 新文第 1 屏放上面的区分表，并内链到对应的已有文章，形成「症状 → 分流」枢纽。
- 后续 CORS 文（#2）改框架：不再用「本地能跑线上不行」，改为「浏览器报错原文 → header 缺失 → 在 vercel.json / next.config.js / API route 里分别怎么加」。

## 4.2 SERP 实测记录（2026-09-07 蓝海日，5 个候选）

| 候选词 | Google 前 5 实际构成 | 判定 | 结论 |
|---|---|---|---|
| cors error vercel production | Stack Overflow ×2 + Vercel Community + devhide + exchangetuts = **5/5 UGC/论坛** | 可打 | **P0，本轮最软**。注意 §4.1：改框架为「报错原文 → header 缺失 → 三处分别怎么加」，禁用「本地能跑线上不行」 |
| lemon squeezy astro integration | Astro 官方文档 ×2（含中文镜像）+ LaunchFast 商业落地页 ×2 | 可打 | P0（affiliate）。无独立博客位，需靠一手踩坑出差异化 |
| vercel google search console sitemap | whataboutcoding / syedomer.me / techgist.ng / marthakelly.com / wisemixmedia = **5/5 个人博客小站** | 可打 | P1。无 UGC，说明意图偏教程；竞争低但流量上限也低 |
| vercel function timeout 504 | Vercel 官方 KB + Vercel examples + hivebook.wiki + flowql.com 小站 + Vercel Community | 边缘可打 | P1。官方占位 2/5，需做得比官方文档更「新手向」 |
| connect neon postgres to vercel | Vercel Marketplace + Neon 官方文档 ×2 + Vercel 模板 + adhdecode 小站 = **4/5 厂商官方** | 暂缓 | **P2 放弃**，符合 §2「全是厂商内容营销页 → 放弃」 |
| accept payments static site no backend | 实测搜索结果被中文/中国支付语境污染，无有效英文 SERP | 数据不足 | 词不精准，需换长尾再测 |

## 4.3 SERP 实测记录（2026-09-09 选题日，6 个候选）

| 候选词 | Google 前 5 实际构成 | 判定 | 结论 |
|---|---|---|---|
| lemon squeezy astro integration（复测） | Astro 官方文档 ×2（EN+中文镜像）+ GitHub 源码 + LaunchFast 商业页 | 可打 | **P0 已发 #3**。前 5 无独立博主一手教程，靠一手踩坑出差异化（is:inline / View Transitions 重绑 / Workers 版验签 / test mode 陷阱） |
| application error: a client-side exception on vercel | askhandle 小博客 + GitHub Discussions + SO + vercel/next.js#43772 + Vercel Community = **4/5 UGC** | 可打 | **本轮最软，P0 候补**。症状全新：页面能加载、浏览器 JS 崩白屏，与站内 build-failed / module-not-found / 刷新404 / env-undefined / CORS 均不撞，补齐症状分流枢纽 |
| vercel function timeout 504 | SO ×2 + khaledalam 个人博客 + openillumi ×2（AI 内容农场） | 可打 | P1。⚠️ 必须换框架避开「本地能跑线上不行」（§4.1）；差异化 = maxDuration 默认值≠计划上限（Hobby 10s / Pro 默认 15s 上限 300s），SERP 现存答案（Hobby 5s）已过时 |
| stripe webhook signature verification failed | Stripe 官方 ×3 + RapidDev ×2（AI 农场） | 边缘 | **放弃**。官方占位重 + 作者无 Stripe 账号，E-E-A-T 立不住 |
| mixed content https fix | web.dev + CF 官方 + launchcdn + dns.com + httpsornot = **5/5 厂商/工具站** | 放弃 | 符合 §2「全是厂商内容营销页 → 放弃」，且 0 条 UGC |
| business license sell digital products | dodopayments 内容营销长文 + 4 条中文政务页（地域污染） | 放弃 | 数据不足 + 与已发 do-i-need-an-llc 高度重叠 |

站内查重（2026-09-09 grep）：deploy 簇 12 篇无 504 / client-side exception 覆盖；Lemon Squeezy 在 3 篇 payments 文中仅有顺带提及，无集成教程。

## 4.3 SERP 实测记录（2026-09-09 选题日，6 个新候选）

| 候选词 | Google 前 5 实际构成 | 判定 | 结论 |
|---|---|---|---|
| "application error a client-side exception" vercel | askhandle 小博客 + GitHub Discussions + Stack Overflow + vercel/next.js Issue + Vercel Community = **4/5 UGC** | 可打 | **P0，本轮最软**。症状全新（页面能加载、浏览器 JS 崩），与 §4.1 已有 5 类症状不撞 |
| vercel 504 FUNCTION_INVOCATION_TIMEOUT | Stack Overflow ×2 + khaledalam 个人博客 + openillumi ×2（AI 内容农场）= **2/5 UGC + 3 弱站** | 可打 | P1。⚠️ 必须换框架：禁用「本地能跑线上不行」，改「超时」切分。差异化点 = maxDuration 默认值 vs 计划上限的区别（SERP 里还在说 Hobby 5s，已过时） |
| lemon squeezy astro checkout | Astro 官方文档 ×3（含 CN 镜像 + GitHub 源码）+ LaunchFast 商业页 | 可打 | P0（affiliate）。前 5 **无独立博主一手教程**，靠 test mode / 静态站无后端验签出差异化 |
| lemon squeezy webhook invalid signature | Stack Overflow + LS 官方文档 ×2 + dev.to 个人一手文 + Strapi 集成页 | 可打 | 作为上一条的姊妹篇，**先不单开**，并入 checkout 文作章节 |
| mixed content blocked https | web.dev + Cloudflare 官方文档 + launchcdn + dns.com + httpsornot = **5/5 官方/厂商/工具站** | 放弃 | 符合 §2「全是厂商内容营销页 → 放弃」，无 UGC 位 |
| do you need a business license to sell digital products | dodopayments 长文（竞品内容营销）+ 4 条中文政务页（地域污染，英文 SERP 数据不可用） | 放弃 | 数据不足；且与已发 `do-i-need-an-llc-to-sell-digital-products` 高度重叠 |
| stripe webhook signature verification failed | Stripe 官方文档 ×3 + RapidDev ×2（AI 农场）= **官方 3/5** | 不推荐 | 官方占位重；作者无 Stripe 账号，一手 E-E-A-T 缺失 |

## 4.4 SERP 实测记录（2026-09-11 选题日，8 个候选）

已发 17 篇后查重：deploy 簇 12 篇无「客户端异常 / 504 / CF Pages 环境变量」覆盖；payments 簇 5 篇均为「怎么收 / 怎么接」，**无「收款后怎么交付」**。

| 候选词 | Google 前 5 实际构成 | 判定 | 结论 |
|---|---|---|---|
| "application error: a client-side exception has occurred" vercel | GitHub Discussions + Stack Overflow + vercel/next.js#43772 + Vercel Community + askhandle 小站 = **4/5 UGC** | **可打** | ✅ **已发 2026-09-11**：`application-error-client-side-exception-vercel.md`。症状全新，补齐分流枢纽第 6 类 |
| cloudflare pages environment variables not working production build | eastondev ×2 + vdaluz.com + mrobles.work = **4/5 个人博客一手** + deepwiki 聚合 | **可打** | **P0（E-E-A-T 最强）**。⚠️ 与已发 `vercel-environment-variables` 有内耗风险：必须按「平台 × 症状」切分 —— 该文是 Vercel「加了还是 undefined」，本篇是 CF Pages「设了但构建读不到」，文首放区分表 |
| send download link after payment digital product no backend | dev.to ×2（同一作者，AI 味重）+ tmdm.cn（dev.to 机翻镜像）+ PayRequest + SendOwl = **2/5 可打 + 2/5 厂商** | 边缘可打 | P1（affiliate 位最好）。⚠️ 必须与 `getting-paid-without-stripe-kofi-paypal`（怎么收）和 `lemon-squeezy-checkout-astro-static-site`（怎么接）切分：本篇只讲「付完款文件怎么到买家手里」 |
| vercel 504 FUNCTION_INVOCATION_TIMEOUT | Vercel examples + vercel.com/guides = **官方 2/5** + prismix.dev / afterbuildlabs / generalistprogrammer（AI 内容农场 ×3） | **降级** | 从 09-09 的「P1 可打」降为 P2。农场站已把 maxDuration 表格 / streaming / QStash 铺满，**0/5 可打位**。唯一缝隙：SERP 里计划限额仍是旧口径（Hobby 5s/10s、Pro 60s），官方 KB 现在讲 Fluid Compute（免费 5 分钟 / 付费 800s） |
| supabase auth astro tutorial protect route | freecodecamp（DR 极高）+ Supabase 官方文档 + deepwiki ×2 + mihai-andrei.com 个人博客 | 偏硬 | 放弃。freecodecamp + 官方占 3/5，新站排不进 |
| astro form submission no backend serverless function | forminit + formigo + rizzness（表单 SaaS 厂商内容营销页 ×3）+ dev.to + research.io | **放弃** | 符合 §2「全是厂商内容营销页」 |
| vercel rollback deployment to previous version | Vercel 官方文档 ×2 + Vercel Academy + Vercel changelog + vercel-ship 子域 = **5/5 官方** | **放弃** | 符合 §2「全官方占位」 |
| how to accept payments on a static site without a backend | kleap 文档 + **kinsta 大站** + dashbuilds.dev（个人一手）+ dev.to（转载）+ Gatsby 官方教程 | 混合 | 词太宽导致大站进场，需换长尾再测；先并入「收款后交付」方向使用 |

配套要求（本轮新增）：
- 「客户端异常」新文第 1 屏必须放 §4.1 症状区分表（升级为 6 行），内链到已发的刷新 404 / build-failed / module-not-found / env-undefined / CORS 五篇。
- 「CF Pages 环境变量」新文第 1 屏放「平台 × 症状」双列表，明确与 `vercel-environment-variables` 的分工，两文互链但不重讲同一症状。
- 「收款后交付」新文只写交付环节，不回讲收款方式（避免与 payments 簇 5 篇内耗）。

### #1 交付回顾（2026-09-11）—— 一手来源就是最强差异化

`application-error-client-side-exception-vercel.md`：1779 词、H2 ×8、无 H1、FAQ ×6、内链 6 个目标（症状分流表）、外链 4（Next.js ×3 + Vercel ×1）、OG 60KB；构建 28 页全过，canonical / og:image / FAQPage schema / sitemap / 内链落点全部验证通过。

SERP 前 5 全是零散 UGC 帖、没有一篇完整答案，四把差异化武器：

1. **Next.js `retry` vs `reset`**：官方版本历史显示 `retry` 到 16.3.0 才转正（16.2.0 为 `unstable_retry`），而 SERP 与 AI 生成的 `error.tsx` 几乎清一色还在写 `reset`。补上行为差异：`retry` 会重新请求并重渲染，`reset` 只重渲染。
2. **`global-error` 不含全局样式**：官方明说它渲染自己的 document，主题切换与字体都到不了 → 解释了"为什么错误页像裸 HTML"。
3. **Skew Protection 默认上限一天**：把"部署后旧标签页崩"这个高频症状归因清楚，并给出「2024-11-19 之后创建的项目默认开启」的适用边界。
4. **hydration 的 4 类真因 + 浏览器扩展**：含"无痕窗口复现不了 = 扩展干的"这一判别动作。

可复用教训：**写前先抓官方文档的 Version History 与默认值**，比读同题材博客更容易挖到可验证的时间敏感事实（与第 17 篇 Lemon Squeezy「官方示例已过时」同一打法）。

## 4.5 SERP 实测记录（2026-09-14 选题日，17 个候选）

已发 18 篇后查重：**deploy 13 篇 / payments 5 篇 / monetize 0 篇 / legal 0 篇 / tools 0 篇** —— monetize、legal、tools 三个分类页目前是空的，三个空分类页既无内链枢纽价值也属薄内容页，本轮起应优先补 monetize。

| # | 候选词 | Google 前 5 实际构成 | 判定 | 结论 |
|---|---|---|---|---|
| 1 | cloudflare pages environment variables not working production build | deepwiki 聚合 + eastondev（EN/ZH 各一）+ mrobles.work ×2 = **4/5 个人博客一手** | **可打** | **P0（遗留池，E-E-A-T 最强）**。与已发 `vercel-environment-variables` 按「平台 × 症状」切分：本站是 CF Pages「设了但构建读不到」 |
| 2 | cloudflare pages custom domain not working 522 | CF 官方 docs + CF Community ×2 + witch.work 个人博客 + answeroverflow = **3/5 UGC** | **可打** | **P0**。⚠️ 与已发 `vercel-custom-domain-ssl-not-working` 同症状换平台，须按平台切分。差异化：CF 特有「只加 DNS CNAME 必 522，必须走 Pages 面板 Add custom domain」 |
| 3 | send download link after payment digital product no backend | dev.to ×2（同一作者，AI 味重）+ tmdm 镜像 + wpsmartpay + vellir = **2/5 可打 + 2/5 厂商** | 边缘可打 | **P1（affiliate 位最好，遗留池）**。承接 `lemon-squeezy-checkout-astro-static-site`；只讲交付不讲收款 |
| 4 | how to price a digital product for the first time | 60minuteapps + flows4 + dev.to + eaglesdigital + shegrowsvirtual = **5/5 小站（无大站）** | **可打** | **P1**。竞争最低、可开 monetize 簇第一篇。⚠️ 无 affiliate 落点，纯 AdSense/权威向 |
| 5 | vercel deploy success but site shows old version | Vercel Community ×2 + Vercel 官方 ×3 = 官方 3/5 | 边缘可打 | **P1**。症状全新（不撞 §4.1 已有 6 类）。差异化真因：`.vercel/output` 被误提交仓库导致永远走预构建产物（Vercel Community 实证）+ service worker + 三层缓存分流 |
| 6 | vibe coded app deployment failed / ai generated code broken | vibego.io + Railway 官方 + deploymyvibe.com + lowcloud.io + blog.vibecoder.me = **4/5 新兴垂直小站** | 可打（需窄化） | **P1**。受众完全对上（vibe coder），0 条传统 UGC 但有 4 个同级别新站。⚠️ 话题太宽，须窄化到单一症状，否则与 deploy 簇 13 篇内耗 |
| 7 | cloudflare pages nodejs_compat error deployment | CF Community + SO（高赞）+ radar.cloudflare.com + eastondev ×2 | 可打 | **P2**。差异化：dashboard 里输入 `nodejs_compat` 后按 Enter 会误选其他 flag（CF Community 实证）；`FinalizationRegistry is not defined` 需抬 compatibility date |
| 8 | astro environment variables not working import.meta.env undefined | SO ×2 + Astro 官方 ×2 + eastondev = 混合 | 不单开 | 与 #1 及 `vercel-environment-variables` 三方内耗，并入 #1 作章节 |
| 9 | cloudflare pages functions 500 internal server error | lobehub skill 页 + CF Community + Latenode 社区 + eastondev + CF 官方 | 边缘可打 | P2。根部与 #1/#7 重叠（env vars 未复制到 preview 分支、nodejs_compat 缺失），暂不单开 |
| 10 | astro sitemap not generating robots.txt | Astro 官方 ×2 + skillmd.ai + thatdevpro + GitHub Issue #6416 | 边缘 | P2。词太窄，流量上限低 |
| 11 | how to generate license keys for digital products without backend | toolsbox + generatorcollection + ud5 + conversionproplus（**4/5 工具站**）+ shipanjodder 个人博客 | 偏硬 | P2。可作为 #3 的姊妹章节（RSA 签名离线验签），不单开 |
| 12 | vercel build failed javascript heap out of memory | Vercel examples + community.vercel.com + vercel-ship + turbostarter + qasimcode 个人博客 | 边缘 | P2。官方 3/5 占位重 |
| 13 | vercel preview deployment environment variables not available | Vercel 官方 ×3 + edge-cases.com + env.dev | 放弃 | 官方占位重，符合 §2 |
| 14 | vercel domain already in use another project | Vercel 官方 ×4 + SO ×1 | 放弃 | 5/5 官方/厂商 |
| 15 | where to sell digital products without your own website | mediasaf + stgnx + resellready + checkoutpage + useclima = **5/5 厂商内容营销页** | 放弃 | 符合 §2「全是厂商内容营销页」 |
| 16 | paddle checkout integration astro static site no backend | SERP 被中文出海教程 + 完全无关内容（讯飞 Astron、CAT 工具）污染 | 放弃 | 无有效英文 SERP；且 Paddle 需 KYC/护照/地址证明，对新手受众门槛过高 |
| 17 | astro images not loading after deploy | devhide（SO 镜像）+ astro-aws + GitHub repro + eastondev + gitcode | 边缘 | P2。`base` 配置 + SSR imageService 两类，做完即窄 |

### ⚠️ 竞争格局观察（本轮新增，重要）

SERP 里反复出现同一批**同级别 2026 新站**，说明赛道已被专门玩家盯上：

- **eastondev.com（比邻）**：CF Pages / Astro 话题铺得最广，中英双版本，在候选 #1/#7/#8/#9/#17 的 SERP 里都出现。**最需要盯的同赛道对手。**
- **vibe coding 部署垂直矩阵**：vibego.io / deploymyvibe.com / blog.vibecoder.me / lowcloud.io —— 2026 年新起的一批站，专打 "vibe coded app won't deploy"。候选 #6 的 SERP 已被它们占满。
- **mrobles.work**：个人博客，CF Pages 环境变量两篇一手文，E-E-A-T 强。

结论：**护城河必须靠「一手实测 + 症状分流枢纽」**（站内 6 类症状互链），通用「部署失败合集」这类宽题已经打不动，会被垂直站以量取胜。

## 4.6 SERP 实测记录（2026-09-16 选题日，5 个候选）

已发 19 篇：**deploy 14 / payments 5 / monetize 0 / legal 0 / tools 0**。09-14 遗留池里的 CF Pages 环境变量已发，剩余候选本轮复测。

| # | 候选词 | SERP 前 5 实际构成 | 判定 | 结论 |
|---|---|---|---|---|
| 1 | how to sell a boilerplate / starter template as a solo developer | nuxttitle.vercel.app（自推广教程）+ dev.to ×2（AI Study Room 原文、creatoreconomy 向）+ jakeinsight.com（个人博客，带 Gumroad 2026 实测数字）+ tvglobal.world（no-code 向小站）= **5/5 小站个人博客，0 大站 0 官方** | **可打（本轮最软）** | ✅ **已发 2026-09-16**：`how-to-price-a-developer-template.md`（monetize 簇第一篇）。⚠️ 现有内容 4/5 是「创作者经济模板」（$17/$27/$47 卖 worksheet/course），**没有一篇讲开发者模板/boilerplate 定价**（只有 dev.to 那篇提了 ShipFast 等竞品名，未做费率测算）→ 缺口明确 |
| 2 | cloudflare pages custom domain not working 522 | CF 官方文档 ×2（docs + pages/get-started）+ CF Community ×2（**含官方 Team 成员给出的确切解法**）+ witch.work 个人博客 = **3/5 可打位** | **可打** | **P0**。同 09-14 判定。可验证事实链完整：① 手动加 CNAME 但未在 Pages 面板 Add custom domain → 必 522（CF 官方文档明写）② www 与 apex 必须**分别**注册 hostname（Community 实证）③ CAA 记录拦截证书签发（官方 Known issues）。⚠️ 站内域名类已有 4 篇，这是第 5 篇，必须严格按「平台 × 症状」切分 |
| 3 | vercel deploy success but site shows old version | Vercel Community ×2（**其中一帖给出确诊根因**）+ Vercel 官方 ×3（新 KB + examples + Academy）= 官方 3/5 | **边缘可打（较 09-14 有新料，可升 P1）** | P1。官方占位重，但 SERP 全是「去 dashboard 点 Purge」，**官方文档这轮新增了 CLI 命令族**（`vercel cache purge --type cdn` / `vercel cache invalidate --tag` / `vercel cache dangerously-delete` / `vercel deploy --force --prod`，`vercel httpstat` 为 beta，需 CLI v48.9.0+）——是新的、可验证的时间敏感事实。叠加 Community 一手根因「`.vercel/output` 被误提交 → Vercel 永远复用预构建产物」 |
| 4 | lemon squeezy license keys / deliver download after payment | lemonsqueezy.com 官方 ×2 + aitoolbox.hk 评测 + spectraforgeaudio 法务页 + rockxy.io 法务页 = **4/5 厂商/同类卖家页面** | **降级** | 从 09-14 的「边缘可打 P1」**降为 P2**。原词 SERP 已被厂商页占满，符合 §2。若要救，需换长尾（如 `lemon squeezy license key not working` / 离线签名验签），须另测 |
| 5 | send download link after payment digital product no backend | ⚠️ 本轮搜索被系统拦截，**无有效 SERP 数据** | 数据不足 | 与 #4 同簇，暂缓；下轮换词重测 |

### 本轮结论
- **优先补 monetize**（分类页仍是空的）：候选 #1 既是本轮最软 SERP，又能给 monetize 分类页填第一篇 + 承接 payments 簇 4 篇内链 + Lemon Squeezy affiliate 落点。→ **2026-09-16 已执行**，monetize 分类页不再是空页。
- 候选 #2 保留在池中作第二顺位（deploy 簇续命，但域名话题已偏饱和）。
- 候选 #3 的差异化已从「靠一个新根因」升级为「新 CLI 命令族」，可排 P1。

### #3 交付回顾（2026-09-16）—— 一手来源仍是最强差异化

`how-to-price-a-developer-template.md`：1687 词（正文，不含表格）/ 1794（含表格）、H2 ×7、无 H1、FAQ ×6、内链 7 个目标、外链 4（Vercel / Astro / Lemon Squeezy 定价页 / Gumroad 定价页）、OG 67KB；构建 30 页全过。

四把差异化武器：

1. **「一万美元级」的价格带表**：SERP 里 4/5 是创作者经济定价（$17/$27/$47），没有一篇给开发者模板的分层价格带（$39–$99 / $149–$299 / $299–$499）。带表里点名 ShipFast $199、supastarter 与 MakerKit $299 作为可核实锚点。
2. **固定费率的反向论证**：用 Lemon Squeezy 官方页的 5% + 50¢ 算出「$19 → 7.6%、$199 → 5.3%」的有效费率表，再折算成「凑够 $1,000 需要卖几份」（53 / 21 / 11 / 6）。SERP 现有内容只讲百分比，没人换算成份数。
3. **反向观点（价格越低支持成本越高）**：主流创作者经济建议是「没受众就定低价」，本文给出反论——便宜货吸引上下文更少的买家，每美元支持成本更高，低价把产品变成兼职。
4. **主动标注数据不确定处**：Gumroad 的 10% + 50¢ 是否含卡费，第三方拆解互相矛盾 → 正文与 FAQ 都写明「以 Gumroad 官网为准，别信博客，包括这篇」。这条符合 CLAUDE.md 的事实红线。

可复用教训：**价格/费率类文章的护城河 = 把官方费率页的原始数字自己算一遍**（有效费率、份数、临界点），而不是复述同题材博客的百分比。与第 17 篇「官方示例已过时」、#1 的「官方 Version History」同一打法：**先去官方页抓原始参数，再自己算**。

## 4.7 SERP 实测记录（2026-09-18 选题日，8 个候选）

已发 20 篇：**deploy 15 / payments 5 / monetize 1 / legal 0 / tools 0**。查重：Netlify 仅在 `client-side-routing-404`（9 次）与对比文（10 次）出现，**无 Netlify 主攻文章**；`exit code` / `522` / `license key` 均无专题（license key 仅在 checkout 文与 MoR 文顺带提及 3 次）。

| # | 候选词 | Google 前 5 实际构成 | 判定 | 结论 |
|---|---|---|---|---|
| 1 | cloudflare pages custom domain not working 522 | CF 官方（preview 域 llms-full）+ CF Community（**MVP 给出确切解法**）+ 掘金中文 + answeroverflow（CF Developers Discord 实证）+ witch.work 个人博客 = **3/5 UGC** | **可打** | **P0（本轮最软）**。同 09-14/09-16 判定，事实链完整：① 手动加 CNAME 但未在 Pages 面板 Add custom domain → 必 522（官方文档明写）② www 与 apex 必须**分别**注册 hostname（Community + answeroverflow 双实证）③ CAA 记录拦截证书签发（官方 Known issues）。⚠️ 域名类已 4 篇，这是第 5 篇，须严格按「平台 × 症状」切分 |
| 2 | netlify deploy failed / "build script returned non-zero exit code: 2" | Netlify 官方 troubleshooting-tips + **Stack Overflow（高赞，多答案）** + dodatech（AI 味教程）+ answers.netlify.com 官方 Support Guide + codegenes.net（AI 农场）= 官方 2/5 + UGC 1/5 | **边缘可打** | **P1（平台轮换）**。差异化不靠"更全"，靠**报错原文唯一**：`exit code: 2` 是 Netlify 专属字符串，Vercel 的 `vercel-build-failed` 不会报这个 → 与站内 6 类症状零内耗。官方 troubleshooting 页只讲 exit 128 与 warning-as-error，**没讲 exit code 2** ✅ **已发 2026-09-18**：`netlify-build-failed-exit-code-2.md`（全站第 21 篇） |
| 3 | lemon squeezy license key api generate validate | LS 官方 guide + 官方 API 参考 + hashhackers 个人博客 + eliteai.tools（AI 聚合）+ apievangelist（OpenAPI 聚合）= 官方 2/5 | **可打** | **P1（affiliate 落点最好）**。承接 `lemon-squeezy-checkout-astro-static-site`，只讲「付完款怎么把权限交到买家手里」。可挖的一手点：activate/validate/deactivate 是**免 API key 的公开端点**；官方示例里 `activation_limit: 1` 与 `activation_usage: 5` 自相矛盾（文档陈旧）；`instance.id` 必须落库否则无法 deactivate |
| 4 | how to get first customers for a developer template | dev.to ×2 + lovaround + dohost（主机商软文，夹带 VPS 推广）+ agilitypr（PR 公司内容营销）= **5/5 小站但 0 篇专讲开发者模板** | 可打 | **P2**。缺口存在（现有全是通用 SaaS 获客），但意图偏软、无报错型 urgency；且 monetize 刚开 1 篇，第二篇更适合做「交付」而非「获客」 |
| 5 | vercel deploy success but site shows old version | Vercel examples KB（官方）+ CSDN 中文 + solipsxu.xyz（**Vercel docs 镜像**，已完整收录 CLI 命令族）+ solutionfall（SO 镜像）+ Vercel Community（一手根因）= 官方/镜像 3/5 | **降级** | 从 09-16 的「P1 可升」**降为 P2**。⚠️ 关键变化：09-16 赖以差异化的**新 CLI 命令族已被官方收录成 KB 页**（`vercel cache purge --type cdn` / `cache invalidate --tag` / `dangerously-delete` / `deploy --force --prod` / `httpstat` beta），且被 docs 镜像站铺满 → 时间敏感优势消失。仅剩 Community 那条 `.vercel/output` 误提交根因 |
| 6 | vercel hobby plan commercial use | Vercel docs/plans/hobby ×3（含 graph 变体）+ vercel.com/terms + vercel.com/pricing = **5/5 官方** | **放弃** | 符合 §2「全是厂商/官方占位」。话题本身对 vibe coder 高价值，若要救须换长尾（如「Hobby 上能不能挂收款链接」），另测 |
| 7 | vercel bandwidth exceeded hobby plan what happens | Vercel docs/plans/hobby ×3 + temps.sh（**竞品自推广**，推 self-host 替代）+ hivebook.wiki（AI 农场）= 官方 3/5 + 竞品营销 1 | **放弃** | 官方占 3/5；且 SERP 出现竞品替代品内容营销，说明商业意图强、新站排不进 |
| 8 | do i need a privacy policy for my side project saas | privacypolicygenerator.info + lovaround + mylegalpal + termsfeed + launchadvisor = **5/5 法律文档生成工具站** | **放弃** | 符合 §2「全是厂商内容营销页」。legal 簇开簇失败，下轮须换非工具站角度（如「欧盟买家要发票怎么办」） |

### 本轮结论

- **遗留池 #1（CF Pages 522）保持 P0**，三条事实链两轮复测均成立，是最稳的一篇。
- **新增 #2 为平台轮换机会**：deploy 簇 15 篇里 Netlify 从无主攻，`exit code: 2` 这个报错原文与站内 6 类症状零重叠，是唯一不靠「更全」而靠「唯一」的差异化。
- **#5 的降级值得记一笔**：时间敏感型差异化（新 CLI / 新默认值）有保质期——官方文档一收录、镜像站一铺，优势就没了。以后做这类判断要顺带查「官方是否已出对应 KB 页」。

## 4.8 SERP 实测记录（2026-09-21 蓝海日，8 个候选）

已发 21 篇：**deploy 15 / payments 5 / monetize 1 / legal 0 / tools 0**。查重：`git push` / `deploymentEnabled` / `deploy hook PENDING` 站内 0 覆盖；`license key` 仍仅在 checkout 文与 MoR 文顺带提及；`522` 无专题。

| # | 候选词 | Google 前 5 实际构成 | 判定 | 结论 |
|---|---|---|---|---|
| 1 | cloudflare pages custom domain 522（**第三轮复测**） | answeroverflow（CF Developers Discord，**MVP Cyb3r-Jak3 给出确切解法并引用官方文档原句**）+ 掘金中文 + CF Community（Walshy 解答）+ farrosfr.com（个人博客，讲 www/apex 分别注册）+ CF Community（**CF Team janik1 实证**）= **5/5 UGC，官方 0/5** | **可打** | **P0，三轮复测中最软的一轮**（09-14 与 09-18 均为 3/5，本轮官方页连直接占位都没有，只被引用）。事实链三条依旧成立，且本轮多两条新料：① CF Team 明确要求「**先删掉你自己建的 www 记录**，再到 Pages 面板 Add custom domain」——手动加 CNAME 反而坏事，这是官方实证 ② NuxtHub / preview 环境场景：先 Add custom domain 再改 branch alias 才能生效 |
| 2 | vercel git push not triggering deploy / auto deploy stopped | Vercel 官方 KB ×2（含 staging 镜像）+ lilting.ch（**个人一手根因**）+ Vercel Community ×2（多人实证 + Leaderboard 解答）= 官方 2/5 + UGC 3/5 | **可打** | **P1（症状全新）**。站内 7 类症状全是「部署了但坏了」，**没有一类是「push 了根本没部署」**——枢纽缺口。差异化点：① 官方 KB 明写「反复手动 redeploy 排查会耗尽 Hobby 100/day 限额，反而复现症状」（反直觉）② `git config user.email` 与 Vercel 账号不匹配 → **静默跳过**，dashboard 什么都不显示，只有 CLI 才报错 ③ `github.enabled: false` 与 `git.deploymentEnabled: false` 新旧两种写法 ④ deploy hook 返回 `{"job":{"state":"PENDING"}}` 但永不落地，绕过办法是走 `/v13/deployments` API ✅ **已发 2026-09-21**：`vercel-git-push-not-triggering-deploy.md`（全站第 22 篇，承接症状分流表前置环节） |
| 3 | lemon squeezy license key api tutorial（开发者侧） | LS 官方 guide + LS 官方 API 参考 + claude-plugins.dev（AI 聚合）+ npm `lemonsqueezy-license-manager` README + lmsqueezy/lemonsqueezy.js GitHub wiki = 官方 2/5 + 包/仓库文档 2/5 + 聚合 1/5 | **可打** | **P1（affiliate 落点最好）**。前 5 **零独立博主教程**，全是官方与包文档。可用一手点：activate/validate/deactivate **免 API key**（官方 sk 注释明写）；官方示例里 `activation_limit: 1` 与 `activation_usage: 5` 自相矛盾（文档陈旧）；`instance.id` 不落库则无法 deactivate；必须校验 `meta.store_id/product_id` 否则别家产品的 key 能解锁你的 app |
| 4 | send download link after payment digital product no backend（重测） | dev.to ×2（**同一作者，AI 味**）+ PayLink（厂商）+ tmdm.cn（dev.to 机翻镜像）+ PayRequest（厂商）= 厂商 2/5 + AI 农场 2/5 | **边缘可打** | **P1（有一手反驳点）**。⚠️ 排名前 2 的教程都教读者把 **Cloudinary API Secret 写进浏览器**（`btoa('API_KEY:API_SECRET')`）或**用 `?success=true` 当支付凭证**（任何人加个 query 就能白嫖下载）——可直接反驳。承接 `getting-paid-without-stripe`（怎么收）与 `lemon-squeezy-checkout-astro-static-site`（怎么接），本篇只讲「付完款文件怎么到买家手里」 |
| 5 | cloudflare pages build failed | CF 官方 docs ×2（含两个 preview 镜像）+ 官方 llms-full + 官方 git-integration troubleshooting + Stack Overflow = **官方 4/5** | **放弃** | 符合 §2「全官方占位」。且唯一可打的 SO 症状 `Output directory "dist/..." not found` 与 `vercel-build-failed` Cause 4 重叠 |
| 6 | netlify forms not receiving submissions | Netlify 官方 ×3（forms troubleshooting / setup / FAQ）+ 官方 2017 blog + Stack Overflow = **官方 4/5** | **放弃** | 官方占位重；且 Netlify Forms 属平台专属功能，与我们「部署 + 收款」主线偏离 |
| 7 | lemon squeezy license key not working（§4.7 #3 的换词尝试） | kit-maker（**卖家给买家的帮助页**）+ LS 官方 ×2 + autodocguide（卖家文档）+ negativelabpro 论坛（**买家求助**）= 卖家页 2/5 + 官方 2/5 + 买家 UGC 1/5 | **放弃** | 🔴 **重要：换长尾后意图错位。** 搜 `license key not working` 的人是**买了软件激活不了的买家**，不是要给自家产品加验证的开发者。原词（#3 `license key api tutorial`）才是开发者意图，别再往「not working」方向换词 |
| 8 | where to sell developer boilerplate / marketplace 2026 | dev.to（AI Study Room 转载）+ SprukoMarket + SellRamp + ScriptRipple + CheckoutPage = **4/5 平台自推广 + 1 AI 农场** | **放弃** | 符合 §2「全是厂商内容营销页」。且 dev.to 那篇的费率数字（ThemeForest 37.5–50% / Creative Market 30% / Gumroad 5–10%）与已发 `how-to-price-a-developer-template` 高度重合 → 内耗风险 |

### 本轮结论

- **遗留池 #1（CF Pages 522）第三轮复测，从 3/5 UGC 升到 5/5**，官方页退出直接占位 → 目前全池最软。但站内域名类已有 4 篇，这是第 5 篇，仍须严格「平台 × 症状」切分。
- **新增 #2 是枢纽缺口**：`vercel git push not triggering deploy` 对应「静默不部署」，是站内症状分流表**唯一没覆盖的前置环节**——现有 7 篇全部假设「部署已经发生」，push 没触发的读者一篇都接不住。
- **#7 的失败值得记一笔（新规则）**：换长尾能降低竞争，但**也可能换掉意图**。以后换词前后必须对比「搜索者身份」——同一个产品，卖家搜的和买家搜的是两套完全不同的词，写错方向等于白写。

### 站点结构提醒（2026-09-21）

deploy 已占 15/21（71%），连续 3 篇新文都是 deploy。按 §7.1，若继续只发 deploy，分类失衡会拖慢 AdSense 申请（需 25–30 篇且结构合理）。**下一轮建议优先 #3（payments）或 #4（payments/monetize）**，除非 #2 的枢纽缺口更急。

## 4.9 SERP 实测记录（2026-09-23 选题日，3 个候选）

已发 22 篇：**deploy 16 / payments 5 / monetize 1 / legal 0 / tools 0**（deploy 占 73%，连续 4 篇新文都是 deploy）。本轮按 §4.8 结构提醒，**只对非 deploy 方向做实测**。查重：`license key` 仍仅在 checkout 文与 MoR 文顺带提及 3 次，无专题；`522` 无专题（遗留池）。

| # | 候选词 | SERP 前 5 实际构成 | 判定 | 结论 |
|---|---|---|---|---|
| 1 | lemon squeezy license key api generate validate | hashhackers 个人博客（泛讲 LS 全流程）+ **usertourkit（SaaS 产品自推广，唯一真讲 License API）** + eliteai.tools（AI 聚合）+ apicostcalc（费用工具站）+ make community（论坛帖）= **官方 0/5、独立博主一手教程 0/5** | **可打** | **P0（本轮最软，affiliate 落点最好）**。可挖的一手点：① activate/validate/deactivate 是**免 API key 的公开端点**（usertourkit 也提到，需再深挖）② 官方示例 `activation_limit: 1` 与 `activation_usage: 5` 自相矛盾（文档陈旧）③ `instance.id` 不落库则无法 deactivate ④ **必须校验 `meta.store_id/product_id`**，否则别家产品的 key 能解锁你的 app ⑤ validate 响应含买家邮箱/订单号，直接透传给前端是隐私泄漏，需裁剪字段 ✅ **已发 2026-09-23**：`lemon-squeezy-license-key-api.md`（全站第 23 篇） |
| 2 | send download link after payment digital product no backend | dev.to ×2（**同一作者，且明确教 `btoa('API_KEY:API_SECRET')` 放进浏览器** + 用 `?success=true` 当支付凭证）+ PayLink（厂商）+ PayRequest（厂商）+ davidutke 个人博客（Google Drive 公开链接法）= 厂商 2/5 + 弱个人站 3/5 | **可打** | **P1（差异化最硬：反驳型）**。两条可直接反驳的安全硬伤：① 把 Cloudinary **API Secret 写进前端** = 任何人 F12 就能拿到全库读写权限 ② 用 `?success=true` 判断是否付款 = 任何人手加 query 就能白嫖下载。承接 `getting-paid-without-stripe`（怎么收）与 `lemon-squeezy-checkout-astro-static-site`（怎么接），本篇只讲「付完款文件怎么到买家手里」 |
| 3 | EU VAT / MoR 后要不要自己注册 VAT 并开票（**legal 开簇第二次尝试**） | 词 A「EU VAT digital products sole trader」：eubiztools ×2 + vattoolkit + 1stopvat + linkdash = **5/5 税务 SaaS/工具站**；词 B「MoR do I still need VAT registration invoice」：inflowpay（MoR 服务商自推广）+ nsaccounting（会计所）+ sumup（POS 厂商）+ gov.uk（官方）+ **中文税务局页面（地域污染）** | **放弃 ×2** | 🔴 **结论：legal 簇不能用税务角度开簇。** 两次实测一致——税务词的 SERP 被会计所/报税 SaaS 内容营销占满，且这类话题 E-E-A-T 门槛最高（作者非税务从业者，写错有实际风险）。下轮换非税务角度再试（退款政策 / ToS），若仍失败则接受 legal/tools 暂空，不硬填 |

### 本轮结论

- **#1 与 #2 都是非 deploy，都能补结构失衡**，且 affiliate 落点分别是 Lemon Squeezy License API 与文件交付工具，符合 §3 的 Tier 2 打法。
- **#1 更软**（官方 0/5 + 零独立博主教程），**#2 差异化更硬**（有可反驳的安全错误）。若今天只写一篇，优先 #1；若写两篇，#1 + #2 组合正好补齐 payments 簇「接了支付 → 付完怎么交付 → 怎么验权」的完整链路。
- 🔑 **新规则（本轮新增）**：E-E-A-T 门槛要跟 SERP 竞争分开判。**税务/法务/医疗类即使 SERP 软也不能写**——写错的代价是读者真的去照做并被罚，且作者无资质背书。此前 §4.5 #16（Paddle 需 KYC）与 §4.7 #8（隐私政策工具站）各有各的失败原因，本轮把「专业资质门槛」单列为一条独立否决项。

## 4.10 SERP 实测记录（2026-09-28 蓝海日，6 个候选）

已发 23 篇：**deploy 16 / payments 6 / monetize 1 / legal 0 / tools 0**（deploy 占 70%）。本轮继续按 §4.8 结构提醒约束，**只对非 deploy 方向做优先实测**，遗留池两个 deploy 候选仅复测。

查重：`webhook` 在 5 篇顺带提及（LS checkout / LS license key / CF env vars / git-push / how-to-price）但**无专题**；`adsense` 仅对比文提及 1 次、`ads.txt` 全站 0 覆盖；`522` 全站 0 覆盖；`download link` 仅 license key 文提及。

| # | 候选词 | 前 5 实际构成 | 判定 | 结论 |
|---|---|---|---|---|
| 1 | lemon squeezy webhook not firing / signature verification（**新**） | Hookmetry（webhook SaaS 内容营销）+ **Stack Overflow** + LS 官方文档 + **GitHub Issue ×2（lemonsqueezy-go #7 / lemonsqueezy.js #44）** + GitHub Gist（PocketBase Goja）= **UGC 4/8，前 5 内 UGC 3/5** | **可打** | **P0（本轮最软之一）**。承接 LS 两篇（checkout 接支付 → license key 验权），本篇补「付完款服务器怎么知道」这一环，payments 链路闭合。一手点：① 必须用 **raw body 字节**做 HMAC，框架 body parser（Express `json()` / Next App Router / Astro `request.json()`）重新序列化即失配 ② signing secret 是 `whsec_` 且**每个 endpoint 独立**，换 endpoint 不换 secret 必失败 ③ 返回非 200 → 官方最多重发 3 次，日志里表现为重复事件 ④ PocketBase Goja 引擎的 crypto 实现不兼容（Gist 实证）⑤ 本地调试需转发，官方 dashboard 可 replay 失败事件 |
| 2 | how to add google adsense to astro site（**新**） | intzzzero.dev（个人博客）+ deku.posstree.com（个人博客）+ **Google AdSense 社区论坛** + **Stack Overflow ×2** + GitHub Discussions（astro-paper，无人解答）= **5/5 UGC，官方 0/5**（adsense 官方帮助页排到第 10） | **可打** | **P0（本轮最软，monetize 开簇第二篇）**。SO 两条都是「代码加了但广告不显示」，GitHub Discussions 未解答 → 有明确未满足需求。一手点：① `ads.txt` 必须落在 `public/` 根且可公网访问 ② **Astro View Transitions 下切页广告不刷新**（Astro 专属坑，现有教程没讲）③ dev 环境必须不注入脚本，否则无效点击会封号 ④ 站点自己加过 CSP/CORS header（见 `cors-error-vercel`）会拦 `pagead2.googlesyndication.com` ⑤ 作者本人即将走 AdSense 申请（满 25–30 篇后），有一手流程经验 |
| 3 | send download link after payment no backend（**遗留，§4.9 #2 重测**） | Dodo Payments（厂商）+ PayLink（厂商）+ mctaba.com（个人博客，Paystack）+ Zapier（厂商模板）+ conversionproplus（个人博客，Shopify）= **厂商 3/5 + 弱博客 2/5** | **边缘可打** | **P1（保留）**。⚠️ 与 §4.9 那次实测构成不同（本轮厂商从 2/5 升到 3/5，新进 Dodo Payments），说明**这类词的商业占位在变重**——Dodo/PayLink 这类新品 MoR 正在用「自动交付」做 SEO。差异化仍靠可反驳的安全硬伤（Cloudinary API Secret 进前端 / `?success=true` 当支付凭证），但性价比已低于 #1 #2 |
| 4 | stripe webhook signature verification failed（**新，与 #1 对照测**） | Stripe 官方文档 + axonbuild（个人博客）+ webhooker.eu（**厂商**）+ tellmewhendown（个人博客）+ openwebhook.co（**厂商**）；第 6–8 位 HookSense / FixDevs / Buglyst **全是 webhook 工具站** = 官方 1/8 + 个人博客 2/8 + **厂商 5/8** | **边缘可打（不推荐）** | 🔑 **本轮最重要的一条对照结论**：同一个症状（webhook 签名失败），**Stripe 词的 SERP 已被一批 webhook SaaS 批量内容营销占位**（Webhooker / OpenWebhook / HookSense / Buglyst / Hookmetry），Lemon Squeezy 侧仍是原生态 UGC。**新规则：当某词的 SERP 出现 3 家以上同类 SaaS 工具站在做同一症状的 SEO 时，说明商业意图已起 —— 该避的是这个「症状 × 大平台」组合，换平台比换长尾更有效。** |
| 5 | cloudflare pages custom domain 522（**遗留，第四轮复测**） | CF Community ×2 + **CF 官方文档 ×2** + Hostinger（主机厂商）+ Stack Overflow + Reddit = UGC 4/8，官方 2/8 | **可打** | **P0 但本轮不优先**。事实链四轮成立（SO 那条明写「不要在 DNS 里手动建记录，要去 Pages 面板 Add custom domain」），仍是遗留池最稳的一篇。但域名类已有 4–5 篇、deploy 占 70%，**本轮继续让位给非 deploy** |
| 6 | refund policy for digital products（**legal 开簇第三次尝试，非税务角度**） | TermsFeed + freeprivacypolicy.com + dealindigital（弱博客）+ privacypolicygenerator.info + wpeka = **法律文档生成工具站 4/5 + 弱博客 1/5** | **放弃** | 🔴 **legal 簇两角度均失败（§4.9 税务 + 本轮退款政策）**，与 §4.7 #8（隐私政策工具站）三次一致：法律类词的 SERP 结构性地被文档生成工具站占满。**按 §4.9 结论执行：接受 legal / tools 暂空，不硬填**，把资源投到 payments / monetize |

### 本轮结论

- **#1（LS webhook）与 #2（AdSense + Astro）是本轮最软的两篇**，且都是非 deploy，正好各补一个失衡方向：#1 闭合 payments 的「接支付 → 通知 → 验权」链路，#2 让 monetize 从 1 篇变 2 篇。
- **#4 的对照结论要记住**：判断「能不能打」不能只看 UGC 条数，还要看**占位的是谁**。同为 webhook 签名症状，Stripe 侧被 5 家 webhook SaaS 围攻，LS 侧只有 1 家（Hookmetry）且还没进前 3 —— 差异不在词，在平台生态成熟度。
- **#3 的退化值得记一笔**：遗留候选的 SERP 会变。上一轮还能打的「边缘可打」词，两轮后厂商占位从 2/5 涨到 3/5。**遗留池每次复测都要重新判，不能沿用旧分级。**
- legal 簇按计划放弃第三轮尝试，下轮不再为 legal 单独出题，除非出现非工具站角度（如「平台要求你提供什么才能上架」这类程序性话题）。

### 本轮交付（2026-09-28）：`lemon-squeezy-webhook-not-firing.md`（第 24 篇，payments）

1506 词 / title 62 / desc 154 / OG 67KB / FAQ 6 条 / 出链 8 条（跨簇 4）。**未推送。**

⚠️ **差点写成内耗篇，值得记下来**：`lemon-squeezy-checkout-astro-static-site.md` Step 4 已用整节讲签名验证
（HMAC-SHA256 hex、raw body、Workers 的 Web Crypto 代码、safeEqual、200 重试、test_mode）。
新文若按「怎么验证签名」写就与它直接撞车。

**解法：同一功能按「集成 vs 排查」拆两篇，并用运行时划边界** —— checkout 文 = 集成 + Cloudflare Workers；
新文 = 排查 + Node/Express、Next.js（App + Pages Router）、Go，CF 只在症状分流表里内链过去。
文首放 5 类症状 → Cause 分流表，符合 §4.1。

**新规则（本轮新增）**：写新文前若站内已有文章覆盖同一功能模块，判重不能只看标题与关键词，
**必须打开该文看它的小节覆盖到哪一层**。报错类文章的边界要落在「运行时 / 症状」上，而不是落在「功能」上。

一手点（SERP 前 5 无人写）：① 官方 signing 示例的 `request.rawBody` 不是 Express 属性 → 裸 Express 里 `undefined`
→ `hmac.update(undefined)` 抛错 → 500 → 触发重试 ② Node `crypto.timingSafeEqual` 长度不等是 **throw** 不是 false，
把「签名失败」与「同一事件收 4 次」连成一条因果链 ③ Go SDK issue #7：hex 字符串与原始字节直接比较永远 false
④ 官方示例的 `throw new Error('Invalid signature.')` 会让伪造请求被重试 3 次 ⑤ 幂等要去重，但
`subscription_payment_success` 必须按 **invoice ID** 去重，按 subscription ID 会把第二次续费起全部静默丢弃。

回链 4 条（锚文本互不相同，含 1 条核心关键词）：checkout / license-key / cf-env-vars / how-to-price。

**遗留**：#2（AdSense + Astro，5/5 UGC 最软）未写，下轮可优先；#3（send download link）厂商占位仍在变重，
下次复测若厂商升到 4/5 就移出池子。

## 4.11 SERP 实测记录（2026-10-08 选题日，3 个候选）

已发 24 篇：**deploy 16 / payments 7 / monetize 1 / legal 0 / tools 0**（deploy 占 67%）。按 §4.8/§4.9/§4.10 结构提醒，**继续优先非 deploy**。9-28 之后未发新文，上轮遗留池原样保留，本轮复测（当日 DDG HTML 端点返回空页，改用通用 WebSearch 实时检索）。

| # | 候选词 | 2026-10-08 SERP 前 5 实际构成 | 判定 | 结论 |
|---|---|---|---|---|
| 1 | how to add google adsense to astro site | tutorialspoint（通用教程）+ tycp.xyz（中文通用）+ wikihow（通用大站）+ **adsterratech（Adsterra 竞品软文）** + **purpleads.io（PurpleAds 竞品软文）** = **Astro 专属教程 0/5，竞品广告网络软文 2/5** | **可打（理由变了）** | **P0（monetize 开簇第 2 篇）**。⚠️ 与 09-28 DDG 实测（5/5 UGC）构成不同：今日前 5 全是通用 AdSense 教程 + 广告网络竞品软文，**Astro 专属内容 0 条** → 缺口更明确而非更软。竞品软文出现 = 商业意图信号（值得写）。差异化点 SERP 全无：① Astro `<head>` 注入 vs 通用 HTML ② **View Transitions 切页广告不刷新** ③ `ads.txt` 必须落 `public/` 根 ④ 站点自有 CSP/CORS（见 `cors-error-vercel`）会拦 `pagead2.googlesyndication.com` ⑤ dev 环境不注入脚本否则无效点击封号。⚠️ 必须写 **Astro 专属角度**，不要写通用 AdSense 教程（会直接撞 wikihow/tutorialspoint） |
| 2 | send download link after payment digital product no backend（复测） | **dev.to 同一作者 ×2**（均教 `btoa('API_KEY:API_SECRET')` 写前端 + `?success=true` 当支付凭证，AI 味重）+ tmdm.cn（dev.to 机翻镜像）+ **paylink.systems（厂商）** + **hushlink.me（厂商）** = 厂商 2/5 + 同作者 AI 博客 3/5 | **边缘可打** | **P1（反驳型差异化最强）**。SERP 前 2 名的安全硬伤可直接反驳：① Cloudinary API Secret 写进浏览器 = 任何人 F12 拿全库读写 ② `?success=true` 当支付凭证 = 手加 query 白嫖下载。承接 `getting-paid-without-stripe`（怎么收）与 `lemon-squeezy-checkout-astro-static-site`（怎么接），本篇只讲「付完款文件怎么到买家手里」。⚠️ 厂商占位仍在轮替（PayLink/HushLink/Dodo/Zapier），商业意图明显，性价比低于 #1 ✅ **已发 2026-10-10**：`send-download-link-after-payment-no-backend.md`（全站第 26 篇，本地未推） |
| 3 | lemon squeezy affiliate program tutorial（新测） | userion.com（卖家自推广）+ fromzero.ai（卖家自推广）+ minsjohnfrancis.com（affiliate 营销博客）+ rekomi.com（LS 联盟 SaaS 竞品软文）+ docs.modr8.net（卖家自推广）= **5/5 卖家自推广页 + 竞品软文 + 营销博客** | **放弃** | 符合 §2「全是厂商内容营销页 → 放弃」。意图偏「拉人头/赚快钱」，与站点的「vibe coder 技术教程」不匹配；affiliate 落点更适合自然带进已有的 LS 单平台集成教程，不单开 |

### 本轮结论

- **#1（AdSense + Astro）已写**：2026-10-08 发布 `google-adsense-on-astro.md`（monetize 簇第 2 篇，全站第 25 篇）。monetize 失衡已补。Astro 专属五个一手点全部经官方/权威源核实：① `is:inline` 强制（否则 Astro 打包远程 URL 失败）② `public/ads.txt`→根 ③ View Transitions 切页广告消失→`astro:page-load` 重触发 ④ 站点 CSP 拦 `pagead2` ⑤ `import.meta.env.PROD` 门控避免自点击封号。出链 7（跨簇 6）/ 回链 4。
- **#2（send download link）已发**：2026-10-10 发布 `send-download-link-after-payment-no-backend.md`（payments 簇第 8 篇，全站第 26 篇，本地未推）。反驳型差异化经 10-10 复测仍成立（SERP 前 2 名仍教把 Cloudinary Secret 写进前端、用 `?success=true` 当支付凭证）；正确做法 = 无服务器函数做 HMAC 验真 + 限时预签名 URL + Lemon Squeezy MoR 零代码路径，自然带 LS affiliate。
- **#3（LS affiliate）放弃**：全卖家自推广页，意图错位。
- legal / tools 继续空着不硬填（§4.9 结论）。
- 🔑 **新观察**：同一个词（AdSense+Astro）在 09-28（DDG：5/5 UGC）与 10-08（WebSearch：通用教程+竞品软文）构成差异极大 —— **数据源不同（DDG vs Google）会显著改变 SERP 观感**，以后判「软不软」要同时看「是否有 Astro 专属缺口」而非只看 UGC 条数；且竞品软文出现是商业意图信号，反而说明该词值得写。

## 4.12 交付回顾（2026-10-10）：send-download-link-after-payment-no-backend.md（第 26 篇，payments）

已发 26 篇（含本地未推）：**deploy 16 / payments 8 / monetize 2 / legal 0 / tools 0**。payments 簇从第 7 篇升到第 8 篇，结构失衡继续缓解（deploy 仍占 62%）。

**SERP 复测（10-10）**：dev.to ×2（同一作者，AI 味重，明确教 `btoa('API_KEY:API_SECRET')` 写进浏览器 + 用 `?success=true` 当支付凭证）+ tmdm.cn（dev.to 机翻镜像）+ paylink.systems（厂商）+ hushlink.me（厂商）= 厂商 2/5 + 同作者 AI 博客 3/5。**反驳点未退化**——两个可反驳的安全硬伤仍稳稳占据前 2 名，没被厂商占位挤出池子。

**规格**：1558 词（去代码块）/ title 62 字符 / desc 154 字符 / OG 61KB / FAQ 6 条 / 无 H1 / 正文英文。

**内链（双向）**：出链 7 条老文，含跨簇 2（monetize/how-to-price-a-developer-template、deploy/cloudflare-pages-environment-variables-not-working）；回链 4 条（checkout / webhook-not-firing / license-key-api / getting-paid），锚文本互不相同，checkout 篇保留核心关键词「send download link after payment no backend」。

**防内耗边界**：只讲「付完款文件怎么到买家手里」（无服务器函数 HMAC 验真 + 限时预签名 URL + LS MoR 零代码路径），不回讲收款方式，避免与 `getting-paid` / `lemon-squeezy-checkout-astro-static-site` 内耗。

**校验**：`npm run build` 通过（36 页）；本地预览 `http://localhost:4321/` 返回 200；7 条出链目标页在 dist 全部存在（无 404）；10 个 H2 标题 id 全部正确生成（Astro 自动 slug，无手写锚点）。

**状态**：本地未推送（按 git 规范，推送前需用户确认）。

## 5. 已暂停（原清单）

| 原选题 | 原因 |
|---|---|
| Supabase vs Neon vs PlanetScale（#7） | 三方对比；改为写"Supabase 连 Vercel 单平台教程" |
| Paddle vs Lemon Squeezy（本次新提） | SERP 已被 2026 长篇对比文占满 |
| Gumroad vs Ko-fi vs Lemon Squeezy（本次新提） | 同上 |
| Vercel vs Netlify vs CF Pages | 已发布，保留（第一篇，不算数） |

## 6. 写作规范补充

- 每篇先做 §2 的 SERP 判别，把结果记到本文 §4 的「SERP 类型」列
- 报错类文章结构固定：症状截图/报错原文 → 3 个可能原因（按概率排序）→ 每个原因的修复代码 → 怎么验证修好了
- 文章内不放"我们下次对比 X 和 Y"这类预告，避免提前挂对比意图

## 7. 推页策略：GSC 复盘结论（2026-09-15）

### 7.1 触发条件：什么时候该停止写新文，转去推老文

8/3–9/12 的 40 天数据：点击 5 / 曝光 4,523 / 平均排名 50.7。表面看是"新站没起量"，实际是**曝光与回报错配**：

| 分组 | 页面数 | 曝光 | 占比 | 点击 |
|---|---|---|---|---|
| 平均排名 ≥50 | 5 | 3,536 | 78% | 0 |
| 平均排名 ≤35 | 5 | 806 | 18% | 5 |

**判据：当站内已有一批页面进入 10–35 名时，推页的期望收益高于发新文。** 新文平均要 30–60 天才积曝光，而这些页面离首页只差 1–3 页，曝光已经在那里，缺的只是排名。此时应把内容资源全部押在「已进 10–35 名」的页面上。

本轮触发的具体信号：
- `vercel-custom-domain-setup` 单篇占 2,424 曝光（54%）却排 53.3 → 典型大词陪跑，不指望它拿点击，改当内链枢纽用
- 全站 5 次点击全部来自排名 ≤35 的页面 → 排名是唯一门槛，不是词量

### 7.2 ⚠️ 平均排名是失真指标，别拿它做判断

8/28 之后连发 4 篇新文，新文初始排名差，会把站内平均排名拉低。**站内均值 50.7 不代表老文水平**——真实家底要看单页（`getting-paid` 11.4 / `llc` 23.9 / `ssl-not-working` 28.4 / `build-failed` 29.9 / `transfer-domain` 34.8）。以后复盘一律看单页排名分布，不看均值。

### 7.3 内链审计（2026-09-15 实测）

**关键发现：入链数与排名严重反相关。**

| 页面 | 平均排名 | 入链数 |
|---|---|---|
| getting-paid-without-stripe | 11.4 | **2** ← 最少之一 |
| do-i-need-an-llc | 23.9 | 4 |
| custom-domain-ssl-not-working | 28.4 | **1** ← 全站最少 |
| vercel-build-failed | 29.9 | 9 |
| transfer-domain-to-vercel | 34.8 | 7 |
| merchant-of-record | 71.0 | 10 |
| custom-domain-setup | 53.3 | **17** ← 最多 |

原因很清楚：内链多的页面是「枢纽型」宽词页（custom-domain-setup、deploy-first-app），它们的出链自然多；而报错类长尾页天然被孤立。**推页的第一动作就是给有排名的页面补编辑性入链。**

**审计口径（必须严格遵守）**：查编辑性入链要 grep `src/content/blog/*.md` **源文件**，不能用 `dist/`——dist 里每个页面都含模板卡片链接（文章标题 + `Read more`），grep dist 会把模板链接误报成编辑性入链。

### 7.4 补链位置的选择原则

本轮 8 条新增链接全部落在**语义相关的位置**，不堆在结尾的「Next steps」：

- **hub 页放到排错段而非结尾**：`custom-domain-setup` 的"When it doesn't work"段落里，`SSL errors after the domain resolves` 那条正是遇到 SSL 问题的读者会停留的地方 → 从这里出链到 `ssl-not-working`，比放在结尾"Next steps"精准得多。
- **优先补齐双向**：`getting-paid ↔ llc` 做成互链闭环，避免只有单向出链导致目标页拿不到锚文本权重。
- **锚文本用目标页的核心关键词**，不用 "click here" / "this article"。

### 7.5 🔴 锚点的正确用法（纠错，此前记录有误）

**Astro 默认就会给 heading 生成 id**（github-slugger 规则：转小写、去标点、空格转连字符；`ERR_TOO_MANY_REDIRECTS` 里的下划线保留）。所以文内 `](#slug)` 跳转是**可以用的**，此前"站内没装 rehype-slug 所以不要写锚点"的结论是错的。

两条硬规则：

1. **必须写自动生成的完整 slug，不能手写短名。** `[Cert error](#cert-error)` 是死链，因为实际 id 是 `cert-error-not-secure-on-your-domain`。
2. **markdown 不支持 `{#custom-id}` 语法**（需额外装 remark-heading-id 才支持）。写了不会生效，而且 `{#cert-error}` 会被**当成正文字符串渲染到页面上给读者看**——2026-09-15 在 `vercel-custom-domain-ssl-not-working.md` 发现 4 个 H2 标题中招，已修。

**校验锚点的正确姿势**（不要靠肉眼比对）：改完 `npm run build`，从 dist 的 HTML 里抽出所有 `href="#xxx"`，逐个 grep 页面里 `id="xxx"` 是否存在。20/20 全解析才算过。

## 4.13 选题日 SERP 实测与结论（2026-10-19）

- 实测 5 候选：adsense not showing / first customers boilerplate / cloudflare pages 522 / lemon squeezy payout / netlify preview not updating。
- 关键发现：`google-adsense-on-astro`（2026-10-08）已覆盖 AdSense 不显示全部 5 个 Astro 技术坑（is:inline、ads.txt、View Transitions、CSP、PROD gate），原定 A 方向（AdSense 不显示排查）与已发 100% 内耗，废弃。
- 改走 B：`get-first-customers-developer-template`（monetize 第 3 篇），开发者模板获客，与已发 `how-to-price` 零内耗、关键词不重叠，补结构失衡。
- B 落点：正文 1525 词（达标 1500–1800）、出链 8 篇老文（跨簇 6）、回链 3 篇（how-to-price / google-adsense-on-astro / lemon-squeezy-checkout，锚文本互不相同）、OG 已生成、构建 37 页通过、dist 链接零缺失。
- 候选结论：CF Pages 522 仍 P0 但让位非 deploy（deploy 已 62%+）；netlify preview 官方 3/5 放弃；lemon squeezy payout 边缘 P2（payments 已 8 篇）。
- 状态：本地已建未推（遵守 push 前口头确认）。

## 4.14 外链规范（2026-10-19 确立）

- 痛点：经验/教程类文章（获客、定价、复盘等）初稿容易只用站内链接、**零外链**，缺"引用出处"可信度锚点，对 E-E-A-T 不利。
- 规则：**每篇经验叙事文须含 2–3 条真实外链**——1 条一手实证帖（dev.to / Indie Hackers 等真实 case study，须与文中数据逐字对应）+ 1–2 条社区（Indie Hackers 社区站 / 相关 subreddit 如 r/Supabase、r/expo）。
- 硬约束：外链 URL **必须真实可访问**，写前先 WebSearch 确认，**禁止编造 404 链接**；锚文本用描述性短语，不堆砌。
- 实例：`get-first-customers-developer-template`（2026-10-19，monetize 第 3 篇）初稿 0 外链，后补 4 条：dev.to cold-start 实证帖（内容逐字对应文中 5 bets / CAC / 时间线）+ r/expo + r/Supabase + Indie Hackers 社区。报错类技术文不强制。

## 4.15 选题日 SERP 实测与交付（2026-10-21）

已发 29 篇：**deploy 16（55%）/ payments 10（34%）/ monetize 3 / legal 0 / tools 0**。deploy 已从 73% 回落，「让位红线」不再触发；本轮仍优先非 deploy。

| # | 候选词 | 2026-10-21 前 5 实际构成 | UGC | 判定 |
|---|---|---|---|---|
| 1 | cloudflare pages custom domain 522 | CF 官方(中文镜像) + xbkjz.cn(个人博客) + 掘金 + Stack Overflow + CSDN | 4/5 | **P0 可打**（英文 SERP 近空白；四轮验证最稳，仍未写） |
| 2 | adsense low value content rejected | Google 官方 + AdSense 社区 ×1 + wordpressadapproval.website ×3 | 1/5 | **边缘可打**（SERP 被单一低质代理站占 3 席；未过 ≥2 UGC 硬线，须靠一手技术角度差异化） |
| 3 | lemon squeezy payout not received | tryorbye 聚合 + Trustpilot + owelet + BBB + passivekit | 2/5（全是投诉页） | **弃/P2**（意图是「靠不靠谱」，与教程意图错配；payments 已 10 篇） |
| 4 | paddle payout not received | Paddle 官方 ×2 + 10100 + labanph(padala) + help.peddle.com | **0/5** | **弃**（被 padala / Peddle 同音词污染，意图错配） |

**决策**：SEO 推荐 #1，用户选 #2（补 monetize 空薄 + 换赛道）。#1 保持 P0 遗留，下轮仍可首发。

**#2 的差异化核心（关键发现）**：Google 词表对 low value content 的官方定义**很窄**——「难以理解且对用户无价值的内容（例如填充文本或 Lorem ipsum）」，并非博客圈通行的「少于 600 词」。政策条款实际覆盖四类：无发布商内容/低价值内容、建设中、仅用于提示导航、自动生成无编辑。据此把文章从「通用 checklist」改为「URL 存在理由审计」，并引 Search Central 的 Who/How/Why 自评框架。

**交付**：`adsense-low-value-content-rejected.md`（monetize 第 4 篇）
- 正文 1542 词（去代码块；达标 1500–1800）、title 54 字符、description 153 字符。
- 内链 7 条（/about/ + 6 篇老文，含跨簇 payments ×2；dist 落点零 404）。
- 外链 4 条，全部实测可访问：Publisher Policies 10502938、词表 10563033#low-value-content、Search Central helpful content、AdSense 社区 thread 461239165。
- 回链 4 篇，锚文本互不相同：google-adsense-on-astro / getting-paid-without-stripe / how-to-price / get-first-customers。
- OG 67KB（≤100KB）、构建 38 页通过、BlogPosting + BreadcrumbList + FAQPage 三类 schema 齐全。
- 本篇是 10-21 schema 模板升级后的第一篇，无需额外处理即自动带 Article/Breadcrumb。
- 状态：本地已建未推（遵守 push 前口头确认）。

## 4.16 选题日 SERP 实测与交付（2026-10-28）—— LS/MoR 赛道判定饱和

已发 30 篇：**deploy 16 / payments 10 / monetize 4 / legal 0 / tools 0**。本轮一次测 11 个候选，**9 个判死**，结论比以往任何一轮都负面，但它省下的是后面 8 篇的无效劳动。

| # | 候选词 | 2026-10-28 前 5 实际构成 | 判定 |
|---|---|---|---|
| 1 | cloudflare pages custom domain **522** / not working | CF 官方 Debugging Pages 文档已覆盖 CAA、Access 阻断 acme 验证、Page Rule Cache Everything、改 DNS Only 四类根因 + Known issues 占 2 席 | ❌ **判死（推翻四轮 P0）** |
| 2 | paddle checkout nextjs | Paddle 官方 starter kit 占 4/5 | ❌ 官方通吃 |
| 3 | polar.sh checkout nextjs | Polar 官方 **5/5**（官网 + docs ×2 + integrate + mintlify 镜像），且适配器一行代码 | ❌ 官方通吃 + 无教程空间 |
| 4 | lemon squeezy alternative | Creem 自家软文占 2 席 + tolodora/statpit/affonso；**SERP 内对既有事实的错误表述**（误称 Paddle 收购 LS） | ❌ 竞品软文红海 |
| 5 | migrate from gumroad to lemon squeezy | migratingto.dev + 3 篇对比文 | ❌ 对比红海 |
| 6 | how to sell license keys desktop app | 5/5 MoR 厂商软文（Fungies 同篇占 2 席） | ❌ 厂商内容营销占领 |
| 7 | lemon squeezy discount code checkout link | 工具页 + 个人 note + **优惠券聚合站（意图污染：搜的人在找折扣码）** | ❌ 意图错配 |
| 8 | lemon squeezy store approval rejected | checkoutready（申诉工具站）+ Trustpilot 1 星 + HN Ask + tinyforestlabs 一手 | ❌ 意图是投诉/申诉；且本站无被拒一手经历（E-E-A-T 否决） |
| 9 | lemon squeezy license validation supabase | Supabase 官网 + make 社区（含完整 Worker 代码）+ **2 条隐私政策页**（SEO 噪音） | ❌ 词量极小 |
| 10 | lemon squeezy license key activation limit exceeded | **5/5 卖家自建帮助页**（snapback / kitmaker / masteriyo / tontontools / xeroqode） | △ **卖家侧 0 条**，可写但词量仅数百 |
| 11 | black friday digital products | 4/5 营销博客 + GitHub awesome 聚合（讲"选哪种促销"） | △ 红海，但**执行层 0 条** |

### 🔴 本轮最重要的两个判断

1. **`cloudflare pages 522` 从 P0 直接判死。** 四轮（10-08 / 10-21 及更早）一直把它标「英文 SERP 近空白、最稳遗留」。今天实测真相是：**官方 Debugging Pages 文档已经把四个根因全写完了**，前 5 里三条是官方文档的不同镜像（甚至带 `:2087` / `:8443` 端口的镜像站）。这正是 10-21 §3 修正判据里「单一答案页通吃全部原因 → −3」的典型，之前四轮都只看了「有没有低 DR 站」，没看「官方是否已通吃」。
2. **Lemon Squeezy / MoR 词族已系统性饱和**，占领者分三类：① 官方文档 ② MoR 竞品内容营销（Creem、Polar、Dodo、Fungies、PayRequest、Eden 都在写）③ AI 生成聚合站。**10-21 定的「LS 待写 8 篇」清单需整体重评**，其中 #6 api rate limit 429、#8 license validation supabase 属于 #9 同类（词量极小），#1 activation limit 只剩卖家侧角度可写。

### 本轮交付：`lemon-squeezy-black-friday-discount.md`（monetize 第 5 篇）

选它是因为它是 11 个候选里唯一满足「商业意图 + 多步骤 + 前 5 存在明确内容缺口 + 有时间窗口」四项的：

- **时间窗口**：黑五 2026-11-27、Cyber Monday 11-30（经 eden.so 二次核实）。新文需 3–4 周积曝光，10-28 发布正好卡住。
- **SERP 缺口**：前 5 全在讲"选哪种促销类型/折扣打多深/邮件节奏"，**0 条讲后台怎么配**——`starts_at` / `expires_at` 的 UTC 陷阱、`status: draft` 作为熔断开关、`duration: once|repeating|forever` 对订阅 ARPU 的影响、`checkout%5Bdiscount_code%5D` 的编码。
- **差异化全部来自官方字段表**（`docs.lemonsqueezy.com/api/discounts/the-discount-object` 逐字段核对，非二手转述）。
- 规格：正文 1797 词（去代码块）/ title 47 字符（渲染后 60，带品牌）/ desc 145 / FAQ 6 条 / OG 60KB / 无 H1。
- 内链：出链 7（payments 4 + monetize 2 + **deploy 跨簇 1**）；回链 4，锚文本互不相同：how-to-price（"running a timed sale instead of a permanent price cut"）/ get-first-customers（"Lemon Squeezy Black Friday discount"，保留核心词）/ checkout-astro（"how to put a discount code in a Lemon Squeezy checkout link"）/ test-mode-local（"creating and testing a scheduled discount"）。
- 外链 3 条，均实测可访问：LS Discount Object 官方、remkusdevries（`checkout%5Bdiscount_code%5D` 原始出处）、eden.so（2026 黑五日期 + "促销必须写清时区"）。
- 校验：构建 39 页通过；正文 7 条内链在 dist 零 404；8 个 H2 自动 id 与模板目录锚点全部解析；BlogPosting + BreadcrumbList + FAQPage 齐全。
- 状态：本地已建未推（遵守 push 前口头确认）。

### 防内耗边界

本篇只讲「促销的时间控制与折扣参数」，不重讲收款方式（getting-paid / stripe-not-available）、不重讲 checkout 嵌入（checkout-astro）、不重讲 API 字段用途（license-key-api）。与 `how-to-price` 的边界：**那篇讲"定多少"，本篇讲"什么时候、以什么方式临时打折，以及怎么准时收回"**。

### 下轮方向（替代已死的 LS 清单）

1. **tools 簇开簇**：手续费**反算器**（"我要净收 $30 该定价多少"），绕开对比文红线，同时解决 11 周 0 外链的结构问题。
2. **卖家侧 license 自助门户**（#10 的唯一可写角度）：前 5 全是卖家给客户写的帮助页，教卖家怎么搭的教程为 0。
3. **Track A 优先于新文**：改 8 篇有展示低 CTR 的标题，收益高于第 32 篇（见 traffic-breakout-plan §1.2）。

---

## §4.17 tools 簇开簇 · 手续费反算器（2026-10-28 执行）

### 决策

站点 11 周 **外链数为 0**，这是比「第 32 篇文章」更紧的瓶颈。工具页是唯一能自然吸链的资产（别人引用计算器，不引用观点）。因此把 tools 从 0 篇的空簇，改成**一个可交互计算器**，不是文章。

### 绕开对比红线的做法

不做「LS 与 Paddle 谁更便宜」（那是 X-vs-Y 对比文，DR 低必输），做**反算**——「我要净收 $30，该定价多少」。实测现有 reverse fee calculator **全部是 freelancer / Stripe 发票方向**，**没有一个处理 MoR 的税基问题**。这是唯一且干净的缺口。

### 算法内核（已用官方示例反推验证）

```
fee  = pct × (taxInclusive ? price × (1 + taxRate) : price) + fixed
price = (net + fixed) / (1 − pct × (taxInclusive ? 1 + taxRate : 1))
```

**验证锚点**：Lemon Squeezy 官方示例 —— $20 卖给法国买家（20% VAT），实际收 $24.00、费 $2.06、卖家净得 $17.94。用上式反推 17.94 → 得回 20.00。其他计算器全错在「拿税前价 × 费率」。

### 费率数据（2026-10 从各家定价页读取，存于 `src/data/fees.ts`）

| 平台 | 费率 | 附加费 | 税基 |
|---|---|---|---|
| Lemon Squeezy | 5% + 50¢ | 国际卡 +1.5%、PayPal +1.5%、订阅 +0.5%（**可叠加**） | 含税总额 |
| Paddle | 5% + 50¢ | 无 | 含税总额 |
| Polar | 5% + 50¢（Starter） | 国际卡 +1.5% | 含税总额 |
| Gumroad | 12.9% + 80¢ | 无 | 含税总额 |
| Stripe 直连 | 2.9% + 30¢ | 国际卡 +1.5%、换汇 +1% | 含税总额 |

页面允许读者覆盖百分比与固定费——费率会漂，预设只是起点不是真理。

### 交付物

- `src/pages/tools/fee-reverse-calculator.astro`（37KB，正算/反算双向 + 附加费叠加 + 税率敏感性表 + 跨平台对照表）
- `src/pages/tools/index.astro`（tools 分类落地页）
- `src/data/fees.ts`（费率数据 + `RATES_VERIFIED = "October 2026"`）
- 导航新增 Tools 项、首页新增工具入口、OG 图 `og-tools-fee-reverse-calculator.jpg`（57KB）

### 编辑性入链（3 条，锚文本互不相同）

- `how-to-price-a-developer-template` → "the reverse fee calculator"
- `merchant-of-record-vs-payment-processor` → "see what that does to a target take-home"
- `lemon-squeezy-black-friday-discount` → "what did it leave you after the fee"

### schema

BreadcrumbList（Home > Tools > 工具页）+ **WebApplication**（含 `offers: $0`、`featureList`、`publisher`）+ FAQPage（6 问）。文章页用 BlogPosting，工具页用 WebApplication —— 不要混用，否则 Google 可能按文章富结果处理。

### 校验

构建 41 页通过；全站 **0 个内链 404**；sitemap 含 `/tools/` 与工具页；headless Chrome 实测 7 个场景（默认态、加国际附加费、加 20% VAT、切 Gumroad、切正算模式、净收 $100、净收 $30）数值全部正确。

### 已知遗留

- `how-to-price-a-developer-template` 正文 **2060 词**（本轮之前就是 1997，属历史超限）。本轮只加 63 词做内链，未扩写。后续若要统一规格需单独压一次，压缩会动已发布内容，不在本轮范围。
- 工具页文案是英文，未做 i18n。

---

## §4.18 选题日 SERP 实测与交付（2026-11-09）—— 跳出 LS / MoR，转向 Astro 脚本生命周期

站点状态：33 篇（deploy 16 / payments 12 / monetize 5）；11-02 完成 AdSense 复审前整改（32 篇重写 / 纠错），11-04 发布 `stripe-payment-link-astro-static-site`。本轮实测 11 词，**8 判死、3 可打**。

### 一、二次确认 LS / MoR 词族饱和（10-28 §4.16 结论成立）

| 候选词 | 前 5 构成 | 判定 |
|---|---|---|
| lemon squeezy activation limit exceeded | 5/5 卖家给买家的帮助页（开发者侧 0 条） | △ 降 P2，词量仅数百 + 意图错配 |
| lemon squeezy subscription payment failed / dunning | 对比站占 2 席 + 聚合 + 买家页 + Strapi FAQ 已写全 | ❌ |
| lemon squeezy refund webhook | 厂商 recipe + 中文镜像 + skill 聚合 + npm 文档 + 对比文；与站内 webhook-not-firing / Paid Download Lab 双重内耗 | ❌ |
| lemon squeezy customer portal | ethelab + apiscout 两条开发者教程已覆盖 | ❌ |
| stripe payment link success url | Stripe 官方 **5/5**（含多语言镜像）；且 11-04 新文内耗 | ❌ |
| ads.txt not found adsense | Google 官方 ×2 + WP 通用教程 ×3；google-adsense-on-astro 已覆盖 | ❌ |
| adsense reapply after rejection | 5/5 检查工具站 / 代理站（wordpressadapproval 占 2 席），0 UGC；复审结果未出 | ❌ |
| how to accept payments on static site no backend | 厂商软文 + AI 农场 3/5；与 getting-paid / stripe-payment-link 内耗 | ❌ |

### 二、两个新蓝海（判据：看专属缺口，不数 UGC 条数）

| 方向 | 前 5 构成 | 专属缺口 |
|---|---|---|
| **Cloudflare Web Analytics 零数据排查**（选它） | dev.to 一手 + CF Community + johal 3 分钟 AI 教程 + gmacario 个人博客 + 中文博客 = **3 条个人一手、官方 0 直接占位、大站 0** | 没人把「注入 / 拦截 / SPA 路由计数」按官方依据拆成按概率排序的三层；站内 0 覆盖且 `ga4Id` 仍为空 |
| 静态站付费墙边界 | flaviocopes / ceaksan / abovethehook / indiepub / template0 = **4/5 个人一手架构文** | 4 篇全讲「怎么搭整套 SSR」，没人回答「纯静态能不能 gate」（Tearsheet 明确写 No） |

⚠️ 数据源口径：本轮为通用实时检索，非纯 Google；按 §4.11，判「软不软」看有无专属缺口，不看 UGC 条数。

### 三、写前核实带来的关键修正

选题时假设「View Transitions 下 CF beacon 是否计数是无人验证的缺口」。写前逐页核实发现 **Cloudflare 有专门的 SPA 追踪文档**（`get-started/web-analytics-spa/`），明确列出 Soft Navigations API / Navigation API / patch `pushState` 三种自动机制及 `spa: false` 语法；FAQ 还写了 `no-transform`、CORS 主机名后缀匹配、CSP 的 `script-src` / `connect-src`、`/cdn-cgi/rum` 405 等真因。于是文章结构从「猜缺口」改成「按官方依据做三层排查」，并把官方声明与 dev.to / gmacario 的社区观察分开标注。

🔴 **补一条判据**：除了「官方是否单页通吃根因」，还要看「官方是否已有专门子页」。有子页不等于判死，但**必须先把子页读完再定差异化**，否则会写出官方已覆盖的内容，或误把「没人验证」当成事实。

### 四、交付：`cloudflare-web-analytics-not-tracking-astro.md`（monetize 第 6 篇）

- 规格：正文 **1707 词**（去代码块）/ title 46 字符（渲染 59，带品牌）/ desc 145 / FAQ 7 条 / OG 61KB / 无 H1 / 无 custom-id。
- 三类 schema 齐全（BlogPosting + BreadcrumbList + FAQPage），canonical 与 og:image 正确。
- 结构：症状原文 → 5 秒 curl 验证 → 三层原因（注入 / 拦截 / 客户端路由计数，按概率排序）→ 每层修复 → 五层验证表 → 边界 → 行动清单。
- 开头明确声明「documentation-based checklist，非本站在真实账户的实测」，所有行为断言挂官方链接；手动 Astro 组件标注 illustrative shape。遵守 11-02 整改红线。
- 外链 **7 个唯一 URL**（3 个 CF 官方 + 2 个 Astro 官方 + dev.to 一手 + gmacario 个人博客），全部实测可访问；CF Community 那条 403，弃用不引。
- 出链 **8 条**（全唯一、结尾斜杠），跨簇 **5 条**（deploy 3 + payments 2）。回链 **4 条**、锚文本互不相同：google-adsense-on-astro（"checking whether the analytics beacon reaches the HTML"）/ adsense-low-value-content-rejected（"Cloudflare Web Analytics not tracking on Astro"，保留核心词）/ get-first-customers（"verify the measurement layer first"）/ cloudflare-pages-env-vars（"another Cloudflare Pages setting that looks enabled but changes nothing"，跨簇）。
- 差异化：串起站内已有 3 篇 `astro:page-load` 实证（Lemon.js `Refresh()`、AdSense loader、Stripe 自定义元素），并**明确反着用** —— CF FAQ 规定每页只能有一个 snippet，beacon 不能照搬 rebind 模式。
- 分类决策：归 **monetize**（AdSense 簇延伸）。🔴 不归 tools（tools 下出现 content collection 文章会与手写 `src/pages/tools/index.astro` 同路径静默覆盖），不归 deploy（GSC 数据封盘）。
- 校验：`npm run build` 44 页；`check-site.py` **0 错误**（2219 处链接/资源、331 锚点）；本地 4322 预览新文 / monetize hub / tools 均 200。git 仅 6 个文件变更（1 新文 + 1 OG + 4 篇回链老文），OG 批量重生成未引入无关改动。
- 状态：**本地已建未推**（遵守 push 前口头确认）。

### 五、下轮方向

1. **静态站付费墙边界**（本轮 ★★★★ 未选）：前 5 全是一手架构文，缺口是「纯静态能不能 gate」，可当 payments 簇内链枢纽。写成架构教程需 lab，否则按「边界决策 + 官方导读」写并声明非实测。
2. **卖家侧 license 自助门户**（10-28 #10 唯一可写角度）：词量小，P2。
3. **Track A 仍是 ROI 最高的动作**：改 8 篇有展示低 CTR 的标题（traffic-breakout-plan §1.2），收益仍高于第 35 篇。

---

## §4.19 选题日 SERP 实测（2026-12-11，9 个候选，未定稿）

站点状态：38 篇（deploy 16 / payments 13 / monetize 6 / tools 1）。按 §4.8/§4.9/§4.18 结构提醒优先非 deploy、非 LS。数据源为通用实时检索（非纯 Google），按 §4.11 判「软不软」看专属缺口，不数 UGC。

| # | 候选词 | 前 5 实际构成 | 判定 |
|---|---|---|---|
| 1 | astro view transitions script not running after navigation | kon-carol 个人博客 + CSDN ×2 + php.cn + linpolly = **5/5 中文站，英文原创 0** | **可打（本轮最软）** |
| 2 | astro view transitions form submission / data-astro-reload | 与 #1 同批中文站，各讲 head/body、cleanup、表单 data-astro-reload | 并入 #1，不单开 |
| 3 | "is:inline" astro script not running | 同 #1，全部中文站 | 并入 #1 |
| 4 | vibe coded app security vulnerabilities checklist | vibecoded.ca + Forbes（DR 极高）+ sniffpup（扫描器厂商）+ saascity + agenticmakers = **大站/厂商 5/5** | ❌ 判死 |
| 5 | stripe chargeback dispute digital product seller | Stripe 官方 ×3（guides + docs + support）+ 10100 中文跨境站 = **官方通吃** | ❌ 判死 |
| 6 | astro static site paywall without backend | **第 1 位是本站自己**（已发 `static-site-paywall-no-server`） | ⏭ 已发，跳过 |
| 7 | google search console verify astro static site | Google 官方 FAQ + errsolved + trendyapayzeka + blogways + billionideas = **官方 1 + 个人一手 3–4** | 边缘可打（词量偏低） |
| 8 | digital product license key self service portal | Medusa + deliciousdesign + elitelicenser + filerise + leaderphabrix = **厂商/产品文档 5/5** | ❌ 判死（§2） |
| 9 | cloudflare turnstile astro static site form | CF 官方 ×2 + astrowebtheme 商业页 + joost.blog 个人一手 + dev.to 个人一手 = 官方 2/5 + 一手 2/5 | 边缘可打（需 lab，词量小） |

### 上线首选：#1 Astro View Transitions 脚本失效（机制层）

- **判据打分（§3 修正）**：前 5 全低 DR 中文站 +3；各讲各的无单一通吃页 +3；多步骤 +2；实施意图 +2；词量中上 +2 → **约 10–12 分，全池最高**。
- **英文原创为 0**：三次不同 query 前 5 全是中文站（含 CSDN 镜像、繁中、php.cn），英文市场没有一篇机制层完整答案。
- **站内查重（grep 4 篇）**：`astro:page-load` / `data-astro-rerun` / `is:inline` 出现在 CF Analytics（9 次）/ AdSense（5）/ Lemon Checkout（8）/ Stripe Payment Link（4），但**全部是具体产品的一行 rebind**，没有一篇讲机制本身：bundled 脚本为何只跑一次、`<head>` vs `<body>` 待遇、`data-astro-rerun` 何时失效、cleanup 防重复绑定、表单 `data-astro-reload`。
- **内耗边界**：新文只讲**机制层**（为何失效 + 四种修法的选择表），4 篇作为下游案例内链过来，不重讲 Lemon.js Refresh / AdSense loader / Stripe custom element 的应用层代码。
- **枢纽价值**：CF Analytics 文已写"three examples on this site use astro:page-load"，新文正好做这篇反向引用的上游枢纽。
- **分类建议**：归 monetize（与 CF Analytics 姊妹，服务"让广告/收款脚本正常工作"），或 deploy（Astro 站点行为）。待定，向用户确认。

### 备选（用户未选时按序）
1. #7 GSC 验证 Astro 静态站：站主本人有 GSC 复盘一手数据（§7），但流量上限低，词偏操作。
2. #9 Turnstile + Astro 表单防垃圾：有 lab 环境可实测，但官方占位重、词量小。

### 判死记录（供 later 复用）
- vibe coding 安全清单：Forbes + 扫描器厂商已占位，且无一手安全资质 → E-E-A-T 否决。
- Stripe chargeback：Stripe 官方三页通吃，符合 §2。
- license 自助门户：全厂商/产品文档，符合 §2。
- GSC verify / Turnstile：官方占 1–2 席，非零口但需靠一手差异化。

### 记录时的待确认项
- 本轮只出方向，**未定稿未写文**；用户选定后再补交付回顾。

---

## §4.20 选题日 SERP 实测（2026-12-19，15 个候选）

站点状态：38 篇（deploy 17 / payments 14 / monetize 7）。按结构提醒优先非 deploy，但 A 方向因数据最强仍列为头号推荐。数据源为通用实时检索（非纯 Google），按 §4.11 判「软不软」看专属缺口。

| # | 候选词 | 前 5 实际构成 | 判定 |
|---|---|---|---|
| A | cloudflare workers static assets _redirects not working | GitHub workers-sdk#14694（2026-07 源码级根因）+ EdgeBlog AGENTS.md 实证 + dev.to（Free plan 静默截断）+ gitcode 避坑文 + CF changelog + CF 官方文档 | **可打（本轮最强）** |
| B | vercel web analytics not working / astro zero page views | GitHub issue#2969（SRI 哈希过期）+ Vercel Community + SO + PR#433（CSP）+ lookoutstats 排查页 + 个人博客（Astro 接入）+ Vercel 官方文档 | **可打（monetize）** |
| C | cloudflare turnstile astro form | lobehub skill 页 + GitHub skill 文件 + CF 产品页 + 中文博客 + mecanik.dev + sadcat.app（通用 Turnstile 教程）；**Astro 专属 0** | 边缘可打（遗留，需 lab，词量小） |
| 1 | google search console crawled currently not indexed | getpercy/stackmane/passieon/benryan/seoexpert（SEO 工具站+博客 5/5） | ❌ 偏题（通用 SEO 词，非 deploy/payments） |
| 2 | google search console sitemap could not be read | Google 官方支持论坛 ×4 + 中文社区指南 | ❌ 官方论坛占位，且答案多为「等」 |
| 3 | google search console request indexing not working | Google 官方支持论坛 + Google Developers FAQ ×2 + 社区指南 | ❌ 官方通吃 |
| 4 | google analytics 4 astro view transitions not tracking | garrettdigital / mert.gg / dblscanner / joshwp / missinglinkz / monoid（6/6 个人博客已覆盖） | ❌ 竞争高 + 与站内 view-transitions 枢纽文内耗 |
| 5 | astro PUBLIC_ environment variable not working | Astro 官方文档 + 中文镜像 + SO ×2 + eslint 规则页 | ❌ 官方通吃 + 与站内 2 篇 env vars 文内耗 |
| 6 | astro sitemap not including all pages | Astro 官方文档 ×4（含中文镜像）+ scaplet 工具页 | ❌ 官方通吃 |
| 7 | astro custom 404 page not working cloudflare pages | Astro 中文文档 + GitHub astro#18230（v7.4-beta 局部化 404 返回 200）+ CF Community + SO | 边缘（并入 A 的 404 章节，不单开） |
| 8 | cloudflare workers static assets 404 page not working | CF 官方文档（Static Assets / migrate-from-pages 全覆盖 not_found_handling） | 官方通吃，但可作 A 的一个章节 |
| 9 | vercel web analytics not working after deploy script | 同 B（GitHub#2969 + Community + SO + PR#433） | 并入 B |
| 10 | astro contact form spam static site no backend protection | 无结果 | 数据不足 |

### 本轮结论

- **A（Workers static assets `_redirects` 静默失效）最强**：workers-sdk#14694（2026-07-14，open）给出源码级根因——`parseRedirects.ts` 在遇到第一条 splat/placeholder 后，后面所有规则（含精确路径）都计入 100 条动态预算，超限即 `break` 丢弃文件尾部且 deploy 零警告；文档写「2000 static + 100 dynamic」只有整文件 static-first 才成立。叠加：`run_worker_first = true` 时 `_headers`/`_redirects` 不生效（EdgeBlog 实证）；Free plan 静默截断（dev.to 实证 ~100–190 条）；双斜杠 bug（CF changelog 2025-08）；`not_found_handling` 需显式设置（Pages 自动探测、Workers 必须手动）。
- **站内一手优势**：shiptocash 自己就是 Workers static assets（`wrangler.jsonc` assets.directory=./dist），`public/_redirects` 已有一条真实规则，且当前无 404.astro、未设 not_found_handling —— 可在自家部署/lab 上实测。
- **⚠️ 内耗边界**：`client-side-routing-404-vercel-netlify-cloudflare.md` 已讲 SPA fallback 的 `/* /index.html 200` 基础用法；新文必须按症状切分——那篇是「刷新子路由 404」，A 是「重定向规则写了却完全不生效 / 静默被丢弃」。
- **B（Vercel Web Analytics 零数据 on Astro）**：monetize 簇，与 CF Analytics 文成姊妹篇；差异化在 Vercel 平台专属机制：dashboard 启用后需重新部署、static Astro 需 `@astrojs/vercel` adapter + `webAnalytics:{enabled:true}`、`inject()` 必须写在 script 标签内、CSP 需放行 `vitals.vercel-insights.com`、手工 `<script>` 钉 SRI 哈希会随 Vercel 更新失效（GitHub#2969, 2026-10）、反代需转发 `/_vercel/insights/*`、Hobby 5 万事件/月上限。⚠️ 与 CF Analytics 文有结构相似风险，需严格按「Vercel 平台机制」切分。
- **C（Turnstile + Astro 表单）**：12-11 遗留，SERP 本轮更散（skill 页/中文博客/通用教程），Astro 专属仍为 0；但词量小 + 需 lab（Pages Function/Worker 验签 + View Transitions 重渲染）。
- 本轮只出方向，**未定稿未写文**；用户选定后再写。

### 交付回顾（2026-12-19，用户选 A）

- 新文：`src/content/blog/cloudflare-workers-redirects-not-working.md`（deploy 簇，slug `cloudflare-workers-redirects-not-working`，title 61 / desc 149 / 正文 2295 词 / FAQ 8 条）。
- 角度：6 个成因按症状排序，Cause 1 用 lab 数据讲 order-dependent 100 动态预算；runtime 部分（run_worker_first、not_found_handling、`_redirects` 本身不对外提供）依据官方文档与 issue，明确标注非本地实测。
- Lab：`shiptocash-verification-labs/workers-redirects-lab/`（commit `e9e6e00`）。从 Wrangler 4.86.0 产物逐字抽取 `parseRedirects`（cli.js 行 62113–62475，SHA-256 `71ffe53e…`），6/6 场景通过：splat/placeholder 居首 + 100 条 exact → 只保留 100 条（最后 1 条 exact 被丢）；静态优先重排 → 101 条全保留；2001 条 exact → 保留 2000。因 workerd 需 macOS 13.5、本机 13.0.1，未启动 HTTP runtime。
- 内链 4（client-side-routing / astro-images / cloudflare-pages-env / vercel-custom-domain-ssl#redirect-loop），外链 8 唯一（docs×5、GitHub issue、docs PR、lab 固定 SHA）；4 篇老文已加差异化锚文本回链。
- 校验：`npm run build` + `check-site.py` 49 页 / 2532 链接 / 385 锚点 / 0 error。博客改动未提交、未推送（等用户指令）。

---

