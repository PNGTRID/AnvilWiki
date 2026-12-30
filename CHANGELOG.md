# Changelog

All notable changes to AnvilWiki are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- **教程线扩产第二批（01624e3）——4 篇新教程 en+zh + recipe-hub 第四张方向卡**：新增「关键词挖掘（选品挖词）/网站广告设置（AdSense+Adsterra 从申请到收款）/食谱站怎么做（Google 食谱富结果）/Cloudflare Pages 免费部署（从 fork 到上线）」4 篇×双语，教程集合 6→10 篇；DirectionCards 第四张方向卡（食谱站，对应 recipe-hub preset）随 01624e3 落地，hub 按方向分组自动扩展（tutorialsForPreset 实时分组+TUTORIAL_META 注册契约）。本节为记账补全（第八轮文档漂移审计 H6——发版后 feat 批次折入主线漏记）。

### Added

- **refresh-audit 扩扫教程集合——补 43 篇时代后的保鲜盲区（PR #121 后续）**：`scripts/refresh-audit.ts` 的 BASE 写死 `src/content/wiki`，教程集合（10 篇双语 how-to 且持续扩产）从未进过任何时效视野（11-03 夜巡确认）。新增教程扫描段：阈值 `TUTORIALS_STALE_AFTER_DAYS = 180` 落 `src/lib/content-utils.ts` 单源（常青 how-to 用比 codes 7 天/分类 90 天宽松的半年节奏，调松调紧改一个数），扫 en 侧 `.md`（zh twin 共享 updated，由 tutorials.test 双语铁律 schema 门禁保证，避免重复报对）；P1 行报「platform UI/algorithms drift」。红路径实证：阈值临时置 -1 时 10 篇全部正确开火，恢复 180 后零误报；阈值关系契约测试入 tests/content-utils.test.ts（常青地板 ≥ 分类地板 90）。AGENTS 命令表行同步。

### Removed

- **官网微信引流入口整体撤除（用户 2026-12-26 拍板「不做引流了」，推翻 v2.39.0 尾部三件套「二维码不可移除」铁律）**：删悬浮二维码弹窗组件 `src/components/landing/Community.astro`（右下角 fixed 胶囊+桌面默认展开卡片+脉冲圈+inline 脚本，整组件即弹窗）及其 4 处挂载（en/zh 落地页 + en/zh 社群精华页）；`TutorialArticle.astro` 尾部三件套降为两件套（preset Fork CTA → 同题材下一篇），微信群二维码卡整块移除；`landing-types.ts` 删 `community` 接口块（title/subtitle/qrAlt/qrCaption/qrNote/buttonLabel/buttonAria/closeAria）与 `tutorials.communityTitle/communityHint`（typecheck 强制中英同步删除）；globals.css 删唯一消费者已消失的 `.btn-fab` 孤儿样式；文案同步面——中英公告条删「微信进群入口」表述、社群精华页尾卡 subtitle 去掉「点右下角二维码」死引用（保留 Fork CTA）、landing.astro/zh twin 的 Pagefind 注释与 handboook.test.ts 的「QR 浮层留在标记外」断言随浮层消失一并清理；PRD §6.3 现行架构描述同步两件套（更新记录表历史行不动）。**有意保留**：README 中英二维码段落与 `public/images/wechat-qr.jpg` 资产（用户明确选择 README 暂留，资产为 README 引用所必需）；apply-template LANDING_PATHS / setup.yml rm 行 / e2e 缺席断言三通道对 `public/images/wechat-qr.jpg` 的 fork 清理条目原样保留（skip-missing 安全，防旧 fork 树残留）；社群精华页本体与 llms.txt 条目不动（页面是内容不是引流入口）。用户 README 二维码历史判例（2026-08-19「怎么被你删了」）为本次范围问询的直接依据——官网撤、README 留为用户当面选择。

- **Adsterra 第二广告网络整体移除（2026-12-24，用户拍板）**：删组件 `AdsterraSlot.astro` / `AdsterraSlotPair.astro` / `MobileAnchorAd.astro` 与 `public/ads/*.html` 6 个单元页（iframe 隔离模式随主体退役）；`PUBLIC_ADSTERRA_SLOT_*` env 全通道清除（wrangler.toml [vars] / .env.example / setup.yml 模板+TEMPLATE_KEYS / apply-rewrites 的 WRANGLER_VARS_TEMPLATE+DEMO_VAR_VALUES）；文档与教程同步——docs/ads.md 删 Adsterra 接入两节（平台全景表保留为第三方备选网络选型节，去返佣链接）、PRD §10.7+附录 A.2、deployment/apply-template/docs README、README 中英四处卖点、手册课 22 双语 Adsterra 段、附录红线表去专名、legal 披露（LegalContent + zh privacy 页）去 Adsterra、AGENTS 现行 Ads 节改记移除；测试同步（consent 消费者收敛 CookieConsent、apply-template 注册表契约精确名判定、e2e 三道 Adsterra 断言删除、template-audit 措辞收正）。55 文件 +90/−1031。**现存唯一广告网络 = AdSense**（3 广告位组件与 consent 门控契约不变）；fork 零 breaking（Adsterra 本就 env 门控，未配置的 fork 无任何渲染差异）；历史版本段（v2.26.0 / v2.28.0 等接入记录）有意不改。

## [2.39.0] - 2026-11-01

### Added

- **站点类型 Preset 机制——apply-template 新增第 18 题 qSiteType（game-wiki 默认 / coupon-hub / tutorial-hub / recipe-hub），fork 用户按站点类型拿到不同的内容骨架、demo 起始内容与文案语义**：新单源注册表 `scripts/lib/site-presets.ts`（`SitePreset` 接口 + `SITE_PRESETS` 四 preset + `LEGACY_ANSWER_COUNT=18` + `DEMO_CODE_PLACEHOLDER_PREFIX`/`isPlaceholderCodesFrontmatter` 纯函数；独立成文件而非塞进已 1241 行超 GEB 800 行红线的 apply-rewrites.ts，单源+vitest 直测语义不变）。**零 breaking 红线**：不选或选 game-wiki 时全链路产物与旧版逐字节一致——`game-wiki.demoArticles` 有意留空（Anvil Quest demo 文章照旧走内容标记清除），uiCopy 空表回退历史 TitleCase/「All <Key>」模板，buildHomePreset 的 game-wiki 分支原样保留（仅抽出 makePickHref 工厂三 builder 共用，行为含记忆化替换逐语义等价）。CLI 侧：qSiteType 追加在 qRemoveLanding 之后、qProceed 之前（答案 index 17，末尾追加不平移）；`--answers` 18 项旧文件静默按 game-wiki 处理+stderr 一行提示、19 项消费并校验 `'1'|'2'|'3'|'4'`、非法在任何写入前响亮退出；分类收窄因 qCategories(index 13) 早于 qSiteType 采用**后置校验**（所选分类 ⊄ preset.categories 即在任何写入前 exit 1，交互与 --answers 同一路径）；qCategories 提示文案静态列出各 preset 建议集；planned 输出加 Site type 行；SkinInput 增 siteType 字段。demo 清理升级双层：classifyWikiArticles 增注册表判定+locale 维度（非所选 preset 的注册表 demo 无条件清除；所选 preset 只保留所选语言的文件为起始内容；未命中注册表回退 Anvil Quest 内容规则；clear-demo-content/setup.yml 通道无输入=注册表 demo 全部清除，与 Initialize「只做安全项」一致），apply-template 通道传 `selectedLocales+preset`。UI 文案按 preset 换皮：rewriteLocaleJson 按 uiCopy 写 nav 标签（codes→Deals、guides→Saving Guides/Tutorials、items→Tools）与 overview 语义（`{game}` 占位+固定机器尾标，isPlaceholderOverviewDesc 放宽为尾标检测使 preset 头同样可再生成）、buildHomePreset 新增 coupon（热门优惠卡组+badge-list CODE-PLACEHOLDER 水印）/tutorial（steps Step1-3 水印）两 builder，键骨架跨 preset 完全同形（check-i18n --strict-ui 键集零变化）。prevNav 覆盖层首跑抑制收窄到精确场景（仅 preset 拥有该键标签或 siteType 非 game-wiki 的首跑跳过 demo 标签——game-wiki 首跑对每个 locale 恢复无条件 overlay 与旧版逐字节一致，真实 demo ja.json 的「ボス」等日语标签不再退化成英文占位；coupon 首跑 codes→Deals 原修复意图保持；新增真实 src/locales/ja.json 首跑契约测试钉两端）。DEMO_COVERS 改为四 preset demoAssets 的扁平并集（29 张封面入册+setup.yml rm 清单同步，契约测试钉双向）。配套门禁：codes-consistency 对齐门禁推广到 `src/content/wiki/<locale>/codes/*.mdx` 全集（glob 收集；canonical all-codes 保留高亮集镜像检查，per-brand preset 页（pixelpad/cloudnote ×en+ja）逐页跑验证日句/月锚点/locale 日期形态三项检查——spec §10「preset 码页同样受对齐门禁」承诺落地，12 月保鲜批「只改 frontmatter 不改正文」的漂移由纪律变红灯；codes 目录整体缺失按 locale 优雅跳过，coupon/tutorial fork 不再 ENOENT 崩红）；refresh-audit codes 新鲜度规则跳过 frontmatter 全部 code 值以 DEMO- 开头的页面（占位码永远无法验证，fork 换真实码后规则自动恢复；实跑 31 篇零新增条目）。测试：tests/apply-template.test.ts 新增 5 组契约（注册表↔磁盘双向+分类菜单序、classifyWikiArticles 注册表×locale×preset 真值表、18/19 纯规则+CLI 接线钉死、preset×rewriteLocaleJson 键集 flattenKeys 两两相等+标签语义、demo 内链静态白名单——/landing 前缀或跨出保留分类即红，fork check-links 门禁的模板侧等价物）；E2E 升三流程（18 答案 game-wiki 全回归+注册表清除断言、19 答案 coupon-hub 全流程含 ja 按 locale 清除+Deals 标签+build/check-config/check-i18n/check-links 绿、19 答案 tutorial-hub 仅 guides+demo 内链全解析），CI e2e-template job 自动接入；E2E 走 git archive HEAD 只测提交树，真实运行留待 commit 后统一验收。文档同步：AGENTS 命令表（apply-template/refresh-audit 行）、docs/apply-template.md（站点类型段+19 答案位置序+删除清单「三类 demo 文章」+封面计数 29）、docs/PRD.md §11.1、本条。

- **官网旗舰教程线 `/landing/tutorials` + 中文版上线（蓝图 §6，M2 批次）**：新内容集合 `src/content/tutorials/<locale>/*.md`（Zod：title/description/order/updated/**必填**/tldr——updated 必填即「en+zh updated 成对一致」双语铁律的 schema 侧强制；glob base 缺失时 astro 仅 warn+空集合不崩（fork 删除通道漂移的构建兜底）；plain .md 非 MDX，无 wiki 组件词汇）。新单源 lib `src/lib/landing-tutorials.ts`（L3 头；parseTutorialId/排序/prevNext/**nextInTopic 同题材下一篇**（题材注册表 TUTORIAL_TOPICS + preset/手册课注册表 TUTORIAL_META，尾部 CTA 单源）/tutorialPath，零 astro:content 依赖可 vitest 直测）。路由四件：en/zh hub + [slug] 详情（hreflang 成对尾斜杠、hub ItemList JSON-LD、详情 BreadcrumbList+TechArticle（updated 必填故日期永远来自作者标注）、页标 `data-pagefind-body` 进全站搜索）。新组件 `TutorialArticle.astro` 承载蓝图 §6.5 **尾部三件套**——对应 preset 的 Fork 指引 CTA（TUTORIAL_META 驱动 presetCta 文案）→微信群二维码卡片（`/images/wechat-qr.jpg` 无 JS 默认展开、不可移除铁律）→同题材下一篇推荐，再挂线性 prev/next 与回 hub；组件化渲染使三件套在 en/zh 双语页面上均不可拆。LandingLayout 导航入口 en+zh（移动菜单/sm+ 头部/页脚）+ `landing-types.ts` 接口扩展（typecheck 强制中英齐备）+ landing-en/zh.ts `tutorials` 文案块 + 中英横幅更新。**首批 6 篇 en+zh 成对（12 文件，updated=2026-11-01 成对一致）**：怎么从零做一个游戏兑换码站 / 怎么做 SaaS 优惠码站 / 用 AI 一天搭好一个内容站 / 怎么做教程知识库站 / 新站怎么被 Google 收录 / 游戏 wiki 站怎么赚钱——标题围读者想做的事转（选题经 anvil-find-keywords 一轮 SERP 快验，意图错位=可做信号；决策表落 gitignored `seo-reports/tutorials-pipeline.md`，搜索量/KD 未测如实标注）；AnvilWiki 作为答案自然出场、不硬销；「怎么用模板」链 docs center 手册课不重复造文档（内容双层原则）；**无联盟链接**（真实账号未开通，工具仅自然推荐）、**无编造数据**（IndexNow 不加速 Google 等边界如实写明）。fork 三通道同步：LANDING_PATHS + setup.yml rm 行 + e2e 缺席断言均含 `src/content/tutorials`（tutorials 路由 4 路径由站点类型批次显式登记，目录级删除双保险）；🚨 RootGateway survive 永不进任何清单（redirects.test 钉 + tutorials.test 回声）；docs/apply-template.md 删除清单表同步。测试：新第 26 套件 `tests/tutorials.test.ts` 16 条（en/zh slug parity、双语铁律 updated+order 成对、schema 边界镜像、正文形态（无 H1+问题式首 H2+≥3 内链全尾斜杠+zh 无裸 /landing 链接）、lib 纯函数、三通道同步钉死）；`tests/landing-paths.test.ts` 补 tutorials hub hreflang 显式行 + tutorialPath 尾斜杠契约；AGENTS 命令表 25→26 套件。文档同步：llms.txt 教程线一行、README 中英快速链接表、docs/README.md 阅读路径 A、PRD §6.3 教程集合小节。

- **官网首页「教程优先」门面改版（旗舰站叙事落地）**：hero 叙事从模板推销换成「教你用 AnvilWiki 从零建一个能赚钱的网站」——主 CTA「选个方向开始学」（页内锚点 `#directions`）、副 CTA 才是 Fork，访客先看到「来这学做站赚钱」，模板退居教程里的工具；meta description/公告条/双语社交文案同步教程站定位。新增「选方向」区块：landing-types 加 `directions` 接口与 `LandingPreset` 联合类型（`tutorials.presetCta` 复用）+ 新组件 `DirectionCards.astro`，四张方向卡 = 四个已上线站点类型（游戏 wiki 攻略站 / SaaS 优惠码站 / 教程知识库站 / 食谱站），每卡写清做什么站、靠什么赚（变现一句话）、该方向教程列表（`lib/landing-tutorials.ts` 新增 `tutorialsForPreset` 按 TUTORIAL_META 从集合实时分组）并以第一篇为入口 CTA + 分组 hub 链接；方向区插在 Hero 与 Lighthouse 证明条之间（卖点区随后随减乱批收敛——见 Changed 节）。tutorials hub（en+zh）从线性列表改为按方向分组渲染，组标题复用 `directions` 文案与首页方向卡逐字同源（ItemList JSON-LD 保持阅读顺序平铺）。tests/tutorials.test.ts +2：分组纯函数真值表 + 「每个教程 slug 必须注册进 TUTORIAL_META」契约（未注册 slug 不会渲染进 hub 分组与方向卡——靠红灯防静默消失，不做兜底桶）。fork 零影响（全部 landing 层，路由与 LANDING_PATHS 不变）。

- **coupon-hub 类型保真第一刀（P0 前端：siteType 信号 + Deal 聚合视图 + 工具卡头）**：① 构建期信号——`site.ts` 加可选 `siteType` 字段（`rewriteSiteTs` 仅对非默认 preset 写入，game-wiki fork 不产该行=输出逐字节不变零 breaking；`siteType` resolved 导出缺省回 `'game-wiki'`）。② codes 列表页 Deal 聚合视图（新组件 `DealsOverview.astro`）——coupon-hub 下 `/codes/` 从文章卡网格变「商户分组优惠板」：每个 codes 页一组（标题链详情页 + 有效/过期计数 chips + 有效码 CodeBlock 一键复制网格），复用 `shared.codesTable` 标签与 CodeBlock 复制件——零新 JS、零新 i18n 键；game-wiki 默认路径该分支为死代码。③ 工具卡头（新组件 `ToolCard.astro`）——schema 加可选 `tool` frontmatter 对象（tagline≤120 / pricing≤80 / url 可选走 `z.url()`，与 `boss` 同款「有则渲染」模式），items 页在正文上方渲染工具卡（定位一句话 + 价格行 + `rel="sponsored"` 外链 CTA），demo 四篇（PixelPad/CloudNote ×en+ja）补 `tool` 字段做样例，新 i18n 键 `shared.visitSite` en+ja。测试 +1（rewriteSiteTs siteType 三态契约：game-wiki 无行/coupon、tutorial 各产一行）。coupon 形态经本地 smoke 实证（demo 临时翻 coupon-hub 构建：`/codes/` 三商户分组 + CodeBlock 渲染、items 页工具卡渲染，验证后还原；game-wiki 默认产物零泄漏）。E2E 三流程由 commit 后 `pnpm test:e2e` 兜底（19 答案 coupon 流程断言 site.ts 信号与 Deals 标签共存）。④ 首页实时优惠条（P0 收官件）：HomePage 加 coupon 条件分支——QuickStart 之后渲染「实时优惠板」，`DealsOverview` 加 `perMerchantLimit` 可选上限（首页 3 商户 × 2 码，列表页不传=全量），标题/CTA 复用 `overview.codes` 与 `shared.browseAll`——零新 i18n 键；聚合逻辑下沉 `lib/content-utils.ts` 纯函数 `toDealMerchants`（ListPage 同步换用，含嵌套 slug 与无 codes 兜底两组测试）；**默认路径字节身份以构建哈希实证**（demo 首页 `dist/demo/index.html` 改动前后 sha256 逐字节一致 `23b545a1…`），coupon 形态 smoke（首页优惠条渲染、每商户 ≤2 生效）后还原零泄漏。

- **`pnpm check-versions`——版本/ops 版本行/技能枚举一致性一键检查（check-* 家族第 6 员，PR #105）**：比对逻辑抽纯函数 `scripts/lib/check-versions.ts`（`tests/versions.test.ts` 7 条直测：单面漂移只翻自己那项/枚举缺失定位到面/缺 pattern 报 not-found 不炸/as-of 老化 >35 天只提示不拦），随 `pnpm test` 进 CI——roadmap 版本头、AGENTS Status、ops「semver X.Y.Z」行与 anvil-* 技能枚举四处从无门禁纯纪律项变红灯（changelog.test 先例，CI workflow 零改动）。检查 9 项：package.json↔PROJECT_VERSION↔CHANGELOG 最新段↔roadmap↔AGENTS Status 五处版本 + ops 版本行 + 四同步面技能枚举（README/docs README/PRD/AGENTS）。**首跑即抓到真实漂移**：docs/README.md 六技能枚举缺 `anvil-batch-articles`（v1.18 起从未进 docs README，非丢失属遗漏），已补路径 A 第 4 行批量通道一行。CLI 壳供每日体检输出红绿。

### Added

- **recipe-hub 第四站点类型（qSiteType 四选，食谱站 preset）**：navigation.ts 新增 `PRESET_ONLY_CATEGORIES`（`recipes` 键）——schema 枚举扩为 `LEGAL_CONTENT_TYPES` 并集（游戏菜单键 ∪ preset-only 键），路由/菜单/sitemap 遍历仍走 `CONTENT_TYPES`，demo 与游戏 fork 永不生成 /recipes/ 列表页；schema 加可选 `recipe` frontmatter（cuisine/servings/prepTime/cookTime/ingredients/tools——ISO 时长正则门控进 JSON-LD，非 ISO 显示串留机器层外）；新组件 `RecipeCard.astro`（servings/prep/cook/cuisine chips + ingredient/tool 双栏清单，shared.recipeCard i18n en+ja）+ `recipeJsonLd` helper（seo.ts，Google 食谱富结果：name/image 必备、instructions 留正文不做结构化——recommended 非 required）；registry 第四 preset（categories guides/items/recipes——catalog 顺序，demo 12 篇 en+ja 公有领域经典配方原创撰写 noindex，内链全在保留集内）；CLI 菜单四选 + `buildRecipeHome`（RECIPE-PLACEHOLDER 水印）+ `ICON_DEFAULTS.recipes`；ArticlePage 面包屑 preset-only 分类降级纯文本（游戏 demo 无列表页可达）；非 recipe fork 的 navigation.ts 清空 PRESET_ONLY_CATEGORIES（check-config 否则误报 en.json 缺 nav.recipes）；E2E 第四流程（19 答案 recipe-hub：起始内容 en 保留 ja 清除、coupon/tutorial 残留清零、Recipes 标签、构建绿）；契约测试 catalog 双集合（recipe-hub 用 catalog ∪ game-wiki 仍锁 NAVIGATION_CONFIG）；check-config/严格 i18n 通过（demo en/ja.json 补 nav.recipes + overview.recipes 标签——游戏菜单不渲染但 config 一致面必须齐）。fork 影响：**零 breaking**（game-wiki 默认路径行为不变），recipe-hub fork 的 nav/sitemap/构建走全新 recipes 分类。


### Changed

- **落地页减乱批（9789d75）**：官网首页从 12 个板块收敛到 7 个——新增 `TemplateBridge.astro` 承接「模板即答案」过渡（教程优先叙事贯彻到页尾），AuthorCard 展示位 11→3 处收敛并接入作者头像，FinalCta 文案「上线你的游戏 wiki」→「建你的赚钱网站」与门面改版对齐，首页总高度 7163→4128px（-42%）。已随 v2.39.0 tag 发布，本节为记账补全（第八轮文档漂移审计 H2）。

### Fixed

- **e2e 首跑双修（commit 后 `pnpm test:e2e` 三流程真跑暴露，两例均为「只写不跑」盲区的实证）**：① e2e 断言路径空转/恒假——preset demo 清单（COUPON/TUTORIAL_DEMO_FILES）是 locale 相对路径（镜像 site-presets.ts），expectPresent/expectAbsent 直查 scratch 根永远错：flow 1 的 cross-preset 清除断言**空转通过**（查不存在的路径恒真），flow 2/3 的起始内容断言**恒假**（真实存在的文件被报缺失）；统一 `.map(wikiPath)` 前缀修复并在清单旁留注释钉死这类清单的映射义务。② preset demo 封面随保留文章存活——clearDemoAssets 无 preset/locale 维度，coupon fork 保留了 6 篇起始文章却删掉了它们 frontmatter `image:` 引用的封面，fork 首次 `pnpm build` 必炸 Astro ImageNotFound；修复=新纯函数 `coverNamesReferenced`（apply-rewrites，vitest 直测 2 条）+ clearDemoAssets 接收 kept 源码，被保留文章引用的封面不删——locale 维度自然落出（未选 locale 的文章删除→其封面无引用→照清），game-wiki 路径（kept 恒空=全清）行为逐字节不变；Initialize/setup.yml 通道无 preset 信息维持全清语义。修复后 test:e2e 三流程（18 答案 game-wiki 回归 / 19 答案 coupon-hub / 19 答案 tutorial-hub）真实 fork 初始化+构建全绿。

- **v2.39.0 合批发版前评审修复批(preset M1+教程线 M2 两批合并复核)**:① prevNav 首跑门控收窄——原「rerun 才收集」把 game-wiki 首跑的非默认 locale 也一刀切,真实 demo ja.json 的「ボス/ホーム/コード」等日语标签首跑退化成英文 TitleCase 占位(HEAD 旧代码无条件 overlay),破坏零 breaking 红线;现收窄到精确场景(仅该键被 presetCopy.navLabels 覆盖、或 siteType 非 game-wiki 的首跑跳过 demo 标签),game-wiki 全键恢复无条件 overlay 与 HEAD 逐字节同行为,coupon 首跑 codes→Deals 原修复意图保持;tests/apply-template.test.ts 补真实 src/locales/ja.json 首跑契约(nav.bosses==='ボス'+coupon 侧 Deals 断言两端同钉)。② codes-consistency 对齐门禁推广到 `src/content/wiki/<locale>/codes/*.mdx` 全集(readCodesPage 单路径改 glob 收集,canonical all-codes 保留高亮集镜像检查,per-brand preset 页逐页跑验证日句/月锚点/locale 日期形态三项——spec §10「preset 码页同样受对齐门禁」承诺落地,覆盖 2 页→6 页;canonical 缺 lastModified/句不可解析照旧红,fork 自建页缺日期优雅跳过)。③ en 优惠码站教程金额口径对齐 ja:saas-discount-stacking-guide 的「three months at $6 instead of $36」按 Pro $12/mo 读会算成总额 $6(≈83% off)误导,改「three months at $6 a month — $18 total instead of $36」与 ja「3か月が36ドルではなく18ドル」同口径。④ 变现两篇互加场景限定:tutorials 线 game-wiki-monetization(en+zh)注明「游戏站联盟佣金薄所以广告先行,通用内容站顺序相反」并互链 wiki guide(/guides/monetize-site-tutorial/、/zh/…);wiki guides 的 monetize-site-tutorial(en+ja)在联盟先行 callout 后注明「游戏 wiki 顺序相反」——因 preset demo 内链白名单契约禁 /landing 前缀,该侧为纯限定句不跨层互链。⑤ 指引措辞三处:start-a-tutorial-site en+zh「你现在读的这个文档中心/you are reading right now」读者错位(读者在教程页非文档中心)改「本站的文档中心/on this site」;build-site-with-ai-tutorial en「all guides live under [tutorials](/recent/)」链接文字与 /recent/ 目的地不符,改「[recently updated guides](/recent/)」对齐 pick-your-niche 同句与 ja 版。⑥ ja 两工具卡「絵を完成させる隣接ページ」直译拧巴(en「complete the picture」是补全信息拼图,日语读作「把画画完」)改「全体像を完成させる」(pixelpad/cloudnote ×1 各一处)。⑦ TutorialArticle.astro fork CTA href 硬编码收敛 `FORK_URL` 单源(landing-shared.ts,与其余 8 处 CTA 同源)。⑧ landing-tutorials.ts 补 survive 钉注释(L3 头 [BOUND]+apply-template LANDING_PATHS 注释两处——该文件被 tests/tutorials.test.ts 与 landing-paths.test.ts 静态 import,有意不进删除三通道,防未来「补全三通道」顺手改动砸红全站 fork CI,RootGateway survive 同型反向缺口)。⑨ 蓝图 spec 状态行「待用户评审(未动工)」改「已实现」+§9 里程碑表补交付状态列(M1/M2 ✅ v2.39.0)+§5.2 补 qCategories 后置校验实现偏差说明(答案位置序不可平移,收窄落地为响亮 exit 1)。⑩ roadmap 记账:候选池补教程线+preset 已交付条(✅ v2.39.0)与 M3 affiliates/排行榜 money page/目录站付费收录/更多 preset 四条后置项(带触发条件)+演化主线表补 v2.39 行+「没有 pivot」叙事与 spec §1 泛化定位对齐。⑪ 手册课 11 en+zh frontmatter updated 2026-10-07→2026-11-01(正文已改 19 问+Site type 表行,成对一致)。

- **重建第 48/49 轮审计修复批——digest 最高级门禁同义变体枚举+spec 同场归因口径（PR #103）**：第 48/49 轮修复批（test+spec+CHANGELOG 三文件）曾滞留工作树未 commit，后被后续工作树清理吞掉（`grep 破纪录/同场` 全仓零命中，门禁仍钉「历史新高」单字面）；按审计台账重建。`tests/community-digest.test.ts` 最高级对账门禁从「历史新高」单字面扩为变体枚举（历史新高/破纪录/创纪录/史上最高——单字面曾漏两例历史假声明），对账语义改「当日任一数值维度（messages/speakers）等于全量最大」——09-29「新人涌入创纪录：49 人发言」对账 `stats.speakers=49`（全量最大）为真纪录，双维均非最大才判假；活性断言同步新签名并补变体开火+维度豁免两例。spec §7.3 补变体同门口径、§7.2 补条目内他人言论「同场 <名字>」归因形态（attrib 署主要当事人；quotes 标点以 day 原文为准；机械门禁有意不加——day 文件 gitignored 无源可读）。红/绿路径双向自证；数据面（48 轮 JSON 两行、49 轮「同场共鸣」标注）此前已随 #87–#90 管道 PR 闭环，本批只补门禁与口径面。

### Security

- **依赖漏洞回潮清零（44 条 → 1 条，2026-10-27 回潮批收官）**：直接升级四件——astro 7.3.2→**7.4.4**（原生修复 astro/devalue/vite/@vitest/mocker 全部告警，附带 Node 地板上抬 ≥22.23.4：engines/README 中英/deployment 三处同步，CI 的 Node 24 无感）、vitest ^4.1.12、satori ^0.33.5、sharp ^0.35.5；overrides 新钉同 major 补丁线八条——zod ^4.6.7 / fast-uri ^3.1.9 / smol-toml ^1.9.1 / source-map-js ^1.2.2 / undici ^8.12.3 / brace-expansion@1.x ^1.1.21 + @5.x ^5.0.12（双大版本线分钉）/ postcss-selector-parser@6.x ^6.1.5 + @7.x ^7.1.6（同前例），pnpm-workspace.yaml 注释载明钉线理由。**残余 1 条有意接受**：minimatch（moderate，glob 解析 DoS）仅存于 dev-only eslint/vitest 工具链，3.x 无补丁线、跨 major override 必炸 CJS 消费方——记录在案不做危险强升。**产物级回归**：八门禁全绿（493 单测/typecheck/lint/build/check-links/check-config/check-content/strict-i18n）+ demo 首页 pre/post（astro 7.3.2 vs 7.4.4）构建字节 diff 全录——仅 generator 版本号/bundle 哈希名/script 标签前空白三类，零结构变化。fork 影响：Node 地板上抬为唯一行为变更（老 Node 用户 `pnpm build` 得 astro 明确报错提示升级）；常规 merge 零迁移。

## [2.38.0] - 2026-10-22

### Added

- **手册课页+主落地页正文区顶部各加挂一个 native banner（紧凑 700×240 槽）**：参考「native banner 挂正文区最顶（H1 之前）」的形态（用户另一站实测图），`HandbookChapter.astro` 在面包屑与课标题之间、`landing.astro`/`zh/landing.astro` 在 hero 之前各直挂一个 `<AdsterraSlot name="native-banner" width={700} height={240}>`，与页内既有成对位（728×90+底部 native）同页共存——各自独立 iframe 文档互不串号，同意门控经 AdsterraSlot 自动继承。「做小」经 sandbox iframe 实测定档：该响应式脚本在 ~700px 宽维持横排 4 卡（实际渲染高 218px），窄于该宽度翻转为更高的竖排堆叠（实测 560w→525h、375w→418h），故紧凑横排即最小形态、700×240 为载重参数（三处代码注释+docs/ads.md 挂载表钉死）；移动端收窄后与既有底部 native 行为完全一致。零新增文件/env/fork 清理面（复用既有 native-banner 单元）。验证：dev 环境（内联 env）桌面 1280px 手册课页+zh 首页顶部渲染截图留档、DOM 位点断言（广告 y=236 / H1 y=540）。

- **接入 VibeCafé 作品数据统计——BaseLayout 共享 head 注入（b031948 首版硬编码常显，2026-10-22 修正为 env 门控）**：demo 站 anvil.wiki 的作品访问统计，`BaseLayout.astro` 在 CF beacon 之后以 `defer` 注入 `vibecafe.ai/telemetry/v1.js`（无同意门控，与 CF beacon 同为常显可选位）。首版把 product-id/auth-key 硬编码进组件——demo 遥测随 framework 层文件泄漏给所有 fork，且 apply-template/template-audit 对 BaseLayout 零感知，fork 无从发现也无法关闭，连带打破「开箱零第三方脚本」开箱契约与双语隐私政策的第三方披露清单。现改 `PUBLIC_VIBECAFE_PRODUCT_ID` + `PUBLIC_VIBECAFE_AUTH_KEY` 双键 env 门控（任一为空 = 零注入，与 CF beacon 同契约），demo 值落 wrangler.toml [vars]（demo 站行为不变）并同步三条注册通道：apply-template 的 `WRANGLER_VARS_TEMPLATE` 注释态模板 + `DEMO_VAR_VALUES` 值感知清单（fork Initialize 重跑把 demo 值清回注释态空模板，fork 恢复开箱纯净）、setup.yml python 通道 new_vars 模板/TEMPLATE_KEYS/DEMO_VALUES 三处镜像（tests/apply-template.test.ts 的 wrangler.toml↔注册表漂移守卫 + workflows.test.ts 的双通道镜像守卫自动钉住）；`.env.example` 同步。文档同步：双语隐私政策（`LegalContent.astro` 英文版 + `/zh/landing/privacy/` 中文页）第三方清单补 VibeCafé 披露、docs/deployment.md env 全表 + docs/PRD.md 附录 A.3 表/A.4 示例各一行。

- **落地页新增「关于作者」区块——主理人公开身份首次有了正文面（中英双版）**：landing 根页（/landing、/zh/landing）在 DevGuide 与 FinalCta 之间新增 `AuthorCard` 区块（新组件 `src/components/landing/AuthorCard.astro`），介绍袁锐钦（Ruiqin，PNG 部落主理人）的公开路径——设计/教学/白墨打印实体生意 → 用 AI 编程做产品（写代码是手段、做出产品是能力、用户和收入才是闭环）——及 AnvilWiki 与该路径的关系；外链三枚：ruiqin.dev（个人站）/ pngtrid.cn（PNG 部落）/ GitHub @PNGTRID（均 `target=_blank rel=noopener noreferrer`）。数据层 landing-en/zh.ts 新增 `author` 段（title/name/role/bio/links），`LandingContent` 契约同步（landing-types.ts，typecheck 强制中英齐备）。fork 安全性天然成立：landing 层是 demo 身份层，apply-template/setup.yml 整目录删除，`author` 段随文件消亡，fork 零继承（零新增删除清单条目，`LANDING_PATHS` 不变）。附带修正 `src/config/authors.ts` 注释示例里过期的 `yuanruiqin.dev` → `ruiqin.dev`（纯注释零行为，`tests/apply-template.test.ts` 只钉注释头 `'Yuan Ruiqin'` 不受影响）；README 中英两区收尾段各补一行作者信息（中文「交流群 / 技术栈 / 许可」+ 英文「Community & License」），与落地页作者口径一致（一致性铁律全仓扫描）。验证：typecheck 0 错 + lint 净 + test 401（24 套件）+ build 绿，dist 两页渲染断言「About the author / 关于作者」+ 三链接就位。
### Changed

- **demo 站根路径改为项目门面——`/` 301 跳 `/zh/landing/`，英文 wiki demo 首页迁至 `/demo/`（d4fce65；fork 行为逐字节零变化）**：demo 站 anvil.wiki 打开根路径不再是英文 wiki 首页，而是项目门面——主通道是 `public/_redirects` 新增根规则 `/ /zh/landing/ 301`（非强制规则被静态资产短路的场景由影子页兜底）；`src/pages/index.astro` 按 `landingLinkEnabled`（`src/config/project.ts`）分叉，demo 构建渲染新增 `RootGateway` 影子页（meta-refresh 完成跳转 + canonical/og:url 同指目标页合并信号 + 完整 OG/twitter 分享卡），fork 分支与改造前逐字节等价（内联渲染 HomePage 不 redirect 的既有契约不变）；原英文 wiki demo 首页迁至新增 `src/pages/demo.astro`（`/demo/`，唯一新增 demo 专属删除文件，`LANDING_PATHS`/setup.yml rm 行/e2e 纯净性断言三通道登记）；`/en` 两条重定向改指 `/demo/`，防 `/en → / → /zh/landing/` 两跳链；`homeUrl()` 单源门控让 demo 构建的 logo/语言切换器/面包屑/BreadcrumbList JSON-LD/hreflang 自动跟随 `/demo/`（fork 态 `homeUrl('en')` 恒 `/`，tests/url.test.ts 钉死）；astro.config sitemap demo 态排除 `/`（跳转 URL 不进 sitemap）、`/demo/` 正常收录；`--keep-landing` 语义自洽（旗标翻转在 `removeLandingPage()` 内与 demo.astro 删除原子同进退）。🚨 `src/components/RootGateway.astro` 是 **survive 文件**——index.astro 静态 import 它，构建期模块解析无条件运行，永不进 `LANDING_PATHS`/setup.yml rm 清单/e2e 缺席断言（删了 fork 构建即炸 resolve 失败），由组件 docstring/LANDING_PATHS 注释/setup.yml 注释/redirects.test survive pin/e2e 正向绊网五处钉死。文档同步：README 中英 demo 链接与 Lighthouse 实测链接改指 `/demo/`、PRD §3 架构树（index.astro/demo.astro 两行）+§15.3 门面描述、apply-template.md 删除清单与「保留不删」survive 说明；2026-10-14 七天漂移审计补手册课 10 中英「你会看到」与 README 快速开始的 `/demo/` 口径。tests/redirects.test.ts +6 条（双通道删除钉/survive 钉/影子页与根规则 target 字节一致）。

### Fixed

- **第 47 轮 24h 审计深挖修复（社群日报 10-14 期 qa 署名偏离「提问者」约定 + 「历史新高」最高级不实）**：#87（cab46ec）的两处数据级缺陷——① 10-14 期问答精选 `attrib` 与 report `qa.by` 均署于雷🏦（回答者/案例主角），但 day 文件（401 行）17:42-17:46 连环提问者是光影世界（「这是游戏wiki么/第一个都这么好数据/GSC排名第几哦/还能保持流量么」），于雷系 17:39-17:50 作答方；第 39 轮判例确立「qa 署名=提问者」（Se7en/陈奎忠/大强哥三例，作答者均为他人），43 轮（淡烟微雨/frank）、44 轮（如意）复核延续，10-13 期两条 by 同为提问者实证约定在 report 层同样成立，本期首例偏离。两处改回光影世界（公开渲染面 CommunityHighlights.astro「— {attrib}」+ report 数据面同源修正）；`quotes[].by`（发言者引语署名）语义不同不动。② daily.summary「历史新高日（389 条）」不实——同文件 reports 数组持有 09-01 期 432 条、09-08 期 404 条，389 仅列第三；PR body「超 09-29 的 378」对比基线同样漏了 9 月两个更高日。改「五周来新高日」（09-08 404 之后最高、09-09→10-13 窗口峰值 378<389 可指认），heat「爆量」为数据分档不动。同族根治：管道 spec 新增 §7.2（qa 署名=提问者口径，含 quotes.by 语义区分）+§7.3（「历史新高」写前须对 reports 全量核对，带窗口限定措辞优先）；tests/community-digest.test.ts 新增第 11 条契约——日常摘要与条目标题/详情（引语除外）出现「历史新高」时当日 stats.messages 必须等于数组全量最大值，合成违反者保活性（防零命中假绿），红态实证（summary 回滚→精确红→恢复绿）。10-14 期其余全项核清：stats 三方对账 389==401 行−12 系统事件（4 撤回+3 拍了拍+5 群 sysmsgtemplate）、31 人去重、peakHour 14:00-15:00==14 档 132 条全天峰值、发布后 day 文件零新增行；6 条新增+quotes×3+topics×3 全部 day 文件逐字可指认（含 adsterra 小写拼写变体）；隐私正则+round27 红线词+注入字符三扫零命中；CI 五 job+IndexNow 双 success。

- **第 45 轮 24h 审计深挖修复（社群日报 faq 跨期复制缺陷复发——10-12 期）**：#85（8109ef1）的 2026-10-12 期 report 又写入「大家都用同一个模板会被 Google 判定为低质吗 ×2」，与 2026-10-10 期逐字重复（同 pattern 同 count）——正是第 44 轮刚从 10-11 期清掉的跨期复制缺陷复发（复制源换成 10-10 期）。10-12 当天 day 文件（213 行）全量扫描：「低质/Google/同一个模板」零命中，「模板」仅 2 处（20:47 光影「别开源模板了」反话梗+20:55「沉淀成模板」沉淀论），均非该提问，count=2 无任何当日事实锚。10-12 期 faq 改空数组（10-09/10-11 先例合法）；其余条目全部逐字指认 day 文件成功：quotes×2（20:53 赛道论+20:54-55 反百站论）、qa（20:50 王圈圈 Spaceship 转圈）、topics×2（20:59-21:13 聚合站/权重窗口+20:42-43 数据复盘窗口）、takeaways×4（CF 爬虫 20:56-57、域名军备 20:48 煎蛋 30 个/章鱼 76 个）；stats 三方对账全过：207 条==213 行−6 系统事件（隐私提醒 ×1+邀请 sysmsg ×2+撤回 ×3，§7.1 口径）、speakers 23 人去重逐一点名（袁 53/小黑龙 30/章鱼 29/煎蛋 28/光影 26/谢花林 14）、peakHour 20:00-21:00=20 档 146 条全天峰值、summary 括号 207==stats.messages——stats 缺陷连续两期未复发。机械门禁维持有意不加（同 pattern 多期出现可为合法重复，day 文件 gitignored 仓内无第二事实源，与 42/44 轮同构）；根治面在仓外管道 prompt（faq 须当日 day 文件可指认才可写入），依赖审计发布窗口内抽查。test 398（community-digest 契约 10/10 复跑绿）。观察项：管道 PR #85 body 自报当夜 force_sync 瞬时报「缺少密钥或 db_storage」后 fetch 侧自愈（微信 MCP 探测竞态，数据完整覆盖至 22:58），留观勿干预。

- **第 44 轮 24h 审计深挖修复（社群日报 faq 条目跨期重复、无当日事实锚）**：#83（41530d3）的 2026-10-11 期 report 把 faq 写成「大家都用同一个模板会被 Google 判定为低质吗 ×2」，与 2026-10-10 期逐字重复（同 pattern 同 count），但 10-11 当天 day 文件 88 行中没有任何同模板相关讨论——faq 在渲染端是「该期当天此问题被问 N 次」语义（`CommunityHighlights.astro` 渲染 `pattern ×count` 胶囊），跨期复制造成「当天又问了 2 次」的虚假暗示（count=2 的两次提问实锚为 09-29 与 10-10）。10-11 期 faq 改空数组（10-09 期空数组先例合法，契约允许）；同类缺陷全量排查：56 期全部 faq 每条 pattern 仅挂一期，无第二处重复。本期其余数据面全部机械复核通过：stats 85/21 与 day 文件排除 3 条系统事件（邀请 sysmsg ×2 + 撤回 ×1）后实数精确一致、peakHour 10:00-11:00（10 档 50 条全天峰值）成立——10-10 期 stats 缺陷未复发，管道首次在本期正确执行 §7.1 系统事件排除口径。test 398（community-digest 契约 10/10 复跑绿）。

- **第 43 轮 24h 审计深挖修复（社群日报 stats 双值含系统事件泄漏）**：#81（baebd68）的 2026-10-10 日报 stats 写 `messages: 87 / speakers: 25`、`daily.summary` 写「活跃日（87 条）」，但 day 文件（`reports/community-digest/day-2026-10-10.txt`，gitignored）89 行中恰有 3 条系统事件（09:04「拍了拍」、10:56 微信隐私安全提醒、10:56 邀请 sysmsg；同秒连发两张 `<image>` 截图是真实两条消息，按列表语义计数）——按 41/42 轮判例口径排除全部系统事件后真实值为 **86 条消息、24 名发言者**（10-09 42/13、10-08 44/15 两日先例同法复核一致，实证管道常态口径=纯发言者；本日首现「拍了拍+隐私提醒」系统事件形态，公开值较实数各多 1——具体泄漏机制在仓外管道不可证，系统事件过滤缺失与计数误差均与数值吻合；37 轮「拍了拍」曾漏进 summary 计数而 stats 正确，本轮公开值内部一致但偏离事实源，同族问题两面轮替发作）。三处同步改 86 / 24 /「86 条」（round 37 契约 summary 括号==stats.messages 两面同改保持绿）；peakHour「09:00-10:00」（09 档 40 条全天峰值，排除后仍成立）与 heat「活跃」复核不变；topics.source 两条时间窗（10:02-10:06 林涧鹿鸣疑问→wordpress 论→道谢、10:15-10:18 feedback 截图作答）与 faq count=2 首次出现（09-29 topics「开源模板会被 K 吗」）逐一 day 文件/历史期核实无误，「全员柠檬」经大鹏 09:52「羡慕」指认属实保留。**同轮全面排查（同类缺陷全量扫描）**：①10-09 期以列表语义复核 42/13 与公开值一致（round 42 验证成立），`day-2026-10-09-tail2.txt` 仅 2 行系 23:00 发布后补抓（round 35 判例），不动作；②28 个有 day 文件的期全量对账出现 24 期失配，深挖定性为 **day 文件在发布后持续变异**（10-04 期实证：round 37 审计时 13 行、10-11 已 26 行），历史期 day 文件现值不可作事实源，**不可据此机械改历史数据**——对账只在发布后数小时内有效，方法论已入管道 spec §7。仓内无第二事实源（day 文件 gitignored 不进 CI），机械门禁有意不加——与 42 轮同构，管道侧准确性依赖审计抽查。test 398（community-digest 契约复跑绿）。

- **第 42 轮 24h 审计深挖修复（社群日报「修复时长」与事实源不符）**：#80（8172383）的 news 标题/详情、`daily.summary`、takeaways 共 4 处把社区登录故障写成「约 2 小时内修复」，但 day 文件时间线是 17:44 小锤报障 → 21:56 群友实测「可以了」≈ 约 4 小时（12 分钟）（18:13 开始修复 → 确认恢复也约 3 小时 43 分），「2 小时」无法从事实源指认。4 处统一改「约 4 小时」；「约 N 小时」散文表述与 day 文件时间戳差的核对存在多种口径（从报障还是从开始修复起算），机械门禁会瞎猜口径误伤，有意不加——管道 prompt 侧准确性，依赖审计抽查。test 398（community-digest 契约 10/10 复跑绿）。

- **第 41 轮 24h 审计深挖修复（codes 保鲜第六轮 ja 页 expiryDate 英文形态孤例 + 门禁）**：#79（a1326d3）把 HEARTHFIRE-2026 延长至 11月30日时，sync-codes fan-out 把首个语言行（en `expiryDate: 'Nov 30'`）的整组值原样复制到无显式 ja 行的 ja 页——ja 页 8 个 expiryDate 中 7 个是『10月31日』式日文形态，唯独该码静默翻成英文『Nov 30』（schema 是 `z.string().max(40)` 自由形态，build/既有三层门禁均不拦；正文『11月30日へ延長』与 frontmatter 同页形态割裂）。现 ja 值改『11月30日』对齐同页形态与高亮 detail；`tests/codes-consistency.test.ts` 新增第四组检查（非默认 locale 的 expiryDate 不得以英文月词开头，en 作为 fan-out 源 skipIf 豁免 + 正则活性自防，无时钟依赖），同族 fan-out 形态回退由纪律变红灯；test 395→398。根治面（codes-sync.csv 给 ja 显式行）在仓外管道 prompt，本门禁为仓内兜底。

- **文档漂移审计修复批（课 11 提问计数对齐 CLI 实况 + 交互默认语言表述补全；零代码变更）**：七天漂移审计发现手册课 11 的「15 题 / 15-question」口径与 CLI 实际不符——`apply-template-i18n` 词典 qGameName…qProceed 共 **18 问**（与 AGENTS「18 项答案」既有口径一致），课 11 对照表 15 行（平台/开发商/类型并作一行、末尾「Proceed?」确认不占行）仅覆盖 17 问（9dc43a9 课诞生即有的旧账，659f96e 窗口内编辑该课时未顺手纠正）；现 zh/en description+tldr 四处计数改 18 问、表格后补「15 行覆盖 17 问 + Proceed 确认（输 `y` 才写文件，回车安全中止）」说明；交互语言提示补「回车按系统 LANG 推导默认」（apply-template.md 导语 + 课 11 en+zh）+ README 快速开始 zh/en 补 `--lang zh` 一句；课 11 `updated` → 2026-10-07。

- **第 37 轮 24h 审计深挖修复（社群日报 summary 条数与 stats 内部矛盾）**：#73（10-04 日报）的 `daily.summary` 写「假期安静日（13 条）」，同日 `report.stats.messages` 是 12（管道自己的 stats 提取文件 `stats-2026-10-04.json` 同为 12；13 系 day 文件含「拍了拍」系统事件的行数）——社群页同一屏幕同时渲染两者（`CommunityHighlights.astro` daily 带 :221 与 stats 卡 :263），公开数据自相矛盾；49 期全量对照仅此一期失配（10-03 前例 2==2）。summary 对齐结构化 stats 改 12，并按 33 轮 codes 月锚点门禁先例新增契约测试：summary 括号内「N 条」出现时必须等于同日 `stats.messages`（缺席优雅跳过 + checker 零命中自防假绿），同族漂移由纪律变红灯；test 394→395。

- **第 36 轮 24h 审计深挖修复（ui.ts 重写区域正则单源化）**：c98602d 新增的契约测试「ui.ts 重写区域外不得引用可剥离 locale 标识符」里，`const messages` 字面量的剥除正则是测试内联副本——与 `rewriteUiTs` 的 `messagesRe`（apply-template.ts）是两份独立文本，界定「区域外」的正确性完全依赖两者逐字节同步，任一侧改动即静默漂移（漏报方向=契约假绿）。现按 `UI_IMPORT_BLOCK_RE` 先例提为 `UI_MESSAGES_BLOCK_RE` 单源导出（lib/apply-rewrites.ts），CLI 与契约测试同源引用，该契约的界定面从此不可漂移；零行为变更。

- **第 35 轮 24h 审计全面修复批（双语 CLI 收尾 ×2 + getUi 只读契约硬化 + 语言提问逃生口）**：① en 表 3 处计数行（清除 demo 文章/脚手架创建/官网页删除）在 i18n 化时把单复数折叠成 `article(s)`/`file(s)`——发版横幅「脚本/非交互运行输出字节不变」的声明在这 3 行严格不成立（n=1 时输出与 i18n 前不同），现恢复与 i18n 前逐字节一致的复数处理并加契约测试钉死；② 「下一步」图标指引的陈旧手册指针：en 沿用 v2.8 手册重编号前的 "chapter 3, step 5"、zh 新翻译忠实复制成「第 3 课第 5 步」——图标更换实际在课 11（rebrand-your-site，`pnpm gen-assets`/favicon.io 两条路），en+zh 同步改指课 11；③ 语言提问拒绝语补 `--answers` 逃生口提示：交互 TTY 里整段粘贴 18 行旧答案会被语言提问逐行拒绝耗尽（fail-visible 但用户易困惑），拒绝语现直接指路正确工具——重试封顶有意不做（封顶会把粘贴场景变成后续答案静默错位，比可见循环更危险）；④ getUi 返回值深冻结：模块级缓存对象与 `en` 模块表共享嵌套引用（deepMerge 浅拷贝 base、数组按引用赋值），任一调用点就地变异会把投毒静默扩散到 en 与全部 locale 视图——现 `en`/`ja` 模块表与全部 getUi 结果（含未知 locale 路径）深冻结，变异在 strict 模块响亮 TypeError 而非静默串味（全仓 ~22 调用点已逐一核验只读，冻结契约由 i18n-smoke 契约测试钉死：深度冻结 + 变异抛错）。⚠️ ④ 初版把 `deepFreeze(ja)` 裸标识符写在 CLI 重写区域外——apply-template 对 fork 会重写 ui.ts 的 import 块并剥掉未选 locale（`ja` 被删），fork 真实构建炸 `ja is not defined` ReferenceError（demo 构建八门禁全绿盲区，CI e2e-template job 抓住；本仓「仅真实模式触发」类第四例）——改为遍历 `messages` 冻结（重写安全），并新增契约测试钉住「ui.ts 重写区域外不得引用可剥离 locale 标识符」（剥注释后扫描，`en` 豁免=每 fork 必选）。docs/apply-template.md 导语补「批量粘贴走 `--answers`」提示；test 390→394。

## [2.37.0] - 2026-10-03

### Added

- **`pnpm apply-template` 双语界面（中/英）**：CLI 提问与进度输出此前只有英文，中文用户初始化站点要对着满屏英文答题。现新增 `scripts/lib/apply-template-i18n.ts` 双语词典（en/zh 键级对齐，结构类型 + 契约测试双向钉死），交互 TTY 运行开头先问一句「选择界面语言 / Select CLI language」（输入 1 即全程中文；回车取 LANG 环境变量推导的默认）；非交互通道（`--answers`/管道/CI）**永不提问**、缺省英文——18 项答案位置序与 E2E 钉死的英文输出标记（`Base config complete` 等）字节不动，需要中文时加 `--lang zh`（或 `--lang=zh`，支持 zh-TW 等地区标签，非法值响亮退出）。中文界面同时接受 `是` 作为 y/N 确认。边界：共享 lib 层（apply-rewrites）的模板漂移诊断与脚本模式的 answers 文件报错保持英文（开发者/CI 面向）。语言提问经 `rl.ask` 直连、以 `isTTY && !scripted` 门控——绝不消费脚本答案队列的行（LinePrompt FIFO 会排队一切输入）。文档同步：docs/apply-template.md（导语 + 逃生口清单）、学习手册课 11（en+zh 双语提示块 + updated 日期）；`tests/apply-template.test.ts` 新增 6 条契约（zh 键集镜像 / en 表保留 E2E 钉死短语 / `--lang` 解析矩阵 / env 默认语言 / 语言提问 TTY 门控 + 不走脚本答案队列的静态钉）。

### Fixed

- **demo 站 locale 猜测路径 404 兜底**：`/zh`、`/zh/`、`/en`、`/en/` 四个裸路径线上全 404（2026-09-28 外部访客直访 `anvil.wiki/zh` 撞 404 实证，社群日报 #65 立案；与 09-05「首页语言入口缺中文」同家族）——demo 的中文层只在 `/zh/landing/…`（项目官网中文版），英文首页在 `/`（默认 locale 无前缀），而 Cloudflare 只对解析到真实资产的路由补尾斜杠，死路径直接 404。`public/_redirects` 新增 4 条精确 301（`/zh` 两形态 → `/zh/landing/`，`/en` 两形态 → `/`），沿既有约定带斜杠/裸形态各一条；`tests/redirects.test.ts` 契约扩为两类规则（手册旧 slug 36 条 + locale 入口 4 条，6→9 条测试），新类钉死精确集合/目标活路由文件在位/源路径永无活路由（防 301 遮蔽真页）。文件仍属 demo 层，fork 随 LANDING_PATHS 双通道整体删除，零 fork 影响。
- **文档漂移修复批（七天变更对照审计，零代码变更）**：① `tools/anvil-ops/README.md` 顶部 Status 行 1.0.5→1.0.6（v2.36.1 随批发 npm 漏更——同型第二例，1.0.4→1.0.5 曾由 2026-09-16 漂移审计批修正）；② `docs/development.md` §4 发版清单新增第 6 步：随发 anvilwiki-ops 时 package.json 版本与 README Status 行同步，堵住该无门禁同步点的复发根因；③ 手册附录 C 命令速查（en+zh 双语对称）收录 `pnpm init-indexnow-key`（v2.36.0 新命令此前缺席速查表），顺修同页三处计数/描述漂移：命令 21→17 条、术语 30+→28 个、zh 描述「按拼音/字母排列」与 tldr「工程类」分组对齐正文实际（按主题归拢，三组）；④ 开发手册第 7 课 ai-ops（en）排障清单的「当前版本线 1.0.5」提法同步 1.0.6 并补 1.0.6 变更（insights 走 worker offload）。
- **codes 页保鲜第五轮补漏：title/description 月锚点跟随（en+ja）+ 门禁**（第 33 轮 24h 审计发现）：#67（ecc366b）按 EMBERFALL-2026 自身到期日（9月30日）翻过期时同步了 frontmatter/summary/正文/首页高亮四面，但 en title 仍写 "(September 2026)"、en description 仍锚定 September、ja 同两处仍写 2026年9月——与 lastModified 2026-10-01 及正文「October 1 验证」同页自相矛盾（第 23 轮正文面残留的同族新例，背离 acf46a7 先例「标题/描述/摘要同步更新到 N 码口径」，且 check-content/refresh-audit/consistency 三层门禁均不覆盖该面）。现 en+ja title/description 翻到 October/2026年10月；`tests/codes-consistency.test.ts` 新增第三组检查（title/description 出现月锚点时必须等于 lastModified 年月，缺席优雅跳过，无时钟依赖），同族漂移由纪律变红灯。
- **第五次全项目代码审查全面修复批（工作流 28 文件分片评审 + 独立复核 10/10 确认；0 高 / 1 中 / 9 低）**：①中=**consent 字面量契约收口**——`aw-cookie-consent`/`aw:consent-accepted` 硬编码于 CookieConsent（打包模块看不见 frontmatter import）/AdsterraSlot/MobileAnchorAd（is:inline 无法 import）三组件脚本，shared-ui.ts 导出常量在 src/ 零 import、零测试钉住，fail-closed 方向=任一侧单改则同意读不到、事件永不命中、广告静默永不加载；且同步注释口径互相打架（shared-ui 说 two、CookieConsent 说 three）。新第 24 套件 `tests/consent.test.ts`（4 条）按各文件赋值形态把三处字面量钉到 canonical 导出，四处注释统一口径并指向测试。②低×9：landing.ts 删 v2.25.0 残留悬空注释（git log -L 坐实旧单行描述的复数机制不存在）；根除 `NavigationItem.order` 死字段（全仓零消费者、菜单顺序=数组顺序语义不变，接口+四值+apply-template 生成串+docs/apply-template.md「order 必填/控制排序」误导表述四面同步）；content.ts 同模块双 import 合并（`export { parseEntryId }` re-export 保留，lib/navigation.ts 依赖链不动）；getUi 非默认 locale 加模块级缓存（实测 deepMerge 12.9µs×~290 调用≈4ms/构建，量级微小，~20 个调用点全只读已逐一核验，缓存对象共享契约入注释）；删 ui.ts `t()` 死代码（23 处 import 零消费，与 getUi 结构化类型路线相悖的 unknown 返回）；`isLocaleSafe` 的 `in` 原型链判定（'toString' 也命中）改用 routing.ts `isLocale` 单源；covers.ts 封面拼 frontmatter 三处 replace 全改函数回调（字符串模式会展开标题/描述里的 `$'`/`$&`/`$1`/`$$`——`$'` 把正文拖进 frontmatter、`$$` 静默吞美元符且 build 不红，v2.7.1 apply-rewrites 同类根治，covers.test.ts 补 $ 序列不变形契约）；llms.txt 删与 site.description 双源漂移的硬编码分类枚举句（items vs item locations 已现漂移，上方 `> ${site.description}` 枚举同批分类信息零损失）；rss.xml `<language>` 改用 defaultLocale（同文件三处在用的单源，唯独它写死 'en'）。③附带：eslint ignores 补 `.zcode/**`（工作流 hub 的 .dwf.ts 草稿为 gitignored 工具态，其方言语法炸 TS parser，本地 lint 门禁误红）。test 385→390（+consent 4/+covers 1）、套件 23→24、八门禁全绿（check-links 11,848 链接）、apply-template EOF 干跑冒烟 exit 0。

## [2.36.1] - 2026-09-27

### Fixed

- **rewriteSiteTs 重跑值感知化：site.ts 手填的可选字段不再被静默清空**（M1）：模板在 site.ts 写死 `contactEmail: ''` 与裸 `social { official }`，重跑 Initialize/`pnpm apply-template` 会用空白模板整体重写 `export const site` 块——fork 用户手填的 contactEmail、social.discord/youtube/twitter/reddit、sameAs、defaultAuthor 全部静默消失（wrangler `[vars]` v2.29.0 同类洞在 site.ts 面的残留）。现读取现值（与 `parseSiteTsIdentity` 同 `tsField` 锚点，双引号手改文件同样读得回），非空且非 demo 占位（新注册表 `DEMO_SITE_OPTIONAL_VALUES`，与 `rewriteWranglerVars` 同一值感知哲学）的字段随重写原样带回；present-but-unreadable（压缩单行对象、非字面量数组项）逐字段 stderr ⚠️ 后才丢弃——破坏性方向永不静默。demo 首跑输出与旧模板字节一致（占位照常清空、零多余产出），注册表导出供契约测试对 shipped site.ts 做漂移守卫。
- **rewriteLocaleJson 重跑保留用户手写 overview 文案，home 覆盖非骨架现值前 stderr ⚠️**（M2）：overview 原先每次重跑整体替换为生成的占位文案（v2.6.3 有意保留的语义，理由=防 demo 游戏文案泄漏）——用户手写的分类页标题/描述被静默打回模板腔。现以 `isDemoLocaleContent`（locale 删除路径同款判定）为门控：仍带 demo 站名=首跑，整体覆盖语义原样保留；非 demo=重跑，同 key 的手写 `overviewTitle` 保留、`overviewDescription` 仅在真正编辑过时保留（上一轮占位经 `isPlaceholderOverviewDesc` 判定重新生成）——防泄漏与保文案两全。home 预设仍是每轮显式选择、仍然覆盖，但覆盖非机器骨架现值（手写 FAQ 项或自定义高亮标签）前先 stderr ⚠️ 并指路 preset "keep"，与 demo 内容清理同一 warn-before-destructive 契约。
- **check-content 图片包裹链接对规则 4/5/6 隐形根治**（M3）：`[![alt](/images/a.webp)](/bosses/x/)` 形态（封面图包页链）原先被旧内联负向后顾正则从外层 `[` 锚定、捕获到的是图片资产 URL——页链既不进尾斜杠/语言前缀检查也不计内链数，规则 4/5/6 对这类链接整体失明。现提取逻辑抽为新纯函数 `scripts/lib/link-scan.ts`（剥离图片语法后提取页链），资产 href 经共享豁免表（低-19）退出计数与形态检查。
- **sync-codes 新增 reactivated 独立统计桶，expired→active 复活码 CLI 打 ⚠️**（M4）：`MergeStats` 原先只有 added/updated/expiredFlipped/unchanged，expired→active 的复活混进 updated 桶零可见性；而游戏周年复刻复活旧码是合法场景，「复活码」同时也是 CSV 过期/误读行的经典特征。现复活仍应用不拒绝（`reactivated` 独立计数），CLI 对每一例打 ⚠️——信号而非意外；`tests/sync-codes.test.ts` 补齐该方向契约测试 ×2。
- **其余低级修复（低-1…低-27，共 27 条，五路并行修复批）**：
  - **初始化/重跑面**：主题色 prompt 重跑默认值从 globals.css 现值反推 hex（首跑默认 `#f97316` 不变）（低-7）；`--answers` 模式 `askBool` 补 `.toLowerCase()`，`'Y'` 现在判 Yes、与交互模式一致（低-8）；空分类时 `rewriteNavigationTs` 产出合法空数组 `[]` 而非 holey 字面量（低-9）；new-post 的 category 输入规范化 + 路径穿越/控制字符拒绝 + frontmatter 引号转义（低-10）；new-locale 改用 lib 单源 locale 校验/标识符注入/标签表 + 原子写（新 `scripts/lib/atomic.ts`），zh-tw/pt-br 不再被拒（低-17，`docs/apply-template.md` 的「`pnpm new-locale` 暂只支持两字母码」旧表述同步更新）；authors.ts demo 清理正则下沉 lib 单源 + cleaned===src 时 stderr ⚠️ + 真实文件契约（低-18）。
  - **检查脚本面**：check-sitemap 子 sitemap 拉取失败从静默 continue 改为合成失败结果响亮 exit 1（谎言注释修正）（低-1）；check-i18n 非默认 locale 的 `JSON.parse` 包 try/catch，坏 JSON 按模板缺陷计入 missingUiKeys 打同口径 ❌，不再裸堆栈（低-2）；资产扩展名豁免表单源化为新 `scripts/lib/asset-extensions.ts`（check-content/check-links 两表并集逐组裁决，两脚本改 import）（低-19）；check-config domain 正则双引号容差对齐 + template-audit draft 扫描改 frontmatter-only 口径（低-20）；navKeys 正则加前置界定（+注释剥离守卫），check-config 与 template-audit 两处同改（低-21）。
  - **sync-codes/bulk-new-posts 面**：表头重复列（`code,code`）从静默读第一列改为响亮 error，sync-codes lib 与 bulk-new-posts 两处同步（低-5）；`parseCodesBlock` 拒绝既有 frontmatter 中的重复 code（原 merge last-wins 静默折叠 + 统计 unchanged）（低-6）；bulk-new-posts 新文件直写改同目录 tmp+rename 原子写，崩溃不再留下会被重跑 `existsSync` 永久跳过的截断文件（低-4）；新建 `scripts/lib/slugify.ts`，Unicode slugify 连同 doc 注释逐字搬出 bulk-new-posts.ts 改 import（低-22）。
  - **生成面与站点源**：gen-assets 缓存 manifest 裸 `JSON.parse` 改 try/catch + 全量重生成降级，manifest 写入改 tmp+rename 原子替换（低-3）；新建 `scripts/lib/fonts.ts` 单源化 Noto CJK 下载 URL，从可变 main 分支钉到 release tag Sans2.004，gen-covers/gen-assets 两份重复常量合一（低-23）；gen-assets favicon.svg 的 game initial 直插 SVG `<text>` 前做 XML 转义，`&`/`<` 首字符不再产出非法 XML（低-27）；authors 注册表内部 URL `/about` 补尾斜杠 + seo.test 注册表尾斜杠门禁断言（低-15）；面包屑 JSON-LD 两处 Home item 改用 `homeUrl(locale)` 拼接 + 补尾斜杠断言（低-16）；CookieConsent 升 `z-[60]` 并以注释固化层级契约（低-24）；404 页五条英文硬编码收进 `shared.notFound*` JSON 键（en/ja 双语），组件改用键值（低-25）。
  - **workflow 与 anvil-ops 面**：content-pipeline.yml `gh issue close` 的 `|| true` 改 `|| echo "::warning::close failed — previous audit issue left open"`，close 失败不再静默（低-12）；setup.yml 补 `concurrency: { group: setup-init, cancel-in-progress: false }`，双击触发的并发 Initialize 不再竞写 `chore/init-from-template` 分支（低-13）；anvil-ops 的 insights MCP 工具不再主线程直调 `collectInsights`，改走 worker 线程 offload（新增 insights 通道），对齐 audit 工具接线（低-14）；六个 workflow 文件共 8 处 `pnpm/action-setup` 的 `version: 11.1.1` 输入删除，pnpm 版本单源化到根 package.json 的 `packageManager` 字段，`tests/workflows.test.ts` 补对齐契约防回退（低-26）。

## [2.36.0] — 2026-09-23

### Added

- **IndexNow 新 fork 零环境变量初始化**：`Initialize AnvilWiki` 与本地 `pnpm apply-template` 现在都通过同一个 helper 在仓库根首次生成 `.indexnow-key`（64 位 hex），重跑严格复用；新增 `pnpm init-indexnow-key` 供旧站迁移或明确轮换使用。key 按 IndexNow 协议本来就需要公开为 `/<key>.txt`，因此仓库文件不是 secret。postbuild 与 `pnpm submit-indexnow` 均优先读取这个明确单文件来源，v2.34.0 删除的 `public/*.txt` 模糊扫描与提交时临时生成流程继续保持删除状态。

### Changed

- **IndexNow 自动 workflow 不再要求新 fork 手工配置两份 Repository/Cloudflare Variables**：成功的 `main` push CI 后先 checkout 并探测配置；key 优先 `.indexnow-key`、旧 `INDEXNOW_KEY` variable 仅作兼容回退，站点地址按 `wrangler.toml` → `src/config/site.ts` → 旧 `SITE_URL` variable 顺序解析，避免遗留 variable 覆盖仓库现值。未初始化/缺配置的 fork 在安装依赖前退出且零 IndexNow 请求；已有 env-backed 站点无需迁移即可继续工作。原有「等待精确 Cloudflare commit → 校验线上 key → 读取生产 sitemap → 429/5xx 重试」安全链保持不变。
- **IndexNow 文档改为零配置主路径**：deployment、apply-template、学习手册双语 integrations/get-on-google/命令速查、PRD、`.env.example` 与 AGENTS 同步；旧 `INDEXNOW_KEY` 明确降为兼容覆盖，不再作为新站推荐配置。IndexNow 单测新增 3 条（根测试 322→325），真实 apply-template E2E 额外钉住「首次生成 → 重跑不换 key → postbuild 输出同一 `/<key>.txt`」。
- **文档保鲜批**：docs/ads.md「Adsterra 允许这样挂吗（政策边界）」与手册课 22 enable-ads（en+zh）接入主路改写（合规三条件=广告可见/按原始尺寸/一份代码一个位；Popunder/Social Bar 属行为触发型格式不进 iframe，head 直贴段同步）；PRD §3 架构树运维脚本计数 15→16（`init-indexnow-key` 入枚举，七天文档漂移审计发现、#57 同批漏网）。

## [2.35.2] — 2026-09-22

### Fixed

- **demo codes 页正文与 frontmatter 自相矛盾根治**（第 23 轮 24h 只读风险审计发现①，中）：6622d58（#42，09-15）把 ANVIL-DAWN 按到期日翻过期时未同步正文，en/ja 正文首段自此宣称「三码有效含 ANVIL-DAWN（9月15日到期）」、验证日停在 2026-09-07，奖励表与序盤/中盤/周回三实例及兑换第 4 步仍以现在时推荐 FORGE-2026/EMBERBORN/ANVIL-DAWN 三个已过期码；18a99c1 摘要改「四码」后同页互斥升级。过期码被宣传为可用 = v2.35.0 中-2（首页高亮）同缺陷家族的正文面残留，四轮保鲜 CI 全绿实证无门禁可拦。现 en/ja 正文首段/兑换第 4 步/奖励表过期行/三实例/来源模式节全部对齐 frontmatter 四码口径：过期码过去时+年度复刻框架（与页内「historically returns each year」设定自洽），验证日 2026-09-22。
- **首页 codes 高亮补齐第四个 active 码**（发现②，信息级）：en/ja.json `home.explore` badge-list 仍是 22 轮对齐时的三码，HEARTHFIRE-2026 缺席——高亮集落后于 codes 页 active 集，且 refresh-audit 只查「过期标 Active」「未知 label+过期日期」两个方向，缺席方向无检查。现两语言各补 HEARTHFIRE-2026（detail/expiry 逐字取自各语言 codes 页 frontmatter），恢复中-2 的「高亮集==active 集」对齐契约。

### Added

- **`tests/codes-consistency.test.ts`（第 22 套件）**：①home explore badge-list 高亮标签集 == codes 页 frontmatter active 集（en/ja 双向集合相等）——「保鲜批只轮换 codes 页不动首页高亮」从纯纪律变 CI 红灯；②codes 页正文验证日句（en "full test history for this pass is …"／ja「今回の検証日は…」）必须等于 frontmatter lastModified——「保鲜批只动 frontmatter 不动正文」同型漂移变红灯。两条契约均无时钟依赖不 flaky；验证日句缺席时优雅跳过、在而不可解析则红（对齐 refresh-audit 退化检查先例）。AGENTS 套件清单 21→22 同步。

## [2.35.1] — 2026-09-21

### Fixed

- **workflows.test 的 python 契约测试加 python3 可用性守卫**（第 22 轮 24h 只读风险审计信息级①；本轮五类高置信风险零发现）：`setup.yml [vars] python 通道行为级契约`真执行 python3，无 python3 的开发机（典型=裸 Windows）上 `spawnSync` ENOENT 使 `res.status` 为 null、五个执行型测试以费解的 `python rewrite failed:\nnull` 直接红——现以 `python3 --version` 探测，不可用则整组 skip（注释写明缘由），纯字符串契约（DEMO_VALUES↔DEMO_VAR_VALUES 漂移守卫、YAML 形状断言）不受影响照跑；CI ubuntu 恒有 python3，门禁强度零变化，仅本地体验从「红」变「明确跳过」。
- **buildHomePreset 的 pickHref 替换按 preferred 键记忆化**（第 22 轮 24h 只读风险审计信息级②）：codes preset 有两个 "codes" 槽位（快开卡 + explore「Active codes」高亮），原实现各槽独立选「首个未占用类」——4 类全选且不含 codes 时先到的槽占住 cats[0]、后到的槽落到 cats[3]，两个 codes 槽指向不同替换页且警告重复发两遍。现同 preferred 键恒同替换页（`substituted` Map 记忆化），警告收敛为一次。`tests/apply-template.test.ts` 新增两槽一致性契约 + codes 入选基线不变契约。

## [2.35.0] — 2026-09-20

### Changed

- **setup.yml 的 [vars] python 通道升级为值感知**（第三次三维代码审查高-1；JS 通道 v2.29.0 同类洞的残留，两审查代理独立命中）：原实现把整个 `[vars]` 段替换为空白模板、只有模板外未知键保留——fork 用户填好的 Giscus/GA/Adsterra/CF beacon/INDEXNOW_KEY 在重跑 Initialize（工作流自己宣传的流程）时被静默清空，且 GITHUB_TOKEN PR 不触发 CI、workflow 内 build 因组件 env 门控照常绿，合并即评论/统计/广告静默熄火。现按 JS 通道 `rewriteWranglerVars` 同口径解析现值（双引号含转义/单引号/裸标量/行尾注释；注释态槽位有值时翻正），非空且非 demo 值原样回填，SITE_URL 恒随输入；JS 通道的 Giscus 'Announcements' 配对规则一并折入（防首跑半残配置）。python 内 demo 值集合标注为 `DEMO_VAR_VALUES` 镜像，`tests/workflows.test.ts` 新增行为级契约（真执行 python3：用户值存活/demo 值重置/未知键存活/二跑字节幂等）+ 双通道 demo 值漂移守卫（import 注册表比对硬编码集合）。
- **apply-template 为新选语言写出的 locale JSON 不再缺 76 个 UI 键**（高-2）：原 `rewriteLocaleJson` 对磁盘不存在的 locale 从 `{}` 起步只重建 site/footer/nav/overview/home，fork 选任何非 en/ja 语言后首次 CI 的 `check-i18n --strict-ui` 必红 76 个 missing（`$schema`+`search.*`+`shared.*`）；姊妹脚本 new-locale.ts 整份克隆行为相反。现以默认语言（'en'，恒为首个处理）**重写完成后**的输出为克隆基底（杜绝 demo 身份泄漏），reset 幂等地覆盖身份命名空间；footer `playGame` 加入 reset 面（demo 的 "Play Anvil Quest" 原会经克隆链泄漏进每个新 locale）。`tests/apply-template.test.ts` 新增克隆契约（键集 parity=strict-ui 等价/零 demo 身份串/nav·overview 按所选分类）。
- **demo 首页 codes 高亮与 codes 页 frontmatter 对齐**（中-2 数据面，en/ja 双语）：en.json 把已过期（frontmatter `status: expired`，Aug 31）的 FORGE-2026/EMBERBORN 标 badge "Active" 渲染上生产首页，与「codes 自动保鲜」卖点直接打脸；ja 侧漂移更重（reward 文案与 codes 页互不一致、ASHENKEEP 反标「近日期限切れ」）。现两语言统一换成当前三个真实 active 码（EMBERFALL-2026/ASHENKEEP/NEWPLAYER），reward 与 expiry 逐字取自各语言 codes 页 frontmatter。
- **site.ts 的 description 改为诚实口径**（中-3）：v2.6.0 判定「Updated daily by the community」不实并修了 en/ja.json，但 site.ts 这个第二站点描述源漏网至今，经 Organization/WebSite JSON-LD、RSS、llms.txt、HomePage meta 四消费面散发。现与 en.json `site.description` 逐字一致（"Every guide carries a last-verified date"）。
- **aria-label 硬编码英文清零**（低-6）：ListPage/TagListPage/RecentPage/TagsIndexPage 面包屑改 `shared.breadcrumbAria`（ArticlePage 先例的补全）、WikiSidebar 改新增的 `shared.wikiNavAria`（en/ja 同位镜像键）、HandbookChapter/HandbookManualList 改用既有可见标题文本（零新键）。ja 读屏不再播英文。
- **空 `/recent/` `/tags/` 页空态 noindex**（低-3）：四个页面文件按各 locale 空态传入 noindex（RecentPage/TagsIndexPage 补 prop，LocaleLayout→BaseLayout 既有透传链零改动），对齐空分类薄内容治理与 ListPage 先例；sitemap 侧排除有意不做（页面侧 noindex 已消除矛盾信号）。
- **astro.config sitemap/草稿判定两处加固**（中-5/低-1）：`filter` 的裸 `decodeURIComponent` 对裸 `%` slug（`100%-off.mdx`）抛 URIError 炸整个 build——抽 `decodeSitemapPath` 安全 helper 与 `serialize` 共用（解码失败保留原始 pathname，消除防御不对称）；draft/noindex 正则放宽容忍 YAML 行内注释（`draft: true # 待核实` js-yaml 解析为 true 但旧正则不匹配 → lastmod 仍进 sitemap），`[ \t]` 而非 `\s` 防 `#` 吞换行跨行误配。
- **per-article noindex 的语言版本退出详情级 hreflang**（低-2，实现为两表裁决）：`buildLastmodMap` 拆 `localeCoverage`（含 noindex，继续喂 `fallbackDetailPaths`——否则 noindex 英文文章的 /ja/ fallback 变体会漏回 sitemap，v2.27.0 回归）与 `detailCoverage`（剔 noindex，喂详情 alternates）；页面侧 `localesForEntry` 同规则。categoryCoverage 有意不动（分类列表页本身可索引）。

### Added

- **check-content 新增规则 7（error 级）：frontmatter `category` 必须等于文件目录段**（中-4）——原全链路（zod 管 frontmatter/audit 管目录∈nav）无人比对二者相等，错位时 URL 按目录、JSON-LD/prev-next 按 frontmatter 静默指向 404 且 check-links 扫不到 JSON-LD。
- **refresh-audit 新增首页高亮 ↔ codes 页对账**（中-2 门禁半边）：`home.explore` badge-list 高亮与同语言 codes 页 frontmatter 逐码比对（frontmatter expired 而 badge 非过期词汇 → P0；label 不在 codes 页时退化为 detail 日期检查，保守偏置防误报）——本批数据修复前该矛盾三道既有门禁全绿灯。
- **template-audit 换皮残留扫描新增不实承诺措辞标记**（中-3 防复发）：`updated daily by the community` 全 src/** 大小写不敏感扫描（⚠️ 不改 exit 0）。
- **E2E 补 `check-i18n --strict-ui` 步骤**（e2e-apply-template.mjs）：E2E 此前只跑 check-config——「仅 fork 特定输入触发」类门禁红（如高-2 的 76 缺键）全在盲区，本批高-2 修复恰好被该步骤端到端覆盖（answers 选 zh 走克隆路径）。
- **changelog.test.ts 新增版本钉**（低-12）：`PROJECT_VERSION`（landing-shared.ts）必须等于 package.json `version`——版本五处同步从纯手工清单升为门禁（对齐 changelog/agents-consistency 两个「事故→门禁」先例）。
- **`shared.wikiNavAria` UI 键**（en/ja 同位镜像）。

### Fixed

- **移动端文章页 BackToTop 遮挡 Adsterra 锚条关闭钮**（中-1）：`bottom-5 right-5 z-40` 的回到顶部按钮与 `z-30` 锚条右上角 × 坐标重叠约 90%（375px 视口实测），点「关闭广告」实际触发回到顶部、锚条永不消失——v2.28.0 锚条上线时未与既有 BackToTop 做坐标协调。现锚条 reveal 时经既有 `has-mobile-anchor` body class 把按钮上移到条上方（`bottom: 78px` + env(safe-area-inset-bottom) 双行级联，与同文件既有 env() 降级写法一致），零新 JS，零广告 fork 不受影响。
- **apply-template 脚手架 description 分类 key ≥11 字符时超 schema 上限**（中-6）：硬编码模板串长度=144+2×len(key)，`walkthrough` 即超 `z.string().max(165)`——CLI 全程 ✅、fork 首次 build 才炸且报在用户没写过的 getting-started.mdx 上。新纯函数 `buildScaffoldDescription`（len(key)=30 仍 ≤165，超长回落固定短句），对齐 bulk-new-posts 既有防御。
- **buildHomePreset 首页预设写死死链**（中-7）：codes 预设写死 `/codes` `/bosses`、guides 预设写死 `/guides`，用户所选分类不含对应 key 时首页死链、fork CI check-links 红（popular 预设的动态写法是同文件内正确参照）。现确定性归一：首选 key 不在 cats 时替换为未占用的真实 key 并 stderr ⚠️。
- **check-config navKeys 解析加固**（低-9）：正则只收单引号（手改双引号的 fork 门禁对 nav 维度静默失效）→ 放宽 `['"]` 与 template-audit 同款；解析结果为空从真空 ✅ 改为 error 退出（对齐全仓「解析失败必须响亮」契约）。
- **其余低级修复**：llms.txt 排序锚定 `defaultLocale`（低-4，构建机 ICU 漂移，同 content.ts:191 先例）与三个项目页条目移出 `## Handbook` 组（低-10，新增 `## Project pages`）；rewriteLocaleJson 损坏 JSON 从静默重建改 ⚠️ 告警（低-7，对齐「读不出绝不改」哲学）；clear-demo-public 删除行改 stderr 与孪生脚本对齐（低-8）；i18n-smoke 从 4 文件白名单改目录遍历+数量 sanity（低-11，新增 locale 路由文件不再漏扫描）；ListPage 描述兜底链删除永不可达尾项、空串真正回落标题（低-5）；content-pipeline.yml `gh issue create || echo` 改 `::warning::`+exit 1（低-13，evergreen 审计链断链不再无声）；setup.yml FORKER 块 `re.sub` 改 `re.subn` count==0 时 stderr ⚠️（低-15）+ clear_demo_content 输入描述改为如实表述「你的文章重跑会被保留」（低-16，v2.25.1 content-aware 行为的对齐）；anvil-ops MCP submit watchdog 超时文案补锁自救指引（超时遗留锁删除路径，worker 同 pid 陈主探测不可见）。

## [2.34.0] — 2026-09-20

### Changed

- **IndexNow key 单源化：移除 public/ key 文件兼容通道与本地生成流程**（第 21 轮全项目红队审计 P2 闭环；fork 常规 merge 零迁移，曾用旧手工流程的站见下）：
  - **删除 `public/39a73e….txt`**（v2.33.0 之前的旧代 key 文件，commit a536be6）：该文件在生产持续伺服=旧 key 一直是有效所有权凭据（且随 git 历史永久公开，任何人可持旧 key 对 anvil.wiki 提交 IndexNow）；同时它不在 `DEMO_PUBLIC_FILES`，每个 fork 的 dist 都带着它。现文件删除+登记进 `DEMO_PUBLIC_FILES`（精确名规则），旧树初始化的 fork 重跑 setup.yml 时会被 `clear-demo-public.ts` 清掉。**轮换面从「四处」更正为「三处活跃副本+第四处=已部署旧 key 文件本身」**，`docs/deployment.md` 轮换节补这条与删除义务。
  - **`submit-indexnow` 移除 `detectCommittedKey` 扫描与 `generateLocalKey` 生成**：原兼容路径会拾取 public/ 下任意内容=name 的 .txt——第 21 轮实证：本地无 env 运行曾静默选中 demo 旧 key（`Key source: public` 干跑复现），fork 同理会把提交挂到 anvil.wiki 的 key 下。现在两种模式都要求 `INDEXNOW_KEY`（环境变量或本地 `.env`），未配置响亮失败并指向 deployment.md。
  - **`loadLocalEnv`（scripts/lib/indexnow.ts）**：tsx 不像 astro/Vite 那样读 `.env`——v2.33.0 记录的「本地 .env 双通道」此前是死配置。现在 `submit-indexnow` 与 `write-indexnow-key`（postbuild）启动时加载 `.env`（已有环境变量优先；文件缺失静默；解析失败 ⚠️ 不阻断）。本地 `pnpm build` 自此也会按 `.env` 产出 `dist/<key>.txt`。`tests/indexnow.test.ts` 补 loadLocalEnv 行为测试与 fallback 移除文本契约。
- **wrangler.toml [vars] 重写保留模板清单外的自定义键**（第 21 轮 P2）：`rewriteWranglerVars` 与 setup.yml python 通道此前只重发 22 个模板键，fork 自加的 env（未提交即不可恢复）在重跑时被静默丢弃且零警告——对照 nav/文章通道的 warn-and-keep 哲学属漏网。现两通道均把未知键**原样保留**在 [vars] 段尾（附一行哨兵注释，逐键 stderr ⚠️），重跑字节幂等；契约测试钉保留+警告+幂等（JS 行为级）与哨兵行（python 文本级）。
- **setup.yml 三处假成功/静默面响亮化**（第 21 轮 P2/P3）：① `gh pr create … || echo "PR already exists"` 改为先 `gh pr view` 探测再创建——原写法把限流/认证/网络一切失败吞成绿灯无 PR；② `landingLinkEnabled` sed 翻转后加 `grep -q` 守卫，模式漂移即红（CLI 通道同步补 no-match ⚠️，re-run 已翻转态保持安静）；③ `clear-demo-content` 的逐文件 🗑️ 行改 stderr（与 kept ⚠️ 同通道，stdout 静音时删除决策仍可见）。`tests/workflows.test.ts` 新增三条契约；`scripts/e2e-apply-template.mjs` 补 landingLinkEnabled 翻转断言与旧 key 文件 tripwire。

### Added

- **template-audit 新增 wrangler [vars] 全注册表扫描**（第 21 轮 P3）：此前只查 SITE_URL+Giscus 两键，demo GA4/Adsterra 六单元/IndexNow key 值在「跳过 apply-template 直接上线」的 fork 里零告警（demo GA4 会收走 fork 的分析数据、demo 单元 key 会渲染 demo 的广告）。现复用 `DEMO_VAR_VALUES` 逐值扫描 [vars] 活值行。

## [2.33.1] — 2026-09-20

### Changed

- **CI actions 三件套升级 Node 24 运行时 pin**（第 20 轮 24h 审计信息级闭环；fork 常规 merge 零迁移）：六个 workflow 共 24 处 pin 更新——`actions/checkout` v4→v5.1.0、`actions/setup-node` v4→v6.5.0、`pnpm/action-setup` v4→v6.1.0，全部经所选 tag 的 `action.yml` `runs.using: node24` 逐一实证，消除 runner 的「Node 20 deprecated, forced to Node 24」警告。跨版本逐一裁决：checkout 有意不上 v6/v7（v6 把凭据持久化改写独立文件、v7 封锁 `workflow_run` 事件的 fork checkout——与 `indexnow.yml` 钉 `head_sha` 的设计存在无法被本地门禁覆盖的交互面；v5 发布说明唯一变化即 node24 运行时 + runner 最低版 v2.327.1）；setup-node 跳过 v5（v5 对 `packageManager` 字段启用自动缓存，与显式 `cache: pnpm` 存在冲突面；v6 起自动缓存仅限 npm，对本仓惰性）；pnpm/action-setup 取 v6（唯一功能变化=支持 pnpm 11，正对本仓工具链；`version: 11.1.1` 显式传入不受影响）；`peter-evans/create-pull-request` 现有 v8 pin 实证本就 node24，不动。`workflows.test.ts` 的「40-hex SHA 钉死 + 每动作全仓单 SHA」两契约测试天然钉回归。
- **IndexNow key 轮换面文档化**（同轮信息级）：`DEMO_VAR_VALUES` 的 demo IndexNow key 条目注释扩为四处轮换面（`wrangler.toml [vars]`〔漂移守卫钉住〕、GitHub Actions variable、本地 `.env`、注册表本体——后两处仓外无守卫）；`docs/deployment.md` IndexNow 节新增「key 轮换」小节：三处活跃副本必须同步更新，生产侧任一处漏改会让自动推送因「等不到对应 `<key>.txt` 上线」响亮失败，不会静默提交。

### Added

- **路线图候选池新增「Cloudflare Pages → Workers 迁移评估」条目**：2026-09-19 评估**定案暂不迁**——一票否决=Workers 的 `wrangler.toml` `[vars]` 只进 runtime 不进构建期，正中 apply-template「env 单源在构建期读取」设计与 GA/广告/评论全套 env 门控契约（ADR-003 维持 Pages 默认）；次因=Workers 自定义域要求域名 NS 托管在 Cloudflare（外部 NS 不支持）。重开触发=Cloudflare 公布 Pages 停服时间表或 Workers 支持构建期 vars；在此之前 fork 用户零动作。

## [2.33.0] — 2026-09-18

### Added

- **IndexNow 环境变量化 + 成功 CI 后自动推送（opt-in）**：新增 `INDEXNOW_KEY` 配置，postbuild 仅在该值存在时生成 `dist/<key>.txt` 所有权文件；新增独立 `.github/workflows/indexnow.yml`，只在 `main` 的 push CI 成功后、且 GitHub Actions repository variables 同时配置 `SITE_URL` / `INDEXNOW_KEY` 时运行，等待 Cloudflare Pages 的 `/.well-known/anvilwiki-deploy.txt` 匹配当前 commit 后再校验相同 key 文件，并读取**生产 sitemap**提交，PR CI 永不推送且 IndexNow 失败不阻断主 CI。默认空值保持模板零外部请求。

### Changed

- **`pnpm submit-indexnow` 升级为双模式**：保留原 `dist/` 手工模式和已有 `public/<key>.txt` 兼容路径，同时支持 `INDEXNOW_KEY`、`--site <origin>`、`--wait-for-key`、429/5xx 重试；key 校验按 IndexNow 协议接受 8–128 位 `A-Z/a-z/0-9/-`，生产模式不会临时生成新 key。模板初始化 / apply-template 的 wrangler `[vars]` 重写同步加入并保留 `INDEXNOW_KEY`。

### Fixed

- **fork 重跑保留自有广告单元(`public/ads/*.html` 改内容感知判定)**:demo 判定从按文件名改为按内容——文件仍含模板 demo 单元 key 才判 demo(注册表单源 `DEMO_ADSTERRA_UNIT_MARKERS`,六单元逐一核对),根治真实 fork(sandustry.top)保留标准文件名、粘贴自有广告代码后被重跑清理误删 + `template-audit` 误报残留;`setup.yml` 的 rm 清单改调新脚本 `scripts/clear-demo-public.ts`(与 apply-template 经 `isDemoPublicFileContent` 单源同规则,支持 `--dry-run`),E2E 在已配置 fork 上自动跳过;契约测试钉「清单条目 ↔ 注册表」双向覆盖。
- **VideoObject JSON-LD 补 Google 必填字段 `description`（GSC 视频结构化数据问题根因）**：`lib/seo.ts` 的 `videoObjectJsonLd` 此前只发 name/thumbnailUrl/uploadDate/embedUrl，而 Google 视频结构化数据四必填字段是 name/**description**/thumbnailUrl/uploadDate——fork 站点凡文章带 `videos` frontmatter，GSC 即报「未填写字段 "description"」（非严重，但视频富结果资格受阻，2026-09-18 用户生产报障）。修复：函数签名加 `description`，ArticlePage 以文章 frontmatter `description`（schema 必填 40–165 字符恒存在）传入——与 `title` 取文章标题同一模式（`videos` frontmatter 是裸 ID 列表无逐视频元数据）；tests/tags.test.ts 契约钉住 description 字段。

## [2.32.0] — 2026-09-17

### Added

- **「wiki page templates」模板展示页（/landing/templates + /zh/landing/templates，en+zh 双语，SEO 布局批次 3）**：承接 roadmap 候选池记账的真实长尾需求（SimilarWeb Keyword Generator，2026-08，global，已核实：「wiki template」约 1,000/月（score 19 细分池最高相关分）、「wiki page template」约 870/月、「wiki template character」约 1,490/月——意图=用户想看「游戏 wiki 页面模板长什么样」），前置 landing.ts 拆分批（v2.31.1）已完成。页面=hero（标题自然含 "wiki page templates"/「游戏 wiki 页面模板」，副标题带搜索意图与数据）→ 六页型卡片区（每型=名称+说明+demo 真实链接+「模板要点」三条，要点措辞与 docs/content-format.md 口径一致）→ 对比页互链一句 → GitHub fork CTA（FORK_URL）+「页面怎么写」指路 first-article 课。六页型全挂 demo 真实页面（先 `ls src/content/wiki/en/` 逐条核实后落笔，零 mockup）：Boss 攻略 `/bosses/stormcaller/`（gallery 型：boss frontmatter 属性卡+封面+2–4 机制图+videos 登记→VideoObject JSON-LD）/兑换码 `/codes/all-codes/`（结构化 codes frontmatter 自动分 Active 一键复制+Expired 表格+FAQPage JSON-LD）/Tier List `/guides/weapon-tier-list/`（gameVersion 版本徽章+summary 40–60 词直答→Quick Answer+AI Overviews 候选）/新手攻略 `/guides/beginner-guide/`（画廊零 CLS 图框+Accordion/Callout+check-content 逐页体检）/装备物品 `/items/forging-materials-guide/`+`/items/emberforged-armor-set/`（双链接：Markdown 表格+StatBar）/文档中心 `/landing/docs/`（data-pagefind-body 分语言索引）。实现：新路由两页与 comparison 完全同构（LandingLayout+AdsterraSlotPair 包 TemplatesPage），新组件 `src/components/landing/TemplatesPage.astro`，新文案独立文件 `src/config/landing-templates.ts`（自带 `TemplatesPageContent` 接口+en/zh 两份+`templatesNavLabel` 导航标签——不往 landing-en/zh.ts 里加一个字，守住 v2.31.1 刚完成的拆分）；LandingLayout 导航三处（移动菜单/桌面 header/页脚）加 Templates 入口（lucide:layout-template，en "Templates"/zh "模板展示"）；页面标 `data-pagefind-body` 进全站搜索（对比页先例）；SEO title/description 精简自然含关键词+hreflang en/zh 互指；内链全部以 `/` 结尾（trailingSlash 'always'）。🚨 fork 红线三通道逐一同步：`scripts/apply-template.ts` `LANDING_PATHS` 增 `src/config/landing-templates.ts` 显式条目（新路由已被 `src/pages/landing`/`src/pages/zh/landing` 目录级条目覆盖，读现状代码核实后不加冗余）、`.github/workflows/setup.yml` rm 行同步、`scripts/e2e-apply-template.mjs` 纯净性断言补路径，`pnpm test:e2e` 真实 fork 模拟绿。全仓一致性扫描（AGENTS 第 14 条）：llms.txt 加 templates 一行（landing 层生命周期内）、README 中英快速链接表各补一行、roadmap 候选池条目标 ✅ 已交付（v2.32.0）。移动端验收（坑 60/61）：playwright resize 钳 468 故以 CDP Emulation.setDeviceMetricsOverride 强制 375px 程序断言为准——en/zh `document.scrollingElement.scrollWidth = 375`（横向零溢出），fullPage 截图双语留档 /tmp。八门禁全绿：lint/typecheck/test 274/check-config/check-content/check-i18n --strict-ui 138/138/build/check-links 11,848 链接全通。

## [2.31.1] — 2026-09-17

### Changed

- **`src/config/landing.ts`（63,868B，全仓最大核心文件）拆为五模块门面家族（纯重构，零行为变更）**：landing.ts 保留薄门面（1,701B，`LandingLocale`/`LandingContent` 类型、`COMMUNITY_SITES`、`PROJECT_VERSION` 全部 re-export，`~/config/landing` 原公共导出与 import 路径零变化，全仓 20 个 importer 零改动）；新增四模块——`landing-types.ts`（8,155B，类型；`ManualCopy` 维持模块内私有）、`landing-shared.ts`（5,403B，PROJECT_VERSION+RELEASES/FORK_URL/SHOWCASE_DATA+COMMUNITY_SITES；版本常量有意落 leaf 模块：en/zh 横幅模板字面量内插它，若留门面则 en/zh→门面循环 import 在 ESM 深度优先求值序下命中 TDZ 直接 ReferenceError）、`landing-en.ts`（26,099B）/`landing-zh.ts`（25,246B），en/zh 文案 sed 逐字节搬移零手抄、仍以 `LandingContent` 类型注解（漏译照旧 typecheck 拦），五文件全部 <30KB（AGENTS 第 13 条复杂度预算；docs/development.md 体积敏感清单首个拆分先例，ArticlePage/BaseLayout/apply-template 拆分仍在 roadmap 候选池不混批）。零行为变更实证：八门禁全绿（test 274）+ dist 零漂移钉死（v2.27.1 先例：拆分前后 179 个 dist html sha256 逐字节一致）；🚨 fork 红线全通道同步——`scripts/apply-template.ts` `LANDING_PATHS` 补四个新文件（删除日志改 `landing*.ts`）、`.github/workflows/setup.yml` rm 行同步、`scripts/e2e-apply-template.mjs` 纯净性断言补四路径，`pnpm test:e2e` 真实 fork 模拟绿；全仓一致性扫描（AGENTS 第 14 条）：PRD showcase 数据源/fork 清理两处、apply-template.md 删除清单表、development.md 版本五处行（PROJECT_VERSION 新址）+体积敏感清单、手册 contribute-back/batch-pages 中英 showcase 指路改 `landing-shared.ts`；`SHOWCASE_DATA` 指路 URL 随本版转指 `landing-shared.ts`（refactor 提交为保 dist 零漂移暂留原值，属行为面与横幅同批生效）。

### Added

- **Adsterra 注册入口换邀请返佣链接+手册课补推荐位（commit 4df01e4，零代码变更）**：docs/ads.md 第三节注册步骤与第五节两处平台表（起步·备胎行+0-1k 三档表）的 Adsterra 入口统一指向推荐链接 `beta.publishers.adsterra.com/referral/tF1usSmNwD`，注册步骤后新增透明披露块（官方推荐计划口径：被推荐发布者收入的 5% 终身返佣、由 Adsterra 侧支付、不影响被推荐人收益与账号条件，附官方博客说明+直接访问 adsterra.com 的等价替代通道；第四节官方 payout 博文等引用链接有意保持原链）；学习手册课 22 enable-ads 中英平台全景指路句后各补一句 Adsterra 回血位定位+推荐链接注册+返佣归属。

### Fixed

- **第 17 轮 24h 审计三发现（commit 15c3b1c，零代码变更）**：①手册课 22 enable-ads（en+zh）Adsterra 返佣链接由裸 markdown 锚点改内联 HTML 补 `rel="sponsored nofollow"`（站内页联盟链接合规，根除 fork 随 merge 复现路径；docs/ads.md 仓库文档侧维持裸链裁决：GitHub 渲染自动 nofollow+披露块已覆盖）；②手册课 6 search-intent（en+zh）进阶指路补「泛词噪音核查」节（消 v2.31.0「不动手册避重复」裁决的指路缺口）；③PRD 更新记录 v2.31.0 行撇号笔误。

## [2.31.0] — 2026-09-17

### Added

- **挖词方法论新增「泛词噪音核查」判据（docs/sourcing.md 判决框架第一道门 + anvil-find-keywords Step 2 同步，纯文档批零代码变更）**：口径**「搜索量 ≠ 需求匹配：先验意图，再入决策表」**——高量泛词（尤其一词多义的英文短词）入决策表前必须点开实际 SERP 确认搜索意图，第一页答的不是「游戏攻略」意图的，无论量多大都不进需求轨打分，直接记【不做】并注明原因。实例钉死（SimilarWeb Keyword Generator，2026-08，global，已核实）：「wiki game」词族月搜索量约 75,590，其中 66,300 来自「wikipedia game / the wiki game / Wikipedia speedrun game」类变体——点开第一页全是「维基百科竞速」小游戏（比谁最快从一条百科词条点到另一条），搜的人不是找攻略的玩家，7.5 万/月的量零需求匹配。小节点破与第二节「意图满足度」的两种意图错位防混：**词对、供给答错**（玩家确实在找这个游戏，首页没答好）=强可做信号；**词义本就是另一件事**（搜索量属于别的市场）=量再大也不是你的需求。SKILL.md Step 2 插入同一核查动作，措辞与 sourcing.md 逐字口径对齐（标点随各文件惯例，v2.15.1 防漂移先例）+方法论文源头枚举同步+排障清单「Step 2 第 5 条」序号引用顺改第 6 条；学习手册课 5/6（SERP 判读+意图满足度）已有等价内容（五步检查表第 1 步「玩家搜这个词想解决什么」+经典错误「只看词面不看目的」），按「避免三处重复」不动手册。roadmap 候选池同步记账三条（标注数据依据与触发条件，本轮均不启动）：ja 落地面验证（「ゲーム wiki」2,390/月+「ゲーム攻略」2,050/月，SimilarWeb 2026-08 Japan；触发=日文 showcase 站或 ja 社群信号；约束=landing.ts 复杂度预算已告警，排拆分批后）/「wiki page templates」模板展示页（承接「wiki template」约 1,000/月 score 19+「wiki template character」约 1,490/月长尾，SimilarWeb 2026-08 global；排 landing.ts 拆分批后）/showcase 收录标准补「站点 README 回链 anvil.wiki」（依据=SimilarWeb 反向链接实测，anvil.wiki 全站仅 28 个引荐域且均为自动收录型目录，外链是最短板；触发=下一次投稿受理）。八门禁全绿（test 274）。

## [2.30.0] — 2026-09-17

### Added

- **对比页新增「为什么 Fandom 用户搬家」节（中英同步，只增不改）**：`comparisonPage` 接口新增顶层字段 `fandomSwitch`（title/subtitle/items×4/note，en/zh 同步，typecheck 拦漏译），渲染于核心对比表与自托管引擎表之间；现有节文案/结构/URL 零改动（保已有收录），`pageTitle`/`pageDescription` 不变。承接 Fandom 模板受限老用户的搜索意图（SimilarWeb Keyword Generator，2026-08，global，已核实：「how to create a wiki template on fandom」约 1,380/月、「templates fandom」约 610/月——数据写进节内 subtitle 作数据支撑）。四要点：①Fandom 页面模板/布局由平台固定（主题系统内改配色可行，页面骨架不可换，社区 CSS 是最接近的变通）②广告由平台运营、收益分成不可控（广告网络/版位/形式平台决定，不能接自己的 AdSense）③内容锁在 *.fandom.com 子域，无自定义域名与数据主权（外链与品牌积累记在平台域名名下，搬家=从 dump 重建）④无 AI 内容工作流（AnvilWiki 差异点自然带出：MDX 进 git、agent 起草、你审校、CI 把关，不硬销）。语气遵守对比页既有「诚实、数据支撑」基调：陈述事实与取舍、不贬损 Fandom，note 保留既有结论「大型公开社区百科 → MediaWiki 或 Fandom」（`notFor` 节零改动）。全仓一致性扫描（AGENTS 第 14 条）同步两处：README 中文快速链接行对比页枚举补「Fandom 用户搬家指南」（英文行无枚举，零改动）、llms.txt 对比页行补「plus why Fandom users switch (platform-fixed page templates, platform-run ads, no custom domain)」；其余 fandom 引用（game-selection/read-serp 的竞品判断语境）与对比页描述无关，核实无需同步。移动端目检（en/zh，375px，全域坑 60）：新节四卡片单列堆叠、文字换行正常、零横向溢出；八门禁全绿（test 274）。

## [2.29.1] — 2026-09-17

### Added

- **AGENTS Engineering Constraints 新增第 14 条「全仓一致性扫描」**:任何优化(文案/版本号/功能/文档)必须全仓一致性扫描并禁止「这里更新了那里还是旧版」——把长期只存在于维护者个人记忆的用户工作指令(2026-08-15)收编为所有 agent 的 workspace 契约;发版同步面见 docs/development.md 发版清单。同批补录 06291d5 进 [2.29.0](文章页 meta 行 flex-wrap,v2.21.0 移动批漏网)。

### Fixed

- **第 16 轮 24h 审计信息级双项闭环(加固,非缺陷)**:①`anvil-ops` submit 跨进程锁防 pid 复用死锁——锁文件增写创建时间戳(第 2 行),owner pid 活性探测之外新增超龄盗取:持锁超 30 分钟(≈2 倍最坏合法持有时长,offload watchdog 10 分钟)即视为 pid 已被操作系统回收给无关进程,下次运行自动盗取,不再要求用户手动删锁;无时间戳的 1.0.4 旧格式锁不启用超龄盗取(fail-closed 与旧版一致),错误指引同步注明 30 分钟自动盗取;ops 测试 169→172(超龄盗取/新鲜时间戳仍拒/旧格式兼容 3 用例+既有断言适配两行格式)。②apply-template 重跑 wrangler 值保留解析补裸标量 TOML——手改 `KEY = 42`/`true` 这类无引号标量(可带行尾内联注释)旧正则不识别→keep=null→重跑静默重置,现按字面保留并重写为双引号字符串(Pages env 本就全字符串,重置才是破坏方向);空裸值仍重置(无值可保);root 测试 272→274(裸标量存活+空裸值重置);docs/apply-template.md 值保留行与 tools/anvil-ops README 锁护栏行同步。
- **deployment.md 新增 Step 5「绑完域名收编旧 `*.pages.dev`」(账户级 Bulk Redirects 301)+上线/收录课双语四处同步**:demo 站 GSC 实证 pages.dev 与主域并行同内容,Google 判主域「Duplicate, Google chose different canonical」、canonical 留在 pages.dev,168 URL 提交 0 收录;`_redirects` 对全域名生效会环路不可用,官方做法 Bulk Redirects(源 pages.dev→目标主域,301,Preserve query string/Subpath matching/Preserve path suffix/Include subdomains 四参数全开);附 curl 验证命令与「Include subdomains 波及 preview 随机子域/收录收敛需数天到两周」诚实标注;已在 demo 站落地并线上验证。
- **文档漂移修复批(7 天变更对照审计,零代码变更)**:①tools/anvil-ops README 状态行 1.0.2→1.0.4,并补记 submit 两道护栏——私钥安全网(文件名镜像 gitignore/全 staged 文件 64KB 头扫描/.env GSC 路径比对,staged 清单 `-z`+`core.quotePath=false` 使非 ASCII 文件名按真名筛查)与跨进程文件锁(site realpath 键控+owner pid 活性盗死锁,包 CLI/MCP/offload),此前仅 handbook 一句带过;②AGENTS Ops Toolkit 段 semver 1.0.3→1.0.4、ops 测试计数 162→169(实跑确认,该两处无门禁纯纪律);③PRD 第 10 章新增 §10.7「Adsterra 扩展位」(AdsterraSlot sandbox 契约与诚实边界/MobileAnchorAd/DEMO_PUBLIC_FILES 双通道清理——v2.26.0–v2.28.0 广告批此前正文零覆盖,仅存于更新记录表)+附录 A.2 补 6 个 `PUBLIC_ADSTERRA_SLOT_*` 变量表+A.4 示例块同步(`.env.example` v2.26.0 起已含,PRD 是落后方);④deployment.md 环境变量清单补 Adsterra 6 键+方案 B `[vars]` 改值指引补 GA/Adsterra 键名;⑤apply-template.md demo 凭据行补「重跑 value-aware 保留手改值」保证(v2.26.1 落地、v2.29.0 加固的行为此前无用户文档);⑥README 中英变现行/对比表补 Adsterra 提及、前置要求 Node.js 22+→22.13+(engines `>=22.13.0`,v2.25.0 起)。
- **文档整理第二批(全量扫描收尾,零代码变更)**:①PRD §3 技术选型表框架行 5.x→7.x(Astro 7 迁移 v2.23.0 漏网——当时只更了 AGENTS 技术栈表与 README,PRD 版本列漏更)+正文 3 处「Astro 5」措辞去版本锚(Content Layer 行为与 7 无关),§9 prefixDefaultLocale 验证注补「迁移 7.x 重验仍成立」;②PRD/deployment 共 7 处 SITE_URL 示例旧 demo 域名 anvilquestwiki.wiki→your-domain.wiki(与 `.env.example` 对齐;CHANGELOG/specs 历史存档有意不动);③PRD 附录 A.3 补全 CF_BEACON/SPONSOR×2/GISCUS×5(至此与 `.env.example` 全量对齐)+A.4 示例块同步扩展;④断链修复 2 处(CHANGELOG [2.15.0] 条目 game-selection.md 链缺 `docs/` 前缀、ROADMAP-v1.5-v1.6 归档文件 roadmap.md 链缺 `../`);⑤docs/README+开发手册 architecture 课(en+zh)「Astro 5 六个坑」→「Astro 六个坑(5→7 迁移全重验)」;⑥handbook ai-ops(en)排障行补当前版本线 1.0.4。126 个受跟踪 md 全量相对链接校验 0 断链(校验脚本本体也踩 core.quotePath 坑,加 `-c core.quotePath=false` 重跑)。

## [2.29.0] — 2026-09-16

### Fixed

- **anvil-ops 1.0.4——submit 私钥安全网引号路径绕过(十五轮 24h 审计唯一 HIGH)**:staged 清单取自 `git diff --cached --name-only` 未加 `-z`+`core.quotePath=false`,git 默认 quotePath=true 会把非 ASCII/含引号文件名 C-quote 成 `"\350..."` 八进制转义串——带引号串匹配不上文件名模式、进不了内容扫描、比对不上 .env GSC 路径,三层防线全部静默落空后 commit+push 照常执行=零警告泄钥;现清单改 `-z`(NUL 分隔,顺带容忍文件名含换行)+禁 quotePath 获取,新增真实 git 集成测试以 `谷歌密钥.json` 复现钉死。配套三件:①内容扫描**去扩展名门**——staged 全文件做 64KB 头扫描,不再只查 .json/无扩展名(.md 草稿贴 key 同样拦截);②**submit 跨进程文件锁**(tmpdir 按 site realpath 键控,owner pid 活性检测、死锁自动盗取,包住 CLI+MCP+offload worker;src/mcp 进程内 mutex 保留为快路径,watchdog 10min 释放与 spawnSync 15min 僵尸窗口的并发面一并关死);③PR body **GFM 围栏按 summary 内最长反引号串自适应**(固定 ``` 会被工具输出里的 ``` 提前闭合)+offload worker **exit 事件兜底**(硬崩退出不再伪装成 10 分钟 watchdog 超时)。
- **apply-template 重跑三个静默数据丢失洞(十五轮审计 MED)**:①wrangler 值保留解析识别**行尾内联注释**与**单引号 TOML 字面串**(旧正则 `"(.*)"\s*$` 对 `KEY = "G-ABC" # prod` 解析失败,重跑即把用户 env 静默重置为空);②`'Announcements'` 移出 `DEMO_VAR_VALUES` 平铺清单(giscus 最常见真实分类名,fork 合法同名+自有 ID 重跑被清空=评论静默关闭),demo 判定改为 **category+category ID 配对规则**(demo 对仍清空,fork 存活;漂移守卫测试同步配对口径);③`parseSiteTsIdentity` 支持**手改双引号字面量**(旧单引号正则整体读到 null→重跑提示词默认值静默回落 demo 且无 ♻️ 横幅,enter-through 把 fork 改回 demo 身份)。
- **MobileAnchorAd 文末补偿计入 iOS safe-area(十五轮审计 LOW)**:body 补偿改 `calc(62px + env(safe-area-inset-bottom))` 双行级联(无 env 引擎保持 62px 兜底)——锚条真实高度含 inset,固定 62px 在刘海屏上会让文末 ~31px 最大滚动时仍被盖。
- **文章页头部 meta 行 flex-wrap(补录,commit 06291d5)**:徽章+分享按钮行补 `flex-wrap`,375px 下不再撑出 102px 横向溢出——横向滚动条会顶起 fixed 底部锚条使其不贴底(v2.21.0 移动批漏网)。教训:门禁与契约测试抓不到横向溢出,移动端批次验收须 ≤375px viewport 实测。
- **astro.config extractFrontmatter 剥 UTF-8 BOM(十五轮审计 LOW)**:BOM 头 mdx 使 `^---` 失配→frontmatter 切片为空→draft/lastModified 检查静默旁路。

## [2.28.0] — 2026-09-15

### Added

- **文章页移动端 Adsterra 320×50 底部锚位(用户拍板「挂,但别影响阅读」)**：新组件 `MobileAnchorAd`（env `PUBLIC_ADSTERRA_SLOT_STICKY_320X50`,wrangler.toml 同名 key 转正）,底部 fixed 锚条三件套保证阅读体验——**可关闭且记忆**（localStorage,先例 StickyBanner;存储被禁降级为可关不记忆）/**零 CLS**（fixed 定位,reveal 时给 body 加移动端媒体查询底部内边距,文末内容永不被盖,桌面不继承）/**同意门控**（与 AdsterraSlot 的 data-src 机制同门,拒绝/未选连空条都不出,wrapper 等同一信号才显示）;仅文章页挂载（AffiliateSuggestion 后）,列表/手册/落地页不挂;env 空 = 全组件零渲染（Astro 会把 <style> 提升出条件块,故用 build 期常量门控原始 style,防零广告 fork 带死规则）;iOS safe-area 适配 + print 隐藏清单补 `#mobile-anchor-ad`。**决策记录**：顶部 sticky 仍是有意排除项（StickyBanner 注释：吃首屏 ~16%,弹跳驱动）,底部锚位是内容从条上方滚过的不同动物——翻案入档 StickyBanner/wrangler/ads.md 三处;fork 重写模板 `WRANGLER_VARS_TEMPLATE` 早已含该键（commented）、`DEMO_VAR_VALUES` 早已含该值,apply-rewrites 零改动仅注释措辞;验证：带 demo env 本地构建断言（仅文章页渲染/consent 延迟/dismiss/padding CSS）+ 无 env 构建零渲染 + 八门禁与 E2E 全绿。

### Changed

- **致谢链接补挂**：誓言提供 GitHub 主页（lyglzhl）,五处署名升链接（README 中英 Credits 段/docs README 致谢节/landing footer credits en+zh 的 href 渲染为链接/roadmap 候选池来源标注）。

## [2.27.1] — 2026-09-15

### Changed

- **类型逃生口收敛（P2 复杂度治理第一刀,群友「誓言」外部审查报告,零行为变更）**：src/ 下 16 处 `as unknown as` 双跳断言全数根除——`getUi` 返回 `typeof en` 结构化类型本就贯通,直接 `ui.shared`/`ui.footer` 即可（ui.ts 早已导出但全仓无人使用的 `SharedUi` 类型启用）；shared-ui helper 返回 `Partial<SharedUi>`（7 个既有调用者「扁平键 + ?? 英文兜底」契约不变）；收敛过程暴露 3 处被断言掩盖的真实动态访问并修正（SiteFooter socials/legalLinks 循环键改 `keyof typeof footer` 真类型化 + `satisfies` 校验字面量；ArticlePage 主断言）；约 10 处二次断言（`as string`/`as Array<>`/`as Record<>`）一并删除；动态键访问（`nav[category]`/`overview[category]`）有意保留并归后续拆分批；新契约测试：src/ 全域 `as unknown as` 零容忍扫描（注释剥离 + 扫描量 sanity 防静默腐烂,先例：is:inline ES2018 门禁）；AGENTS Engineering Constraints 新增第 13 条「复杂度预算」+ docs/development.md 新 §6（归属层判定/核心文件体积敏感清单七文件基线/构建零 warning 常态化）；typecheck/lint/test 265 全绿,7 个代表页 dist **逐字节零漂移**实证零行为变更。

## [2.27.0] — 2026-09-15

### Fixed

- **Fallback 页 SEO 信号收敛（群友「誓言」外部代码审查报告 P1,2026-09-15 当日核实属实,决策记录 docs/superpowers/specs/2026-09-15-fallback-seo-noindex.md）**：非默认语言缺翻译的文章此前生成 fallback URL（英文内容渲染在 /ja/… 上,demo 站 7 个：en 9 篇 − ja 真实覆盖 2 篇）同时 self-canonical + 在 sitemap + `lang="en"` + hreflang 仅 en——Google 看到两套 self-canonical 的重复英文信号（hreflang 半边早已对齐,canonical/sitemap 半边是真实缺口）。修法取 noindex + 移出 sitemap（与 v2.4.0 空列表页先例同模式；否决 canonical 指向英文源方案——需给 BaseLayout 加 canonical 覆盖新机制且对 Google 效果等价）：新增 `src/lib/fallback-paths.ts` 纯函数（**零 import**——astro.config.ts 在 config-time 加载它时 vite `~` 别名尚不存在）从 coverage（`"cat/slug"` → 真实拥有 MDX 的 locale 集合）推导全部 fallback URL 并入 sitemap `noindexPaths`（删除旧「仅 en-noindex 文章 fs.existsSync 补排 fallback」分支,新规则是其超集）+ `ArticlePage` 的 `noindex={entry.data.noindex || isFallback}`（LocaleLayout `...rest` 透传链路零新增,渲染 `noindex, nofollow`）；**fallback URL 人类直达可达性不变**（PRD §9.3,社交分享直链永不断）,翻译落地后 `isFallback` 翻转 false 页面自动恢复索引（自愈）；Pagefind 1.5.2 尊重 noindex,7 条重复英文条目顺带退出站内搜索索引（改善）；rss.xml/llms.txt 零改动（只按真实 MDX entry 生成）；PRD §9.3 + AGENTS i18n Fallback Rules 同步；test 259→264（fallbackDetailPaths 单测：en-only 出路径/双语不出/ja-only 不出/嵌套+CJK raw 路径/顺序确定 + astro.config·ArticlePage 两条 wiring 契约）；dist 实测 7 个 fallback 页全部 noindex、2 个真实 ja 翻译页保持索引、en canonical 页零变化、sitemap 仅剩真实 ja 文章 URL。

### Changed

- **构建警告清零（同报告 P3）**：① astro-icon「Failed to load icons from src/icons」——全站图标均走 `lucide:` 前缀但 `icon()` 裸调用仍会加载本地 `src/icons` 目录（不存在即 warn 一条）,新建空目录 + `.gitkeep` 消音（importDirectory 只收 `.svg`,零配置零行为变化）；② 「Entry … was not found.」——astro 的 `getEntry` 对缺失 id 返回 undefined 同时必 warn 一条,每个 fallback 页构建各贡献一条（缺翻译先 miss 再回退 en）,`getEntryWithFallback` 改 `getCollection` 建 id map 匹配（strip `.mdx` 后缀,同文件 4 个 helper 同款先例）,同一查找语义、零告警,构建日志恢复「黄条即异常」的信号质量。
- **致谢（社区贡献首例个人署名）**：群友「誓言」（英文署名 Shiyan）提交的外部代码审查报告（2026-09-15,总评 8.5/10,全部发现经逐条核实属实）是本批 P1 修复与 roadmap 两条复杂度候选项的直接来源——落位五处：README 中英 Credits 段、docs/README 致谢节、landing footer credits（en+zh；`credits.href` 可选化 + LandingLayout 无链接条目渲染纯文本,个人署名首例）、roadmap 候选池来源标注（先例:外部扫描 issue #37）、AGENTS Status；P2 大文件复杂度治理（ArticlePage/BaseLayout/apply-template 三拆）与类型逃生口收敛（17 处 `as unknown as Record<string, any>`）按小批惯例进 roadmap 候选池,不与本批混做。

## [2.26.1] — 2026-09-15

### Security

- **全项目三维代码审查第二轮修复批（2026-09-15 对 main@v2.26.0 审查,2 高 + 9 中 + ~30 低全修,五路并行按文件所有权落地+集成复核）——安全面**：① anvil-ops submit 私钥安全网三层防御——原安全网仅按文件名拦 `.env*`,GSC 服务账号 JSON（默认命名不命中 .gitignore 密钥模式）会被 `git add -A` 无告警 commit+push 到公开 fork 仓;现文件名层镜像 `\.(pem|key)$`/`*-secret.json$` + 内容层扫暂存 json 前 64KB（`BEGIN PRIVATE KEY`/`"private_key"`）+ 路径层比对 `.env` 的 `GSC_SERVICE_ACCOUNT_JSON` 指向,命中即 unwind+指引,手册 ai-ops 课中英补「钥匙文件放仓库外」;② AdsterraSlot 补齐同意门控——cookie 横幅激活时（BaseLayout 同条件 `PUBLIC_GA_ID || PUBLIC_ADSENSE_CLIENT`）iframe 挂 `data-src` 由 ES2018 inline 脚本在「localStorage 已存 accepted 或收到 `aw:consent-accepted` 事件」后才换 `src`（拒绝/未选永不加载,与 GA/AdSense 同门,兑现横幅「广告等同意」承诺）,横幅不激活（开箱零 tracking env）行为逐字节不变,CookieConsent 在已存/点同意两条路径幂等 dispatch 事件,docs/ads.md「诚实的边界」同步;③ release-ops 祖先守卫去掉 `ref_type == 'tag'` 条件改无条件执行——workflow_dispatch 路径此前只剩 environment 单门,与文件头「双门」叙述不符;④ anvil-ops submit PR body 校验输出包 fenced code block（恶意 MDX 借报错 GFM 注入伪内容根治）;⑤ `_headers` 全站补 `Cross-Origin-Resource-Policy: same-origin` + `/ads/*` 段 `frame-ancestors 'self'`（广告单元页仅可被本站 iframe,整站 CSP 缺席决策不动）。

### Fixed

- **正确性面（高/中）**：⑥ 🚨 setup.yml 零终端通道 wrangler `[vars]` 重写正则未行首锚定——从 FORKER 注释里的字面 `[vars]`（第 4 行）开始匹配,拼接后真实 `[vars]` 表残留=两个表头的非法 TOML,「Initialize AnvilWiki」必产出部署失败的 fork 且 workflow 内置验证全绿灯放行（v2.6.1 的行首锚定修法只落了 JS 通道,python 通道从未跟进）;现移植 `(^|\n)\[vars\]\r?\n[\s\S]*?(?=\r?\n\[|$)` 同语义锚定+group(1) 拼接+Adsterra 六键模板对齐 JS 通道+重写后移除失实 FORKER 警告块+EOF 单换行,真实文件四变体模拟验证,契约测试按行为钉（调 `rewriteWranglerVars` 对比 python 模板键集,免疫模板重构）;⑦ `slugifyTag` 混合标签折叠碰撞——`'焰牙 攻略'`→`'-'`、`'Roblox 焰牙'` 与 `'Roblox 攻略'` 同折叠 `'roblox-'`,不同标签挤进同一 /tags/-/ 页错聚（中日韩 fork 高频路径）;现剥离后仍含 `[a-z0-9-]` 外字符即走 raw 路径（与纯 CJK 同路）,混合用例进 tests/url.test.ts;⑧ apply-template 重跑无条件清空 wrangler `[vars]` 用户已填值（违反 v2.6.3「重跑不毁用户工作」原则）——现 value-aware 保留非空且非 demo 的值（demo 值清单 `DEMO_VAR_VALUES` 导出+漂移守卫测试）,SITE_URL 恒换,重跑字节级幂等;⑨ sync-codes 对未知 CSV 列静默忽略（拼错 expiryDate=过期时间静默不落）——现表头出现已知列集之外即报错并列出合法列名;⑩ anvil-ops GSC 整请求 30s 超时——oauth2 token 交换此前无超时（gaxios 默认无限）,挂起连接让 CLI/MCP 永悬,v2.25.0 超时承诺补全（`raceTimeout` 包整个 auth.request）;⑪ astro.config 构建期 frontmatter 手写解析放宽 `draft:/noindex:` 大写变体（`draft: True` 此前不进构建却进 sitemap=死链信号）+ 首个 `---` 块精确切片替代全文 split（字符串值内嵌 `---` 截断）;⑫ anvil-ops wrangler.toml 非字符串值（`SITE_URL = 2026`）裸 TypeError——现抛 ConfigParseError 注明键名,守住 v2.25.0 错误契约;⑬ E2E answers 漂移守卫死断言修复（警告走 stderr,两处只查 stdout 恒 false）;⑭ en 标签路由补空 slug 守卫（与 locale 版对齐,空白 tag 不再生成畸形路由）;⑮ llms.txt markdown 链接转义（title `[`/`]`、summary 换行折叠,handbook 条目同型一并修）;⑯ videos frontmatter 加 11 位 YouTube ID 正则（误贴完整 URL 此前静默产出坏 VideoObject）。**正确性面（低）**：apply-template 十余处写文件换同目录 tmp+rename 原子替换+`--answers` JSON.parse 友好报错/交互答案控制字符响亮拒绝（ask 层+tsEscape/tomlStr 双层）/重跑 prompt 默认值改读当前 site.ts 实际身份（♻️ 重跑=确认现状,半换皮按 AND 判定）/版权年份入参化（纯层去墙钟）/bulk-new-posts 复用共享控制字符检查（多行 cell 不再静默折叠）/check-config/check-i18n 两处裸抛改 ❌+指引/new-locale import 正则收口 `[\w-]+`/getTagsWithCounts localeCompare 传 locale（排序确定性）/anvil-ops push 失败指引改「分支与提交已保留」/`git add -A` 返回值检查/monorepo 边界（site.root≠git 根响亮拒绝）/offload 主线程看门狗（10min 超时 terminate）/MCP submit 并发互斥/OpsError 加 code 字段收口两处静默字符串契约/referrer host 小写归一/registry name 字符集校验/sites add 目录校验。**安全加固（低）**：release-ops dispatch 祖先校验、content-pipeline 补 concurrency+关 issue 前精确标题过滤（防定时/手动撞车误关）、demo 作者删除内联正则钉契约测试（'Forge Master Kael' 唯一硬编码点漂移即红）。

### Changed

- **可维护性面**：template-audit demo 清单删本地副本改 import `lib/apply-rewrites` 单一真相源（covers 9 文件此前只认 5、gallery 缺 2、DEMO_PUBLIC_FILES 零检查,「KEEP IN SYNC」注释无测试钉住形同虚设）+ 新增 public/ 残留检查段;内容感知删除三处 walker 统一 `lib/walk.ts`（全递归+稳定排序,深度语义分叉根除,kept 警告文案不变）;AdsterraSlotPair 抽取（8 组完全同 props 的 728x90+Native 对收口,landing 根页 FinalCta 位置走具名 slot）;`src/lib/shared-ui.ts` locale 取词助手收口 7 处样板（含 consent 键/事件名 canonical 定义）;零散硬编码英文 UI 文案清零（AdsterraSlot iframe title/ThemeToggle tooltip/HomePage trailer/Video 兜底,新增 `shared.themeToggleTitle`/`gameTrailer`/`watchVideo` 三键 en+ja 同步）;zh 落地页搜索加载失败提示补 `loadError` 下传（中文文案此前是死数据）;StickyBanner 关闭脚本移入 env 门控（零广告 fork 恢复零 JS）;eslint `.mjs` 纳入覆盖（实测 8→9 条规则）+ 删 flat config 下无效的 `--ext` 残留;AGENTS ops 测试计数 125→162。**测试**：根仓 235→259（+24,含 setup.yml 行为钉/authors 契约/value-aware [vars] 六条/slugifyTag 混合用例/sync-codes 未知列等）,ops 134→162（+28,私钥安全网三层各命中+不误报/ConfigParseError/raceTimeout/看门狗/互斥/code 契约等）。八门禁+E2E 真实模式+template-audit 全绿,check-links 11515 全通。

## [2.26.0] — 2026-09-15

### Added

- **Adsterra 广告接入（demo anvil.wiki 已上线）**——注册 Adsterra publisher（anvil.wiki 过审，站点 ID 6052774），6 个广告单元全建（Banner 300×250 / 728×90 / 320×50 / 160×300 / 160×600 + Native Banner，未勾 Popunder/Social Bar/Smartlink——与 AdSense 共存红线+体验取舍）。接入按 docs/ads.md 「独立文件 + iframe 隔离」权威模式：新组件 `AdsterraSlot.astro`（env 门控 `PUBLIC_ADSTERRA_SLOT_<NAME>`，空=不渲染，与 AdSense 槽同契约；iframe sandbox 四权限、省略 `allow-top-navigation` 作导航摩擦——诚实边界:`allow-same-origin`+`allow-scripts`(素材渲染硬前提)下 sandbox 非对抗恶意创意的硬边界,真隔离需独立源,docstring 与 docs/ads.md 均已载明；`hideOnMobile` 选项——固定尺寸创意在窄屏 iframe 内被裁切，移动端只出响应式 Native）。demo 挂载：wiki 文章页（`incontent-728x90` + 文末 `native-banner`，18 页）+ **手册课页**（HandbookChapter：正文后 728×90、文末 Native、目录下粘性 160×300、≥1700px 视口左右页边固定 160×600 竖幅——左右页边空槽只在超宽屏存在，fixed 恒在视野=竖幅的全部价值，断点以下隐藏永不重叠内容/不触发横向滚动条；目录+广告包进同一 `sticky top-20` 容器，防自由滚动的兄弟节点滑到已钉住的 TOC 卡下面）+ **主落地页 en/zh**（FeatureGrid 后 728×90 桌面位 + FinalCta 前 Native）+ **社群精华/对比页 en/zh**（内容顶部 728×90 桌面位 + 底部 Native）+ **文档中心三目录页 en/zh**（hub/learn/dev 仅底部 Native，纯导航页保持克制；隐私政策页有意不挂——法律/信任页放广告伤信任）；`public/ads/*.html` 六个单元页就绪（320×50 为待挂备件——移动 sticky 是模板有意排除项，StickyBanner 注释载明 bounce 理由，挂载权留给站长）。fork 安全：`public/ads/*.html` 六文件入 `DEMO_PUBLIC_FILES` 双通道清理（setup.yml rm 清单同步，apply-template.test.ts 契约测试改 basename 归一对比），`rewriteWranglerVars` 模板块补 6 条注释态 Adsterra 变量（fork 用户的 [vars] 整段重写本就抹掉 demo 值），`.env.example` 补全变量说明，法律页（LegalContent 英文版+zh 中文隐私页）广告合作伙伴披露补 Adsterra；**fork 纯净性 E2E 钉死**（落地层挂载随 LANDING_PATHS 整目录删除本就自动消失；test:e2e 新增三道断言：fork 初始化后 `public/ads/*.html` 六文件必须不存在、wrangler.toml 不得含未注释的 demo Adsterra key、fork 构建 dist 必须零广告 iframe——广告泄漏自此 CI 变红）。八门禁绿（test 235，check-links 11515 全通，build 带 Adsterra 变量实测 iframe 落地 dist）。

## [2.25.1] — 2026-09-15

### Changed

- **apply-template/setup.yml 重跑内容感知化——「Clear demo content」只删 demo 文章，用户文章保留并警告**——v2.25.0 先把删除口径诚实化（提示明示重跑会删光含用户文章），本版把行为本身收口：与 locale JSON 的 `isDemoLocaleContent` 同规则同哲学，`classifyWikiArticles`/`isDemoArticleContent` 纯函数下沉 `scripts/lib/apply-rewrites.ts`（内容标记 `DEMO_GAME_NAMES = ['Anvil Quest']`——正文提到 demo 游戏即 demo 内容；demo 路径文件被改写成用户游戏、上轮脚手架、用户自写文章一概**保留并逐个警告**）。**有意不做文件路径清单**——清单会在模板作者新增 demo 文章或 fork 用户加文时失真/误红，内容标记恰是换皮必然替换的身份。新 `scripts/clear-demo-content.ts` 给 setup.yml 零终端通道单源复用（tsx 走共享 lib，绝不自带判定副本），workflow 的 `find -name '*.mdx' -delete` 全量删除根除（步骤移到 install 后 build 前：tsx 需 node_modules，且 build 必须验证清空后的树）；CLI 提示语同步如实化（`clearDemoAssets` 拆到调用点独立计数，dry-run 口径改 "Would remove"）；E2E 新断言（用户文章重跑存活 + demo 残留被清 + 保留警告可见）+4 条新测试（marker 漂移守卫扫真实 demo 文章/判定 content-only 可翻转/win32 rel 不影响判定/setup.yml 新契约三钉），test 231→235；docs/apply-template.md 删除清单行同步。

## [2.25.0] — 2026-09-14

全项目三维代码审查（正确性/可维护性/安全性）修复批：29 项发现全修（2 高 + 13 中 + 14 低），五路并行深审 ~2 万行后逐条复核落地。新增 3 个测试套件（`routing-flags` / `landing-paths` / `home-ui`），套件清单 17→20，test 188→231。

### Fixed

- **apply-template 连字符 locale 断站根治**——`zh-TW`/`pt-BR` 等合法 BCP-47 标签经 slugify（保留连字符）后被裸插进 `LOCALE_LABELS` 键与 ui.ts import 语句位（生成 `zh-tw:` 减法表达式与 `import zh-tw` 非法标识符），fork 首次 build/`astro check` 必炸且报错离根因极远；生成器纯函数下沉 `scripts/lib/apply-rewrites.ts`（`localeIdent` camelCase 绑定 + 对象键按需引号化，en/ja 输出字节不变），`importBlockRe` 路径段放宽 `[\w-]+` 保重跑匹配，locale 格式响亮校验（违规 ❌ 列出值+格式+exit 1，interactive/--answers 同路径）+8 条新测试。`pnpm new-locale` 暂仍限两字母码（apply-template.md 已注明）。
- **CSV/TSV 解析剥 UTF-8 BOM**——Excel「CSV UTF-8」导出（Windows 新手主通道）表头首列变 `\uFEFFlocale`，`colIndex` 返回 -1 后所有行 locale 静默按空值合并进 en 页再 fan-out（bulk-new-posts 同病），只有一排易漏的 ℹ️ 提示；`parseDelimited` 入口剥除+2 条 BOM 测试，content-pipeline.md 同步。
- **landing 语言自动跳转脚本生产环境死代码复活**——`isRoot` 精确比较 `/landing` 在 `trailingSlash: 'always'` 下永不命中（浏览器 pathname 恒带斜杠），偏好记忆+zh 自动跳转+爬虫排除三段逻辑从未在生产跑过；改正则容忍尾斜杠+三处 `location.replace` 目标带斜杠。
- **landing 层 SEO 门面尾斜杠全量收口**——6 个 landing 页 hreflang/x-default+docs 六页+privacy `togglePath`+`landingPath()`（logo/语言切换兜底 href 消费）此前全裸无斜杠，每次点击/每簇爬取多一跳 308，违背 `lib/url.ts` 自述契约且 check-content（只查正文内链）拦不住；全量归一+新套件 `landing-paths` 6 条契约防回退。
- **HomePage `as any` 打穿根治**——`ui.home`/`shared` 主动弃类型后 en.json 键改名=首页区块静默消失且全门禁绿（check-i18n 只比对 locale↔en 不比对组件↔en）；`HomeUi`/`SharedUi` 显式类型导出+`getHomeFaq` 助手+新套件 `home-ui` 契约测试扫描组件 `home.*` 访问必须存在于 en.json（键改名自此 CI 变红）。
- **FAQ 硬编码英文兜底清除**——faq 双页逐字重复的 `(ui.home as any)?.faq ?? { title: 'FAQ' }` 与 ArticlePage `?? 'Codes FAQ'`/`?? 'FAQ'` 违反「UI 文案全走 JSON」且恰好掩盖键漂移；改用 `shared.faqTitle`/`shared.codesFaqTitle`（en/ja 已有），取数下沉单一助手。
- **gen-covers Windows 两连修**——①`path.relative` 反斜杠未归一：win32 上 `locale`/`coverFilename` 按 `/` 切分全失效，`writeFileSync` 指向不存在的子目录 ENOENT，且发生在下载 16MB 字体+渲染之后每篇必炸；②`wireFrontmatter` 对 CRLF 页写出混合 EOL（随后被 sync-codes 的响亮检查永久拒绝）且非原子写。现路径归一+拼接逻辑下沉 `lib/covers.ts` 纯函数 `spliceImageIntoFrontmatter`（CRLF 页保持统一 EOL，顺带根除 `.*` 吞 `\r` 双写隐患）+同目录 tmp+rename 原子写；`gen-covers --all` 实跑缓存全命中、产物字节零漂移。
- **apply-template hex↔HSL 双实现收口**——本地 `hexToHsl`/`hslToHex` 与 `lib/covers.ts` 并存，舍入规则一旦分叉，apply-template 写进 globals.css 的主题色与 gen-assets/gen-covers 派生的 favicon/封面色出现肉眼色差且难定位；改 import 单源（数学 verbatim 移植+4 值钉测）。
- **transpile-pagefind 复合 @media prelude 漏降级（潜伏）**——旧实现只降级第一个括号组，`(hover: hover) and (width >= 768px)` 形态的区间语法漏网直达旧内核——正是老内核加固要防的事故形态（当前 src 无复合条件，属潜伏）；改捕获整个 prelude 逐括号组降级，当前输入字节级零漂移（指纹哈希不变），契约测试 5 条（从真实上线脚本动态 import 钉）。
- **apply-template / setup.yml 重跑删除口径诚实化**——「Clear demo content?」删的是 `src/content/wiki` 下全部 MDX（含用户自写文章），提示语只说 demo 文件，与 locale JSON 的内容感知保护不对称；提示补重跑警告+现存量文章计数；setup.yml `clear_demo_content`（`find -delete` 全部 MDX 默认 true 永久留在 fork Actions 页）描述同批诚实化。
- **setup.yml SITE_URL 反斜杠加固**——`https:\x` 形态归一化遗漏（产出 `https://https:\x` 垃圾 canonical）+反斜杠进 `re.subn` 替换串炸 `re.error` 或写坏 TOML 部署期才炸；归一化改 `^(https?:)?[/\\]+`+写前 `urlparse` 校验（scheme/netloc/非法字符拒绝，人话报错）+替换串改字符串切片拼接（用户文本不再进 replacement）。
- **shortName 默认值双空格**——`split(' ')` 对连续空格产出 `undefined` 字符（"SundefinedAE"）静默进 PWA manifest；改 `/\s+/` 切分+空段兜底。
- **content.config.ts 注释纠错**——glob loader 的 id 注释声称「不带扩展名」与实际相反（id 含 `.mdx`，见 AGENTS gotcha #1），误导后来者删 `parseEntryId` 剥离逻辑致全站 entry 解析崩；改正并指向消费侧。
- **anvil-ops submit 中止善后**——staged-secrets/commit 失败两条中止路径不回滚（残留在 `ops/submit-*` 分支+index 已 add），分钟级分支名+「re-run」指引自相矛盾（同分钟重跑必撞 already exists、其 fix 又指回 re-run 死循环）；`unwindBranch` 切回原分支+删临时分支（失败被报告而非吞掉），撞名错误带精确恢复命令；4 条失败路径测试（含真 git 集成）。
- **anvil-ops GSC 错误指引存活**——insights AIO probe 丢弃 fix/doctor gsc-access 一刀切「re-run with a fresh key」覆盖精准 fix（对 429 限流主动误导，违反「GSC HTTP 错误带修复指引」契约）；OpsError 时 `message+Fix:` 拼接（cf-access 同款），泛化文案仅非 OpsError；3 条测试。
- **anvil-ops HTTP 超时**——CF GraphQL fetch 与 GSC gaxios 请求无显式超时（最坏挂 undici 默认 300s，MCP 客户端通常 60s 已取消）；统一 30s（`AbortSignal.timeout` / gaxios `timeout`）。
- **anvil-ops wrangler.toml 损坏报错**——metrics/audit/submit 路径裸抛 smol-toml SyntaxError 无指引；新 `ConfigParseError`（**非 OpsError**，保 `resolveEffectiveRoot` 损坏回落 default site 契约）带文件路径+「检查 wrangler.toml 语法」提示。
- **anvil-ops `--save` CSV 数据卫生**——`metrics --import-aio --save` 归档落 `<仓库根>/ops/`，不在 .gitignore，会被后续 submit 的 `git add -A` 卷进公开 PR（GSC 表现数据入库）；根 .gitignore 补 `ops/`。
- **engines 地板对齐**——`>=22.0.0` 与 pnpm 11 实际要求的 ≥22.13 矛盾（Node 22.0–22.12 用户满足 engines 却被 pnpm 拒，报错不指向仓库声明）；改 `>=22.13.0`。

### Added

- **脚本共享库收敛**——新 `scripts/lib/routing-flags.ts`（routing.ts 解析六处正则收口：check-config/check-i18n/check-content/bulk-new-posts/new-post/sync-codes；失败一律 ❌+exit 1，check-content 的静默回退 `'en'` 根除）+新 `scripts/lib/walk.ts`（递归 walker 六份复制收口，template-audit 内部三份含，行为逐字节保持——check-content/check-config 前后输出逐字相同）；`refresh-audit` 的 `STALE_CATEGORIES`/`STALE_AFTER_DAYS` 改 import content-utils 单源（审计口径=页面横幅口径）；`flattdefaultKeys`→`flattenKeys` 纯改名；submit-indexnow/gen-assets 补 `main().catch` 友好兜底（对齐五个兄弟脚本）。
- **release-ops 发布双门**——publish job 加 `environment: npm`（GitHub Environment 已建，owner required reviewer——**此后 ops-v* 发布与手动 dispatch 都会在 Actions UI 挂起等 owner 批准**）+checkout `fetch-depth: 0`+tag commit main 祖先守卫（`merge-base --is-ancestor`，堵「任意 commit 打 tag 绕过 main 审查直接 OIDC 发布」口子：分支保护不覆盖 tag）；5 条新契约测试钉（含 environment 字段与守卫位置）。
- **_headers 安全头补齐**——`Strict-Transport-Security: max-age=31536000`（刻意无 includeSubDomains：主域可能有本站不控制的兄弟子域，且 HSTS 一旦被浏览器缓存无法快速回滚；pages.dev 拿不到 zone 级 HSTS，`_headers` 是唯一途径）+`Permissions-Policy: camera=(), microphone=(), geolocation=()`（对 AdSense/giscus/GA4 零影响）；CSP 评估后有意不上（AdSense 脚本+giscus/YouTube iframe 需按 fork 定制白名单，严格 CSP 会静默弄挂模板用户页面）。
- **src 站点清理**——TrendingNow 死组件删除（零引用，~55 行不可达代码）；`absoluteUrl` 收口 `siteAbsolute` 单一组装点（languageAlternates 同源）；阅读时长估算下沉 `estimateReadMinutes` 进 content-utils 可测化（幽灵 `zh`/`ko` 语言表移除，按主子标签判定 CJK，3 条测试）；`src/lib/content.ts` 补 re-export。

## [2.24.0] — 2026-09-14

### Fixed

- **landing zh 同意横幅本地化 + 隐私链接 404 修复（GA4/广告开启前置）**——zh 是落地页专属语言（wiki UI JSON 只有 en/ja），BaseLayout 推导的同意横幅在 zh 页面拿的是英文兜底文案 + `/zh/privacy-policy/`（不存在的路由，404）。此前 GA/广告 env 为空、横幅根本不渲染，缺陷不可见；一旦填 `PUBLIC_GA_ID` 开启统计（或开广告）即现形。修复三处：BaseLayout 新增可选 `consent` 覆盖 prop（labels+隐私链接整组，并给 fallback 推导加真实 wiki locale 收敛——landing-only htmlLang 的隐私链接回落 defaultLocale，不再派生出死链）；`landing.ts` zh 块补中文文案（Cookie 标题/「本站为免费运营，使用 Cookie 进行流量统计与广告展示。」/同意/拒绝/隐私政策）；`LandingLayout` 一处下传即覆盖全部 zh 页面（落地页/comparison/community/docs 全走 LandingLayout）。en/ja 路径零变化（en 派生文案与覆盖等价故不填，ja wiki locale 原生走 JSON）。
- **zh 落地层补中文隐私政策页 `/zh/landing/privacy/`**——上条修复时隐私链接暂指英文法律页（wiki 层法律页正文按 PRD 保持英文），中文访客读不通；本条在 zh landing 层新增中文隐私政策页（正文忠实镜像 `LegalContent.astro` privacy-policy 英文版：GA consent 门控 / AdSense / Cloudflare / giscus / YouTube 披露一一对应），横幅链接随之切到 `/zh/landing/privacy/`。页面位于 `src/pages/zh/landing/`（LANDING_PATHS 目录内），fork 双通道（apply-template CLI + setup.yml）自动清理，en/ja 零变化。

### Changed

- **demo 站 anvil.wiki 接入 GA4**——GA 媒体资源建于 PicBoil 账号（属性 554090475 / 网站数据流 15775651036），衡量 ID `G-X10CG7N6P6` 填入 `wrangler.toml` `[vars]`（该文件存在时是 CF Pages env 唯一真相源）。同意横幅门控实测：未点「同意」零加载（dataLayer 不存在、零请求），点「Accept」后 gtag 200 + `g/collect` page_view 204，GA 实时报告见活跃用户；zh 页同意持久化后回访不再弹横幅。fork 用户不受影响（apply-template/setup.yml 双通道仍写 `#PUBLIC_GA_ID = ""` 注释占位，demo 值不继承）。

## [2.23.0] — 2026-09-14

### Changed

- **Astro 5.18.2→6.4.8→7.3.2 两跳迁移（@astrojs/mdx 4.3.14→8.0.1、astro-icon 1.1.5→1.2.0、@astrojs/check 0.9.4→0.9.10）**——官方 audit 的全部 astro 系通告（1 critical AVIF RCE + Host-header SSRF / slot-name XSS 2 high + moderate/low ×5）随迁移清零。**fork 常规 merge 零迁移**：frontmatter schema、内容 API、配置契约、命令面零变化；Content Layer 六条踩坑逐条重验仍成立；Rust 编译器严格化（模板全良构零报错）与 Sätteri Markdown 管线（本仓零 remark/rehype 插件）零迁移成本。视觉零漂移钉死三处：①`compressHTML` 显式 `true`——v7 默认改 `'jsx'` 会剥相邻 inline 元素间空白致单词粘连；②`vite.build.cssMinify: 'esbuild'`——Vite 8 默认 Lightning CSS 把 `@media (min-width:…)` 重写成区间语法 `width>=640px`，2023 年前内核（旧 X5、Safari <16.4）整条丢弃 = Tailwind 全部断点失效；③postbuild 对渲染期内联 scoped 样式做同样的区间语法降级（该路径绕过 cssMinify；契约测试钉住接线）。⚠️ 已知无害告警：`@astrojs/tailwind` 5.1.5 的 peer 尚未声明 astro 6/7，实测全功能存活（CSS 产物规则级对比一致），`pnpm install` 会提示 unmet peer，忽略即可。
- **C 层依赖收官：`pnpm audit` 终局 27→0**——vitest ^4.1.10→^4.1.11（@vitest/mocker path traversal ×2 moderate）；esbuild low 随 Vite 8 自然达标；extract-zip ×2 high 随 astro 7 依赖树重排整体消失（A 层批因其上游补丁线 2.0.2 未发布判"不可修"，此处意外闭环）；`pnpm-workspace.yaml` overrides 六条回收留一条（fflate ^0.7.5——@iconify/tools 仍钉旧线；sharp/fast-uri/js-yaml/svgo×2 在 astro 7 树内原生过线），sharp 直接依赖 ^0.35.4 作显式地板。

### Fixed

- **同日期文章平局序根治**——demo 三文同日（08-31）时 astro 6 content layer 的基础迭代序变化洗牌了首页 Recent Updates 卡序（emberforged-armor-set ↔ forging-guide 互换实证）：排序对 `date` 平局的次序此前依赖 getCollection 内部序，跨版本不稳定。共享比较器 `newestFirst` 加 entry id 字典序 tie-break 并导出，`getEntriesByCategory` / `getRecentEntries` / `getEntriesByTag` / `rss.xml` / `llms.txt` 五处 date 排序统一收口；content-utils 增平局复现测试。

## [2.22.0] — 2026-09-14

### Fixed

- **A 层依赖漏洞清理(pnpm overrides,issue #37 / roadmap「依赖漏洞分层清理」提案)**——`pnpm-workspace.yaml` 新增 overrides,把构建期传递依赖钉过官方 advisory 补丁线:sharp ^0.35.4（libheif/libvips ×2 high）、fast-uri ^3.1.6（×4 high）、js-yaml ^4.3.2（high）、fflate ^0.7.5（moderate）、svgo 3.x→^3.3.5 与 4.x→^4.1.0（**范围限定双条**，树中 3.3.4+4.0.2 双大版本并存，各归各的补丁线而非一刀切 4.x 炸消费方 API）——`pnpm audit` **27→15**（high 13→4、moderate 10→7）。🚨 pnpm 11 的 overrides 必须写在 `pnpm-workspace.yaml`：package.json 的 `pnpm.overrides` 字段被 v11 无声忽略（install 报 "Already up to date" 不重解析）；extract-zip（×2 high，@iconify/tools 传递）的 advisory 补丁线 2.0.2 **在任何 registry 都未发布**（最新 2.0.1），override 不可满足，留待上游发版后跟进。sharp 0.34.5/0.35.3→0.35.4 原生模块小版本跳：gen-assets 实测产物与旧版字节级一致 + 八门禁全绿。剩余 15 条全在 B/C 层：astro 系（critical AVIF RCE + SSRF/XSS 2 high，随既有 5→7 迁移清）、extract-zip ×2（上游未发布）、vitest ×2 moderate + esbuild low（C 层独立小项）。
- **wiki 移动菜单搜索键双绑定根除**——v2.21.0 搜索批让 SearchButton 直接绑定 `[data-open-search]`（替代 `.click()` 代理），但 SiteHeader 里旧代理脚本没删：两个 handler 挂同一菜单按钮，一次点击触发两次 `openModal()`，第二次 `showModal()` 按规范对已打开 dialog 抛 `InvalidStateError`（async 函数内变 unhandled rejection；功能无损：菜单照关、弹窗照开，老内核无 dialog 分支幂等无错）。删除 SiteHeader 冗余脚本（菜单收起已由 SearchButton 的 `bindTrigger` 内置处理），`openModal` 加 `modal.open` 幂等守卫兜底一切双触发路径。
- **inline 脚本全仓 ES2018 收口**——公告关闭脚本带着可选链进了 v2.21.0 产物（`LandingLayout` dismiss 监听用 `?.`、两处可选 catch 绑定），微信 X5/pre-13.4 Safari 内核上整段 SyntaxError、公告 × 直接失灵；契约测试当时只锚 SearchButton 单文件没接住。修复：公告/主题切换（`ThemeToggle` 可选链使老内核主题按钮同病）、FAQ aria 同步（`FaqSection`）、StickyBanner、BaseLayout no-FOUC 六处脚本全部 ES2018 化；`tests/handbook.test.ts` 新增全仓 `is:inline` 语法门禁（可选链/空值合并/可选 catch 绑定任一出现即红），处理型 `<script>`（Vite 转译）不受约束。
- **pagefind 指纹替换收窄到模板字面量 URL**——转译脚本的 `?v=` 盲替换落进了 pagefind.js 内部正则字面量（basePath 派生的 `import.meta.url.match(/^(.*\/)pagefind.js…$/)`），`?` 在正则里是量词、注入后该正则对任何 URL 永远失配。当前 esbuild 的 `import_meta = {}` shim 使该分支不执行（零功能影响），属惰性地雷；收窄为「文件名后随反引号才注入」（对 1.5.2 六个 bundle 实证：8 个 URL 位点全后随反引号，3 个正则字面量+2 个文案串全部跳过），契约测试钉住收窄形态。

## [2.21.0] — 2026-09-14

### Added

- **landing 全站搜索：社群精华/对比页/落地页正文进 Pagefind 索引，搜索入口扩到全部 landing 页**——用户反馈「搜索只能搜手册，搜不到群聊精华」：社群精华页（`CommunityHighlights`）、对比页（`ComparisonPage`）、中英落地页正文（`landing.astro`/`zh/landing.astro` 九个营销区块）标记 `data-pagefind-body` 进索引，微信 QR 浮卡有意留在标记外（卡片文案永不成为搜索结果）；`LandingLayout` 的 `search` 开关默认 false→true——v2.14.0「营销 landing 不进搜索」的噪音隔离决策在当时 landing 页零索引内容的前提下成立，现在 landing 自身有了可搜内容（精华/对比/卖点），全站互搜才是预期；docs 页显式传参不变，共享文案 placeholder 改「Search AnvilWiki.../搜索 AnvilWiki…」（原「Search the docs.../搜索手册文档…」覆盖面已失真）；`tests/handbook.test.ts` Pagefind 契约扩多条钉住（三类页面标记在位/浮卡在标记外/布局默认开搜索+移动菜单搜索入口）。
- **landing 公告条可关闭**——用户反馈横幅要有关闭按钮：右上角 ×（`lucide:x`，aria-label 走 landing.ts 新增 `announcement.dismissLabel` 双语文案「Dismiss announcement/关闭公告」），点击移除公告条并写 localStorage；持久化按**公告文本**做键（`landing-announcement-dismissed`），关掉的是当前这条——下次发版新文本的公告会重新出现；存储被隐私扩展拦截时降级为「能关但不记忆」（StickyBanner 同款模式与注释口径）。

### Changed

- **demo 顶栏模板入口从裸锤子图标改为带文字标签**——demo 访客（尤其新手）把 header 右侧 icon-only 的锤子当成游戏内「锻造」功能（title 悬停提示触屏不可见），反向误导；现宽屏（lg+）显示「Built with AnvilWiki」文字标签、窄屏回落图标，移动端菜单入口文案统一同源。文案收进 `src/config/project.ts` 的 `landingLink` 常量（跟随 `zhLandingLink` 先例：demo 专属层走 config 不进 locale JSON，fork 随 `landingLinkEnabled` 翻转永不渲染），页脚锤子为站牌 logo 无歧义不动。

### Fixed

- **搜索在老内核手机上从「点了没反应/没输入框」到可用、可定位（用户手机回访多轮渐进根治，每轮修好一层暴露下一层）**——第一层「弹窗打不开」：SearchButton 的 inline 脚本含 ES2020 语法（`?.`/`??`，inline 不可转译），微信 X5/旧 WKWebView 等老内核整段 SyntaxError 搜索全灭；landing 又曾把整个 SearchButton（含 `<dialog>`）包进移动端 `hidden` 容器——现代内核 showModal 靠 top layer 逃逸 display:none 子树无恙，老内核非模态回退对话框永远 0×0 不可见。修：inline 脚本重写为 ES2018 安全并**直接绑定 `[data-open-search]`**（挂 DOMContentLoaded，替代经 hidden trigger `.click()` 的双跳代理；LandingLayout 代理脚本删除）；field 变体触发按钮自带 `hidden sm:inline-flex`（<sm 隐藏，全宽搜索条本就替代它）、dialog 恒在渲染树；`#search-modal` 补 `position:fixed + 四向 inset + z-index`，无 showModal 的浏览器里 open 对话框也是可用覆盖层（原先按行内流落进 56px 头部行被压扁）；非模态回退补无 `close()` 时的 `removeAttribute('open')` 关闭路径。第二层「弹窗开了但没有输入框」：Pagefind 官方 6 个 bundle（pagefind-ui.js/pagefind.js 等）自带可选链（42 处 `?.`），老内核执行即 SyntaxError → PagefindUI 永不挂载。修：新增 `scripts/transpile-pagefind.mjs` 接入 postbuild（esbuild `target: es2018` 原地转译全部 `dist/pagefind/*.js`，import 指引/wasm/fragment 资产不动），转译后零可选链且功能实测无损；autofocus 顺带收窄到精确指针设备（手机程序化聚焦拉起软键盘，旧 iOS WebKit 会把 fixed 弹窗顶出屏外，触摸端由用户自行点输入框）。第三层「修好了也到不了手机」：v2.14 写进 `public/_headers` 的 `/pagefind/*` 一天缓存 + 7 天 stale-while-revalidate 把「索引数据」和「UI 代码 bundle」一起缓存，转译修复部署后老用户手机仍拿旧脚本最多 24 小时——改 `max-age=0, must-revalidate`；又发现 CF 区域级 Browser Cache TTL 把浏览器侧 max-age 钳到 4 小时，转译脚本再加**每部署内容指纹**：UI import（全部 HTML）与 entry/worker 引用（pagefind.js 内部字符串）统一追加 `?v=<bundle 哈希>`，任何搜索修复跨部署即时生效。配套兜底：挂载失败不再静默——dynamic import 失败时把 `search.loadError` 文案写进弹窗（新增四语键：en/ja locale JSON + landing.ts en/zh），用户看到「搜索加载失败，请刷新页面后重试」而不是神秘空框。子结果定位：Pagefind 子结果只锚**带 id 的标题**，社群精华条目 h3 原本无 id → 深处命中只能到页首，千条内容无从找起——五类条目 h3 加内容哈希稳定锚点 `hi-<section>-<djb2>`（日更前置不打漂、文本不变锚点不变），配 `scroll-mt` 分档让跳转落在粘性头部+chips 之下可见；顺带修 `processResult` 规范化给带 `#` 的 URL 追加尾斜杠、砸坏锚点跳转的隐患。契约测试钉：inline 脚本无 `?.`/`??` + 直接绑定、postbuild 转译接线 + 指纹化，防回退。
- **landing 移动端适配修复批（手机 390×844 实测）**——① hero 文案列被终端安装命令 `<pre>`（`white-space:pre` 的 min-content=最长行）撑到 455px：grid 项缺 `min-w-0`，`section overflow-hidden` 把「Live Demo」CTA 裁出屏外，补 `min-w-0` 根治；② 微信 QR 浮卡手机端默认展开盖住约 77% 视口，改为桌面（sm+，≥640px）默认展开、手机默认收起走 pill 展开（panel 服务端即 `hidden`，无 JS 环境也不再糊脸，桌面自动展开由脚本接管的取舍已注释）；③ landing 头部 <640px 无任何导航入口（learn/dev/Highlights/GitHub/Demo 全是 `hidden sm:inline-flex`），补原生 `<details>` 移动菜单（wiki SiteHeader 同款零 JS 模式，用户反馈后定版在**品牌 logo 左侧**、面板左对齐弹出）；④ 公告条手机折 3 行推顶内容，`line-clamp-2` 钳制；⑤ 用户反馈「首页也要搜索功能」：移动端 field 搜索胶囊在 <sm 只剩 36px 小图标太隐性，头部下新增**全宽搜索条第二行**（sm:hidden，sticky 常驻，点开同一 Pagefind 对话框），header 行内的小图标入口移动端不再渲染（对话框仍常挂载）；头部移动端总高 56→104px，连带补偿全部粘性/锚点偏移——社群页 chips 条 `top-14`→`top-[6.5rem] sm:top-14`、`#daily`/`#daily-report` `scroll-mt-20`→`scroll-mt-28 sm:scroll-mt-20`、五个分区 `scroll-mt-28`→`scroll-mt-40 sm:scroll-mt-28`（chips 49px 也压在头上）、手册课正文标题 `prose-headings:scroll-mt-20`→`scroll-mt-28 lg:scroll-mt-20`。

## [2.20.0] — 2026-09-13

### Added

- **AGENTS.md 套件清单一致性测试(第 17 套件 tests/agents-consistency.test.ts)**——命令表的「N suites (a, b, …)」钉到实际 `tests/` 目录:套件增删漏更 AGENTS 即 CI 变红。计数十天漂三次(12→v2.18.0 漏更 community-digest→14→16),而 AGENTS.md 每个智能体会话都会加载,过期清单天天误导;自 #33(CHANGELOG 契约门禁)复制形态的第二个 meta 一致性门禁。AGENTS 套件计数 16→17 同步。

## [2.19.0] — 2026-09-12

### Added

- **docs/comments.md 新增「轻量留言 / 反馈 / 在线沟通备选」节（PR #31，关闭 issue #28）**——想要不碰 GitHub 的普通访客也能留言/提反馈/在线聊时的四档选型表（Waline/Twikoo、Tally/Google Forms、Crisp/Tawk.to、Remark42），附 Cusdis 已于 2026-07 归档勿选提醒；重申本模板不内置、接哪个都学 `Comments` 组件的 env 门控模式（不配置 = 零加载，Lighthouse 不还债），文末互链手册 integrations 课双语。
- **CHANGELOG 发版契约测试（第 16 套件 `tests/changelog.test.ts` 3 条，PR #33，凌晨自动化产出）**——首段必须是 `[Unreleased]`、`[Unreleased]:` 指针必须等于 `compare/v最新版...HEAD`、全部版本段必须有引用链接；把「发版忘补空 [Unreleased] 头 / 忘上移指针」（5 次前科）从纯纪律变 CI 门禁——下次发版若漏，`pnpm test` 当场红。

### Fixed

- **手册旧 slug 301 重定向（用户报障 `/zh/landing/docs/pick-your-game/` 404）**——2026-09-02 手册教学法重构（v2.8.0–v2.12.0）拆除 7 个旧章 slug、v1.14 章节拆分（2026-08-17）又拆除 2 个，共 9 个旧 URL×中英对旧书签/旧分享链接硬 404。新增 `public/_redirects` 36 条**精确路径** 301（9 slug×中英×带/不带尾斜杠两形态——CF 只对真实存在的目录做补斜杠规范化，死路径的裸形态必须单列规则；目标按重构 spec 的权威新旧映射，站内本就零残留断链、Bing 实测旧 URL 未被收录，属防御性收口）；精确路径 only——占位符/通配规则曾与 Cloudflare 目录规范化打成无限循环（v2.4.0 前科）；文件属 demo 层（fork 无 /landing/docs 路由），随 `LANDING_PATHS` 双通道（CLI + setup.yml landing 步骤）fork 时删除；新增套件 `tests/redirects.test.ts` 6 条（精确源集含两斜杠形态/中英对称/源不得遮蔽活页/目标真实存在/无链式/双通道同步钉）。
- **CHANGELOG [Unreleased] 段与 compare 指针补回（PR #30）**——v2.18.1 发版收尾提交（2bc3cea）把空头和 `[Unreleased]: compare/v2.18.1...HEAD` 指针一起删了，违反发版清单第 3 步「指针上移到新版本」要求指针常在的本意（该指针缺失已有 5 次前科）；下次发版时按清单将本段改日期标题、指针上移即可。
- **社群日报 JSON 尾换行逐日 ping-pong 根治（第 11 轮审计发现，第 2 例实证）**——23:00 自动化裸写 `community-digest.json` 不带尾换行，人工补回后次晚又丢；三处收口：spec 写文件步骤与自动化 prompt 补「恰好一个尾换行」要求、`tests/community-digest.test.ts` 新增第 9 条契约钉死、PR #32 合并时顺带补回当日文件。

## [2.18.1] — 2026-09-10

**文档一致性修复批 + 内容日期戳 UTC→本地日修复：七天「行为 vs 文档」漂移审计全部发现当日闭环——PRD 更新记录表停更 8 版补齐、开发手册管道课接上任务选择器、发版清单补齐无门禁纪律步；顺带根治五处脚本凌晨把昨日日期写进 frontmatter 的错写。**

### Fixed

- **内容日期戳 UTC→本地日(五处脚本统一收口)**——`bulk-new-posts` / `sync-codes` / `new-post` / `apply-template` / `refresh-audit` 的「今天」原来都用 `toISOString()`(UTC),凌晨本地管道场景(CST 00:00–08:00)会把**昨天**的日期写进 frontmatter(sync-codes 在 03:10 CST 实测写入 09-09、当天实为 09-10,dogfood 发现)。抽出共享 `scripts/lib/today.ts`(`todayIso()` 按本地日历取日),五处统一替换;`refresh-audit` 在 CI(UTC)下行为不变,本地运行阈值日与用户日历一致。新增第 14 套件 `tests/today.test.ts`(3 条:本地日/零填充/与 UTC 偏差 ≤1 天);顺带修正 AGENTS 命令表套件计数 12→14(v2.18.0 漏更 community-digest,本次发现即修)。
- **docs/PRD.md §更新记录表补 v2.14.0–v2.18.0 八行 + 错序 v2.7.0 行归位**——表止于 v2.13.0（2026-09-02），根因是「PRD 更新记录」自 v2.14.0 起从发版实践静默消失、且从未写进成文发版清单（docs/development.md 原清单对 PRD 只要求 §14.2 标 ✅），八门禁与巡检均抓不到；8 行按各版 CHANGELOG 段压缩，挂在表尾的 v2.7.0 行归位到 v2.6.3/v2.7.1 之间。
- **开发手册管道课（dev 第 8 课 en+zh）「One full run」第 3 步补 Run workflow 任务选择器说明**——v2.17.0（946c7a3）给 auto-content.yml 新增 `task` 输入后，课内仍是单任务描述；现补「任务选 import-csv（默认）；兑换码批量同步走 sync-codes 任务（同一套八道门禁、同一契约）」，frontmatter `updated` 同步 2026-09-10，双语 parity 保持。
- **docs/content-pipeline.md sync-codes 节 require-output 表述补全**——原句只覆盖「重跑零改写」，现含空 csv_text（且仓库根无 codes-sync.csv）与仅表头/全滤空两条早退失败路径（对齐 7bdc3eb+28b6ad9 契约）。
- **CHANGELOG [2.18.0] 社群页条目折入「每日报告支持按日期切换 + 第二轮专家团优化（减负+大字+秩序收敛）」**——e359dc7/2bc6550 两提交此前未记。

### Changed

- **demo codes 页 9 月保鲜第二轮（automation PR #25）**——codes 页新增 EMBERFALL-2026（en+ja 同步 lastModified），标题/摘要/「as of」日期更新到当期有效口径。
- **docs/development.md 发版清单重排 1-8 防复发**——第 2 步补 docs/roadmap.md 版本头（曾连续 4 版漏更，PR #15）、新增「docs/PRD.md 更新记录表补一行」（注记：无门禁，漏更不报警）与 AGENTS.md Status 两步；本次发版即按新清单执行。

## [2.18.0] — 2026-09-09

**社群精华页上线（/landing/community + /zh/landing/community，每日 AI 管道供数）+ 24h 只读风险审计闭环：课程评价红线历史清理补漏、digest JSON 契约测试兜底、日报渲染 newest-N 窗口。**

### Added

- **落地页新增「社群精华」页(/landing/community + /zh/landing/community)**——把主理人微信交流群(2026-08-16 建群)的真实讨论整理成常青内容页:五分类(精华干货/避坑警示/问答精选/反馈建议/动态公告)+23 天每日速览+**每日 12 维结构化报告**(数据概览/精华观点/答疑/干货/高频问题/选题预告公开;未解决/活跃成员/新人/情绪研判属主私有,走 gitignored 本地报告与 PR 正文),全部由 AI 管道从 2298 条群聊记录整理(仅群昵称、原始记录不公开、可申请删除)。数据存 `src/components/landing/community-digest.json`(schema v2,组件同目录,fork 时随 landing 层整体移除,零 LANDING_PATHS 改动);展示标签在 landing.ts 新节 `communityHighlights`(en/zh);footer+header 导航双入口+llms.txt 补一行。**页面经 UI/UX 专家团(布局/视觉/响应式/可读性 4 视角)大宽屏重构**:1600/1728 阶梯容器(LandingLayout 新增 wide 属性)、每日速览全宽横滑带、章节差异化密度卡片、TOC scroll-spy、修复 QR 浮层死引用;每日报告支持按日期切换,随后第二轮专家团优化(减负+大字+秩序收敛)。配套每日定时管道(automation-ed12b284,每天 23:00):wechat MCP 抓取→六分类+12 维日报→PR 更新 JSON(不自动进 main),契约见 docs/superpowers/specs/2026-09-08-community-digest-pipeline.md。
- **`community-digest.json` 契约测试(第 13 套件,8 条)**——每日 AI 管道是全仓唯一无机械校验的内容写入路径,组件对 JSON 深取字段(`r.stats.messages`/`r.quotes.length` 等),坏增量只会在构建期炸且 PR 红灯可被人工越过;测试钉 spec §4/§5 全部机械不变式:五分类 id 顺序与条目形状、`daily`/`reports` 严格倒序且 `daily` 抵达 `since`、`reports` 精确公开键集(兼证 §3.5 私有维度零泄漏)、隐私正则全文件扫描(`wxid_`/`gh_` 公众号 id/11 位手机号)、每个条目日期都有 `daily` 行。内容级红线(禁编造、特定课程评价禁令)**有意不做机械校验**防误伤未来合法内容,仍走 spec 清单+PR 人工合并。spec §4 schema 升 v2(补 `reports`)、§3.5 渲染表述、§7 契约测试节三处漂移同步修正。

### Fixed

- **社群精华「特定付费课程负面评价禁令」历史清理补漏**——2026-09-08 主理人指示(efbaee8)清了「听涛 888 小白课」全部 7 处,但同类「生财航海」负面评价仍在公开 JSON:09-01 日报 takeaway「课程评价『适合跑通流程,内容一般』」、pitfalls 干货「老师只教找词方法不负责选词」、qa「生财会员怎么收费/不建议现在报/内容只是简单入门」、faq 求评价条目(「值不值得买」「值得报吗」)、选题预告「生财航海 vs 开源项目」(source 含负面评价)、08-30 速览「聊课程评价」。按红线概括措辞清理:负面评价与求评价条目删除或剪除评价子句,事实市场数据(一期 700 站 70 个同游戏的内卷数据、案例站流量数据)与正面引用(「航海好事」)保留。24h 只读审计发现,主理人拍板全面清理。
- **`sync-codes --require-output` 补齐全部零产出早退路径**：脚本有两条提前 exit 0 的路径会绕过末尾的 require-output 检查，CI 里表现为八道门禁绿灯、create-pull-request 无 diff、无 PR——恰是该 flag 要杜绝的空跑形态。①缺输入文件（Run workflow 派发 `sync-codes` 任务但 `csv_text` 留空且仓库根无 `codes-sync.csv`；`bulk-new-posts` 同路径自 v2.0.1 起 exit 1，管道接入时漏移植 `|| REQUIRE_OUTPUT` 子句）；②零数据行（仅表头/全注释行/被 `--locales` 滤空时 "Nothing to do" 提前退出；`bulk-new-posts` 无此早退，天然被末尾检查兜住）。24h 审计+复检两轮发现，退出码路径实测复现与复验；契约测试钉双脚本退出码同构防回退。

### Changed

- **「每日报告」区加 newest-N 窗口(`REPORTS_VISIBLE`=14)**——日期切换功能此前把全部日报渲染成 hidden panel+option,页面 DOM 随天数线性增长;收敛到与章节区 newest-N 同一哲学,更早历史留在 JSON 供日后归档页,窗口外的速览卡片点击不跳转(优雅降级,零报错)。

## [2.17.0] — 2026-09-07

**管道生成器扩展收官：codes 同步成为 `auto-content.yml` 的第二个任务（与 import-csv 同一套八道门禁 + require-output 契约）；顺带修复跨语言 fan-out 只带首行的静默掉码缺陷。**

### Added

- **`sync-codes` 接入 auto-content.yml 管道(管道生成器扩展收官)**——Run workflow 任务选择新增 `sync-codes`:把 `codes-sync.csv` 粘进 `csv_text`(或 commit 到仓库根留空),生成器确定性合并进 codes 页 frontmatter,**同一套八道门禁前置**,绿了才开 draft PR;与 import-csv 同契约——`--require-output`(所有行已应用的重跑响亮失败,不开空 PR,sync-codes 脚本新增该 flag)、内容白名单 add-paths、任务级固定分支 `chore/sync-codes`(与 import-csv 的 `chore/auto-content` 互不干扰,任务不混 PR)、零 secrets、LLM 永不进 CI;PR 正文按任务提示 codes 页特有的复查项(非 en 措辞/title·summary 码数与日期)。契约测试钉:sync-codes 生成步 task 门控+require-output、双任务分支表达式、门禁前置、草稿 PR;docs/content-pipeline.md 补任务用法+候选标 ✅。

### Fixed

- **`sync-codes` 跨语言 fan-out 只带 slug 首行**——`fanOutLocales` 此前只复制该 slug 首个显式行的**一行**,多码 CSV(如 en 两行过期翻转)在没有显式行的语言页上会静默漏掉第 2..N 个码(demo 站 9 月保鲜实测踩中:en 计划 2 码、ja 只翻 1 码);改为跟随首个语言行的**整组行**(插入序首个有行语言为准,不跨语言混源),fan-out 提示带码数,测试钉多码整组/首语言为准两条;docs/content-pipeline.md 两处 fan-out 表述同步。

## [2.16.1] — 2026-09-07

### Fixed

- **`pnpm sync-codes` 24h 风险审计四项闭环**(1 Important + 3 低置信,纯加固零语义放宽):① CSV slug 含路径分隔符(`/`、`\`)或控制字符解析期即拒——原先 `/` 会在 `key.split('/')[1]` 处被静默截断,把码写进截断后命中的另一张已有页且计划标签同步失真(dry-run 实证;win32 反斜杠上跳同根因);② 混合 LF/CRLF 文件响亮中止——原先 `includes('\r\n')` 判定会把混合 EOL 整文件翻转,破坏「块外逐字节保留」承诺;③ 双引号值仅解码 `\"`/`\\`,其余转义(`\n`/`\t`/`\u…`)响亮拒绝——原先一律丢弃反斜杠误读,误读值会在触碰重写时静默固化;④ 页面写入改同目录临时文件 + `renameSync` 原子替换,进程中途被杀不再留下截断 MDX。测试 153→156;文档同步 content-pipeline/SKILL.md。

## [2.16.0] — 2026-09-06

**codes 页批量同步脚本：`pnpm sync-codes` 把「新增/过期兑换码」从 AI 会话搬进确定性脚本（第 15 个运维脚本，管道生成器扩展第一步）。**

### Added

- **`pnpm sync-codes`:codes 页批量同步脚本(第 15 个运维脚本,管道生成器扩展第一步)**——读仓库根 `codes-sync.csv`(`locale,slug,code,status,reward,expiryDate,source`,CSV/TSV 自适应,`--dry-run` 预览),确定性合并进已有 codes 页的 frontmatter `codes:` 数组:新码前置、过期翻转但保留(长尾 SEO)、空可选单元格保留现值、零改写页不重写(lastModified 是保鲜信号,无真实变更绝不空跳);**全语言同名页同步**——显式行优先(每语言可给翻译行),无行的语言自动跟随该 slug 首行 fan-out(码不翻译,reward/source 照搬需人工复查非 en 措辞,计划输出逐条提示);合并语义与 anvil-update-codes 技能逐条对齐,是该技能的机械半边;先全量校验后写入(all-or-nothing),扁平标量解析器遇到未知字段/行内注释/嵌套结构响亮中止绝不盲写,单元格含换行/控制字符解析期即拒(不写出非法 YAML),CRLF 页面兼容且保留原 EOL 风格,lastModified 随写随更。纯函数下沉 `scripts/lib/sync-codes.ts`(第 12 套件 tests/sync-codes.test.ts,含 fan-out/CRLF/控制字符/序列化幂等逐字节钉死);CSV/TSV 解析器抽共享 `scripts/lib/delimited.ts`(bulk-new-posts 同源复用);目标页必须已存在,同步不建页;未知 flag 一律报错(防 `--drry-run` 笔误静默真写)。管道接入(auto-content.yml 任务输入+契约测试)留独立小版本(docs/content-pipeline.md 候选已标注)。文档同步:AGENTS 命令表+套件计数/手册附录 C 双语(20→21 条)/content-pipeline 新节/PRD 脚本计数/anvil-update-codes 技能批量提示+示例去行内注释。

## [2.15.1] — 2026-09-06

**anvil-find-keywords 技能收口：SKILL.md 与 docs/sourcing.md 逐字对齐（早期爆发轨具体阈值 + 英文手册路径），零代码行为变更。**

### Fixed

- **`anvil-find-keywords` SKILL.md 与 docs/sourcing.md 逐字对齐收口**(24h 风险审计两条低置信观察闭环):早期爆发轨从意译「非官方互动达标且在涨」补齐具体阈值——独立发布者 ≥3(非官方账号、非同一文案的搬运)、传播横跨 ≥2 类平台(如 Reddit + YouTube)、非官方互动 ≥20 次或播放 ≥500 且复查时仍在涨;方法论来源补英文手册路径 `docs/handbook/en/find-candidates.md`(原只引 zh 版)。

## [2.15.0] — 2026-09-05

**挖词选品技能：新增 `anvil-find-keywords`（第 6 个 anvil-\*），把 docs/sourcing.md 的 9 渠道挖词方法论变成智能体可自动执行的工作流。**

### Added

- **`anvil-find-keywords` 挖词选品技能(第 6 个 anvil-\*)**:把 docs/sourcing.md 的 9 渠道挖词 + 意图满足度 + 判决框架整理成智能体可自动执行的工作流(用户:「整理一套能让智能体自动挖词找词的提示词」)——Step 0 输入收集(市场/已有站/付费工具账号/本轮预算)→ Step 1 多渠道挖候选(渠道编号对齐 sourcing.md;agent 自助通道:SteamDB 反爬换 steamcharts/二手汇总、old.reddit 异常值、CrazyGames sitemap、Trends RSS、开发者追更、`alternative` 二创、预告埋伏、AI 类游戏;用户通道:TikTok 登录墙贴链接验证、付费工具给查询式回填)→ Step 2 逐候选两分钟快验(SERP 构成 + 意图满足度 + 搜索萌芽 + 可玩供给)→ Step 3 判决打分(需求轨 7 项/早期爆发轨/KD 分档,点名未测项)→ Step 4 落盘 `seo-reports/game-pipeline.md`(已 gitignore;决定/上线日期/链接三列对齐多站台账口径,【考虑】带 3/7/14/28 天复查日,不覆盖用户已填结论)→ Step 5 交接(game-selection 四层漏斗 → requirements 两张表 → anvil-new-article/batch-articles)。五条红线:禁编造数据/未测≠零/平台内流量≠独立需求/拍板在用户/不覆盖用户结论。技能枚举同步 5 处:README 中英技能表(5→6 个)、AGENTS.md 产页章节、PRD 架构树、docs/README 阅读路径 A(懒人通道)/C。

## [2.14.1] — 2026-09-03

**文档中心顶栏优化：搜索触发器升级为品牌组旁的加宽搜索胶囊。**

### Changed

- **文档中心搜索触发器升级**:SearchButton 增 `variant='icon'|'field'`(默认 icon,wiki SiteHeader/404 零改动);docs header 的搜索框改为加宽胶囊——占位文字(sm+,zh「搜索手册文档…」来自 landing.ts search 段)+ ⌘K 提示(md+),窄屏退化为图标,置于品牌组之后 flex 撑开(max-w-xs)——原小图标挤在右侧不显眼(用户反馈)。营销 landing 与 wiki 侧均不受影响。

## [2.14.0] — 2026-09-03

**文档中心接入全站搜索（手册 41 课×双语）+ GSC API 接入引导三层修复。**

### Added

- **手册×双语接入全站搜索**:HandbookChapter `<article>` 加 `data-pagefind-body`(面包屑/页脚 `data-pagefind-ignore`,H1 加 `data-pagefind-meta` 对齐 ArticlePage)——Pagefind 的规则是站点任一页面标记 body 后**未标记页面整体排除出索引**,此前只有文章页标记,落地页与两本手册对站内搜索完全隐形。Pagefind 按 `<html lang>` 自动分语言索引,zh 页搜出 zh 结果;wiki 里搜「GSC」也能命中手册课。SearchButton 增可选 `labels` 覆盖(zh 不是 wiki locale,`getUi('zh')` 会回退英文),locale 放宽为 string——wiki 侧 SiteHeader/404 调用零改动;landing.ts 接口+双语数据增 `search` 段,LandingLayout 增 `search` 开关,8 个 docs 路由(en+zh × hub/learn/dev/[slug])开启,营销 landing 保持无搜索。契约测试钉住 `data-pagefind-body`:丢了它全部手册静默退出索引而所有门禁仍绿。
- **shortTitle 可选 frontmatter 覆盖字段**:`lib/handbook.ts` `shortTitle(title, override?)` + handbook schema `shortTitle`(≤40 字符,optional)+ HandbookNav 两处消费,+2 单测——冒号派生法永远无法在侧边栏露出只在标题后半段的关键词。

### Fixed

- **GSC API 接入引导三层修复**(用户问「模板有没有 GSC API 接入指引」而 AI 回答含糊:内容一直在开发手册第 7 课,但三层引导失灵):① 第 7 课改名×双语「让 AI 替你运营:GSC 数据接入、metrics 与 MCP」/"Run Ops with AI: GSC setup, metrics & MCP",短标题「AI 运营与 GSC 接入」/"AI ops & GSC setup" 露出侧边栏,H2 改「GSC API 接入(5 分钟)+ CF Web Analytics(2 分钟)」露出页内 TOC,slug `ai-ops` 不动互链零影响,contribute-back 双语链接文本同步;② 三处指路——docs/README 找文档决策树新行、deployment.md 数据复盘节链教程(显式区分 GSC 站点验证≠API 接入)、tools/anvil-ops README GSC setup 节反链手册(GitHub 绝对链,npm README 相对链会断);③ `anvil-ops doctor` gsc-config 缺配置 detail 追加教程 URL(`fix` 字段仅 FAIL 渲染,env 门控 `ok:true` 契约不变,测试钉 URL 断言)。
- **手册列表页 stage 分组对「隔断后重现」健壮**:HandbookManualList 的表头判断从「记录最近出现过的 stage 标签」改为对照**紧邻上一课**——同一 stage 隔着一篇无 stage 课文再次出现时,原实现第二段会静默丢失表头(当前 32 课数据 stage 全连续,故线上从未触发,属潜伏缺陷)。纯函数 `manualListRows` 下沉 `src/lib/handbook.ts` 直测(沿用 lib/apply-rewrites 先例),+3 条单测(隔断重现/连续分组/无 stage 扁平)。
- 同批清掉 v2.13.0 断点 xl→lg 改动遗留的 7 处注释漂移(HandbookChapter×3、HandbookNav×3、TableOfContents JSDoc×1)——纯注释,零行为变更。

## [2.13.0] — 2026-09-02

**手册阅读体验优化：左侧目录短标题 + 三栏布局下探到 lg(1024px)。**

### Added

- **左侧手册树改用短标题**:`lib/handbook.ts` 新增 `shortTitle` 纯函数(取首个冒号前的重点段;附录取「 · 」后段;无冒号回退全标题),HandbookNav 桌面树与折叠态统一使用,4 条单测钉住。课程标题正文的完整标题不受影响(列表页/前课后课卡仍是全称)。
- **三栏阅读布局下探 lg(1024px)**:HandbookChapter 网格在 1024-1279px 区间改用窄侧栏三栏(此前该区间右侧「本页目录」退化为文首静态折叠块、随页面滚走);TableOfContents 的 desktopAt 同步 lg——右侧目录在 ≥1024 即为粘性卡且高亮跟随滚动(scrollView spy 原本就有,此前的报告源于断点差 12px)。
- 第 13 课标题微调:「第一篇攻略:…」(短标题「第一篇攻略」比「第一篇」达意)。

## [2.12.0] — 2026-09-02

**手册教学法重构收官：开发手册 7 章→9 课 + 附录三件（学习手册 29 课 + 3 附录 + 开发手册 9 课,两册双语全部重建完毕）。**

### Added

- **开发手册新增三课**:「改完怎么自证」(本地七命令+CI 八门禁+三流水线+安全/性能底线——原内容散在 development.md 与 ci-and-security,手册首次成课);「内容管道」(关键词 CSV→草稿 PR,自 ai-ops 拆出并扩写确定性生成器/门禁前置/三产线分工);「多站管理」(sites.toml 注册表+--all/--site+AI referrals+submit 拒绝 --all,自 ai-ops 拆出并扩写)。
- **学习手册附录三件**:附录 A 作死红线总检查表(内容/AdSense/外链/版权隐私/工程五类,每条附为什么与正确替代);附录 B 疑难排查决策树(六症状:没收录/404/构建红/广告空白/统计没数/排名不涨);附录 C 术语表与命令速查(30+ 术语按主题归拢+20 条命令按场景分组)。

### Changed

- **sync-and-contribute 一拆二**:「同步上游」(三行命令+冲突口诀+版本号承诺)与「贡献回流」(五步贡献+展示墙);ci-and-security 内容并入「改完怎么自证」后移除;ai-ops 重写为纯运营课(多站/管道拆出),dev 手册 order 重排连续 1-9。
- **计数收口**:README/docs README「重构分批上线」表述更新为最终形态(学习手册 6 阶段 29 课+3 附录、开发手册 9 课)。
- 手册 interlink 末课互指(29 课结尾→开发手册 ai-ops 与附录;multi-site 结尾→weekly-ops 与附录)。

## [2.11.0] — 2026-09-02

**手册教学法重构第四批：阶段 4+5「上线收录与变现经营」（学习手册 29 课完整收官）。**

### Added

- **课 20「装好两个计数器」**（新增）：Cloudflare Web Analytics（必装，`PUBLIC_CF_BEACON_TOKEN`）+ Clarity 热力图（选装，BaseLayout 贴脚本——按模板实情：Clarity 无 env 开关）；读数三件套（GSC/CF/Clarity）概念在此建立。
- **课 21「第一周读数」**（新增，自 weekly-ops 拆出）：三面板各认一个数+四条及格线表+「只认面板上的数」复盘纪律。
- **课 23「收款三件事」**（新增，自 enable-ads 拆出并吸收 docs/ads.md 收款节）：W-8BEN 协定税率 30%→10%、PIN 明信片（$10 触发/4 次机会/4 个月期限）、KYC 汉字 vs 电汇拼音细节、电汇+SWIFT、21 日出账与结汇。
- **课 24「接入 GA4」**（新增，自 enable-ads GA4 节独立）：延迟哲学（问题升级再上）+五步接入+同意横幅门控/报表延迟两坑。
- **课 26「复制第二个站」**（slug clone-your-site 承接 templatize-your-site）：template-audit 体检+换皮清单提示词+四步复制流程+wrangler.toml 接管 env 大坑。
- **课 28「选词与把一个词做满」/ 课 29「慢变量：信任与外链」**（旧 seo-traffic 一拆二）：一页一词选词地图+单页自检清单提示词｜信任三慢变量+反 spam 三红线+外链时机哲学（新站期别死磕）+2026 失效清单（FAQ 富结果移除/llms.txt 对 Google 无效）。

### Changed

- **enable-ads 重写**：时机三条件前置，统计节（选型表/CF/GA4 安装）拆往课 20/24，收款节拆往课 23，保留自查+/anvil-adsense-audit/4 变量/收入预期。
- **weekly-ops 重写**：读数细节拆往课 21，保留 refresh-audit+兑换码更新+月度同步+季度体检；「学完之后」改指 clone-your-site。
- 学习手册 order 对齐最终架构（18-29），**29 课全部就位**；seo-traffic/templatize-your-site slug 移除，landing.ts SEO 卡与各章链接改向（顺手修复 batch-1 批量替换在 en/batch-pages 留下的断词链接）。

### 剩余批次

开发手册 7 章→9 课（新增「改完怎么自证」、ai-ops 三拆、sync-and-contribute 一拆二）、附录三件、计数收口。

## [2.10.0] — 2026-09-02

**手册教学法重构第三批：阶段 3「内容生产」（5 课 × 中英）。**

### Added

- **旧「让 AI 帮你写 10 篇攻略」一拆五**：课 13 第一篇（AI 打开文件夹自动加载规范+玩一小时记 20 条笔记+攻略页提示词；意图分类表与 frontmatter/质检/draft 三词讲透）、课 14 兑换码页（全书最粗红线：码只来自亲眼所见；⊕视频素材双红线——口播数值与兑换码视为未验证须 draft 核实转正、他人文案必须完全重写、嵌入原视频为合规做法；draft 转正标准动作）、课 15 排行榜与配图（排行榜提示词+gameVersion 版本戳；⊕素材三合法通道：自截自录/官方 press kit/CC 图库）、课 16 验收流水线（三关：AI 质检/肉眼看页面/回应待补充清单；draft 处置规则；一篇一 commit 存档点）、课 17 首版排期（首版 10-15 篇核心页+每周 10+ 分批补，「到点就走」反完美主义）。
- **原「千万不要做的 7 件事」拆进各课「三个经典错误」**；`requirements/` 两张准备表降为课 13 进阶框；`docs/content-format.md` 媒体密度表引用保留在课 15。

### Changed

- **first-10-pages slug 移除**（first-article 承接），landing.ts 4 处链接与标签同步（「第 4 章/Ch.4」→「课 13/Lesson 13」），课 12 下一课链接改向。
- **学习手册阶段 4-5 旧章顺延至 order 18-24**，现连续 1-24；开发手册不动。

### 剩余批次

阶段 4/5 重构（部署/收录课瘦身+新增计数器课、GA4 独立成课、收款课自 ads.md 吸收、seo-traffic 拆排名与外链两课、五处折叠随课落地）、开发手册 7 章→9 课、附录三件。

## [2.9.0] — 2026-09-02

**手册教学法重构第二批：阶段 2「把站立起来」（4 课 × 中英）+ 开发手册重编号。**

### Added

- **课 10「把站跑起来」/ 课 11「换成你的游戏」**：旧「复制模板,跑起你的站」一拆二——fork/clone/`pnpm dev` 三步先跑通样品站独立成课;apply-template 15 题问答对照表、`--dry-run` 预览、Initialize AnvilWiki「只做收尾清理」警示、favicon/`pnpm gen-assets` 图标支线、亲眼验收清单独立成课;`docs/apply-template.md` 降为进阶参考链接。
- **课 09「装好 6 样工具」按新骨架重写**：⊕补 GitHub 两步验证与恢复码 30 秒（原全手册零覆盖；定位=账号是站点/内容/广告费的保险柜），验收清单加 2FA 项。
- **课 12「主题与门面」自开发手册调入学习手册**（order 12，选修定位：apply-template 已自动换色，本课教「8 行变量为什么一起换」的规矩与首页文案的 JSON 改法）。

### Changed

- **学习手册 order 重排**：阶段 3-5 旧章顺延 13-20，学习手册现为连续 1-20；开发手册移出 theme-and-homepage 后重编号为连续 1-6。
- **launch-your-site slug 移除**，站内引用全部改向 run-your-site / rebrand-your-site：landing.ts 8 处卡片与 devGuide 五步链接（标签「第 3 章/Ch.3」→「课 N/Lesson N」）、install-tools 下一课链接。
- **architecture / categories-and-locales 对主题课的「开发 3」引用**改为「学习手册『主题与门面』一课」；**ai-ops 结尾开发地图**去掉主题步。

### 剩余批次

阶段 3 内容生产、阶段 4 上线收录、阶段 5 变现经营（含 GA4 独立成课、外链课拆分、五处折叠随课落地）、开发手册 7 章→9 课定案、附录三件。

## [2.8.0] — 2026-09-02

**手册教学法重构第一批：学习手册「选品找词」线（阶段 0+1，8 课 × 中英）+ 阶段化架构落地。**

### Added

- **学习手册重构启动**：按教学法六原则（一课一事/例子先于概念/每课新词≤3 放文末/产出即验收/三个经典错误前置/关键词主线地图）拆分，定案 29 课 6 阶段 + 3 附录（spec: `docs/superpowers/specs/2026-09-02-handbook-teaching-redesign.md`）；本批上线阶段 0（01 这门生意怎么赚钱 / 02 全程地图与学法，含「怎么给 AI 布置任务」通用三招）+ 阶段 1 选品找词（03 挖候选 / 04 看懂 Trends / 05 读懂结果页 / 06 意图满足度 / 07 打分拍板 / 08 首日 10 页清单）共 8 课 × 中英，每课统一骨架（场景开场→本课产出→编号步骤→三个经典错误→词卡≤3→产出验收→下一课钩子）。
- **意图满足度独立成课（课 06）**：旧第 1 章「检查方法和实战案例见 docs/sourcing.md」的一句话甩链接，兑现为手册内完整 worked example（虚构示例第一页逐条判定 + 五步检查表）；sourcing.md 渠道精华吸收进课 03，原文降级为「进阶参考」链接。
- **手册 frontmatter 新增可选 `stage` 字段**（学习手册六阶段标签，en/zh 各自本地化）：manual 列表页按阶段分组渲染小标题，章节页徽标旁显示阶段名；无 stage 的章节（开发手册）渲染扁平。编号展示仍由 `order` 驱动。

### Changed

- **旧第 1 章 pick-your-game 拆除**：内容拆入课 03-08，slug 移除，站内引用（landing.ts 卡片链接）同步改为 find-candidates。
- **学习手册 order 重排为最终架构位**（新课 1-8、旧章顺延 9-18，order 在 manual 内唯一由 parity 测试钉住），开发手册本批不动。
- **全部 18 章标题去掉硬编码「第 N 章 / Chapter N / 开发 N / Dev N」**——编号自此由 frontmatter `order` 渲染（列表徽标 / 章节页 Lesson N / 第 N 课），彻底消除改版时的编号漂移；站内标签 Chapter→Lesson（en）、第…章→第…课（zh），计数标签 chapters→lessons/课。
- **章号互链全部改课名引用**（「去第 11 章 · SEO 进阶」→「去 SEO 进阶」、「学习手册第 7 章」→「学习手册『接广告』一课」等十余处 × 中英），「下一章/这一章」措辞统一改「课」。
- **README / docs/README 计数漂移源清除**：去掉「学习手册 11 章 / 开发手册 7 章 / 18 个可复制提示词」等硬编码计数，改结构化表述「6 阶段 29 课、分批上线」。

### 剩余批次（按阶段逐批发版）

阶段 2-5 逐批重建（含 theme-and-homepage 调入学习手册、AI 提示词课、GA4 独立成课、外链课拆分、五处折叠内容随课落地）、开发手册 7 章→9 课（含新增「改完怎么自证」、ai-ops 三拆）、附录三件（作死行为检查表/排查决策树/术语表+命令速查）。

## [2.7.1] — 2026-09-02

**apply-template 重跑安全加固 + 7 天文档漂移修复（全部 Fixed，无新特性）。**

### Fixed

- **apply-template 重跑删 locale 改内容判定（24h 审计 P2 残留边界）**:demo 文件名（en/ja）的 locale 只有在 `site.name` 仍是 demo 站名时才自动删除；上一轮已被 CLI 重写成用户游戏的 locale 文件（翻译成果）重跑时归入警告保留路径，不再被当 demo 残留静默销毁；损坏 JSON / 缺 `site.name` 一律保留（不可判定时不删）。判定下沉 `scripts/lib/apply-rewrites.ts` 纯函数 `isDemoLocaleContent` 直测（契约测试钉 demo en/ja 实文件标记 + 杂散提及不误判），E2E 重跑步骤新增「rebranded ja.json 存活且未被改写」断言；`docs/apply-template.md` 两类表述更新为三类。
- **apply-template site.ts 重写转义加固（24h 审计相邻存量）**:`gameName`/`shortName`/`domain`/`platform`/`developer`/`genre`/`releaseDate`/`officialUrl` 八个此前未转义的字段补单引号+反斜杠转义（此前游戏名含撇号如 "Assassin's …" 会写出语法错误的 site.ts，结尾反斜杠会吃掉闭引号）；`rewriteSiteTs` 纯函数下沉 lib（vitest 直测），site.ts/navigation/routing/ui 四处替换改函数回调，杜绝字符串模式替换把用户输入里的 `$&`/`$'`/`$$` 展开进产物；wrangler `[vars]` 的 domain 补 TOML 转义。
- **文档漂移修复（7 天文档漂移审计两项落地）**:`docs/ads.md` 「申请 AdSense 前的体检」的 demo 审计基线从 v2.5.1 时点同步到 v2.6.0 后状态——9 篇英文文章(仍 <15)、空 `items` 分类已补齐不再是缺口、codes 页改时效性表述(指向 `pnpm refresh-audit`)、机制层 ads.txt 表述从「占位」更正为「就绪行」;`anvil-adsense-audit` 技能「模板已解决的项」表 ads.txt 行对齐就绪注释行现状(过审按文件内注释删 `#` 填 ID 即生效,未过审保持注释才是正确状态)。

## [2.7.0] — 2026-09-02

**视频源工作流批（`anvil-new-article` Step 0，生态技能第三次吸收：7deer_skills）。**

### Added

- **`anvil-new-article` 视频源工作流(Step 0)**:素材是 YouTube 视频时,抓字幕(用户粘贴 / `yt-dlp` / `youtube-transcript-api` 三通道,按依赖从少到多)→ 结构化提取(核心话题→Step 1 判型 / kebab-case slug / title / description / summary 直答 / 5-8 组 `faq:` / 问题式 H2 大纲 / tags 复用词汇表)→ MDX 草稿。两条红线:视频作者口播数值/兑换码一律视为未验证素材,成品必须 `draft: true` 人工核实后转正;他人视频字幕只做事实参考、正文必须完全重写(演绎内容的 DMCA/重复内容风险),嵌入原视频为合规做法;缩略图 maxres→hq 仅作 `gen-covers` 视觉参考。致谢 [kennyzir/7deer_skills](https://github.com/kennyzir/7deer_skills/tree/main/youtube-content-gen)(MIT)youtube-content-gen——管线形状与提取字段设计的参考,已按本模板内容层契约重写(非代码生成);致谢五处同步:技能文内 + README 中英 Credits 段 + docs/README 致谢节 + landing.ts footer en/zh。

### Fixed

- **文档一致性**:PRD 架构树 `.agent/skills/` 技能列表补 v2.5.0 漏更的 `anvil-adsense-audit`(4→5,与 README/docs/README 计数对齐)。

## [2.6.3] — 2026-09-01

**apply-template 重跑安全四连修（2026-09-01 风险审计 P1-P4 落地）。**

### Fixed

- **文档一致性清扫**：`AGENTS.md` 测试套件描述 9→10（v2.6.2 新增 `tests/prompt.test.ts` 后漏更）、`docs/PRD.md` 架构树运维脚本数 12→14（v2.4.0 新增 `gen-assets` / `submit-indexnow` 后漏更）、`docs/apply-template.md` 补记 `--answers answers.json` 非交互模式（v2.4.1 引入，此前未进配置手册）。
- **文档一致性清扫（第二轮）**：三处「内置技能 4 个」计数漏更——v2.5.0 新增 `anvil-adsense-audit` 后，`README.md` 中英两个技能表与 `docs/README.md` 路径 C 仍写 4 个，现更正为 5 个并补该技能条目（`.agent/skills/` 实有 5 个目录）；`docs/development.md` 发版清单第 3 步补记「`[Unreleased]` 指针上移到新版本」——即 [2.6.2] 记录的连续 6 版漏更事故点，原清单只写了「compare 链接加一行」。
- **apply-template 重跑安全四连修（2026-09-01 风险审计落地）**：① **P1 locale 误删**——重跑时未选语言只自动删 demo 自带的（`DEMO_LOCALES = ['en','ja']`），用户自建 locale（上一轮 CLI 或 `pnpm new-locale` 加的）改为响亮警告保留，翻译工作不再被静默销毁（原逻辑无确认门直接 `unlinkSync`）；② **P2 资产整目录删除**——`clearDemoAssets` 废除对 `src/assets/gallery/`、`public/images/articles/` 的整目录 rm -rf（后者正是 content-format.md 让用户放**自己**内文图的目录），三个 demo 图清单（封面/画廊/内文）全部按名删除，`setup.yml` 同步改为 `rm -f` 清单，新静态契约测试钉住两通道清单零漂移；③ **P3 nav 残留**——locale 重写不再把未选 demo 分类的 `nav.<key>` 标签带进 fork（原 `{...prevNav}` 展开会泄漏 `items` 等残留键，且没有任何渲染或门禁能发现），改为只保留本次仍拥有的键，且上一轮用户已改的标签优先于英文占位符（重跑不再重置翻译）；④ **P4 wrangler 正则 CRLF 失配**——`[vars]` 重写兼容 CRLF 工作区（原 `\n` 锚点在 CRLF 文件上静默 `test()` 失败→跳过重写→demo Giscus 值残留），插入块跟随文件自身行尾。配套重构：纯重写函数抽到 `scripts/lib/apply-rewrites.ts` 供 vitest 直测（新增第 11 个测试套件 `tests/apply-template.test.ts`，共 114 tests），E2E 新增重跑断言（ja 删/ko 保留/二次运行幂等完成）。

## [2.6.2] — 2026-08-31

**CLI 输入层修复(用户报障 issue #12)+ demo ja codes 页保鲜(自动审计 issue #11)。**

### Fixed

- **交互式 CLI 丢行——「默认值按回车没反应,输入默认内容才能继续」(issue #12)**:根因是 `readline/promises` 的 `rl.question()` 每次调用挂一个**一次性** `'line'` 监听器,而 readline **不缓存**「没有提问挂起时」到达的行。人在真 TTY 上逐键输入永远不会触发(raw mode 逐键送达、提问总在下一次按键前挂好),但一切**缓冲型 stdin 通道必然触发**:管道、AI agent 终端、多行粘贴、CI——多行在一个数据块里到达,只有第一条被消费,其余被静默丢弃,表现为「按回车没反应」「手输默认值才能过」(空行 vs 内容行的差别只是雪上加霜)。本仓库自己的历史记忆「readline 管道驱动会丢行」(v2.4.1 E2E 为此绕道 `--answers`)正是同一个 bug,当时绕过而未根治。修复:新增 `scripts/lib/prompt.ts`——**`LinePrompt` 常驻 FIFO 行队列**,构造时挂唯一的 `'line'` 监听器,任何时序下零丢行;**EOF 视为裸回车**(返回空串→落到默认值),`printf '' | pnpm apply-template --dry-run` 可全程默认跑完,而 Proceed 门(默认 `false`)在 EOF 时仍安全中止。`apply-template` / `new-post` / `new-locale` 三个交互 CLI 全部迁移;apply-template 顺带收敛为单一 readline 实例(原「Proceed 确认框再开第二个 interface」的并列实例一并消掉)。*仓库自带教训闭环:交互式 CLI 管道驱动丢行,从「用 expect PTY 绕过」变成「修好管道驱动本身」。*
- **CHANGELOG 引用区 `[Unreleased]` 指针停在 v2.4.0**:v2.4.1 起连续 6 个版本漏更(与 v2.2.0 那次同源),本次随发版更新至 v2.6.2 并补 `[2.6.2]` 链接行。

### Added

- **`tests/prompt.test.ts` 7 条**:5 条 `LinePrompt` 行为钉死(单块多行不丢/先到后问不丢/空行交错/EOF 兜底/EOF 后余量)+ 2 条**静态契约**——三个 CLI 脚本禁止再直接调 `rl.question()`、必须走 `lib/prompt`(防止未来回退把 #12 悄悄带回来;LinePrompt 单测本身抓不住接线回退)。

### Changed

- **demo ja codes 页保鲜(issue #11 自动审计 P0)**:v2.6.0 把 en codes 页扩写并标 `lastModified: 2026-08-31` 时,ja 页停在 2026-08-23 没同步——次日自动审计单边红(「8d unverified」)。本次把 ja 页补到 en 的完整结构(兑换步骤+排障三例/奖励解读表+三条实读/代码来源三模式/花法优先级,内链全部 `/ja/` 前缀),`lastModified` → 2026-08-31,`pnpm refresh-audit` 回到 **0 items**。*教训:双语言 demo 的内容批必须两语言同步动 `lastModified`,否则保鲜审计必然单边红。*

### 验证

- 八门禁全绿(lint / typecheck / **test 104**(97 + LinePrompt 5 + 静态契约 2,suites 10)/ check-config / check-content / check-i18n `--strict-ui`(UI 134/134)/ build / check-links),另有 `pnpm refresh-audit` 0 items、`pnpm test:e2e` 真实模式绿。#12 修复经三通道验证:管道 17 行逐值落位、17 个空行(纯回车)全程默认跑完、expect PTY 交互回归。

## [2.6.1] — 2026-08-31

**Fork 路径加固批:回答「demo 能过,fork 用户能不能过」——用 CLI 真实模式完整模拟一次 fork(export→apply→build→产物体检),抓出并修掉五个开箱陷阱。全部由新增的 E2E 断言钉死防回归。**

### Fixed

- **联系页零联系方式**(信任页硬伤):CLI 只写 `social.official`,而联系页 Community 列表只渲染 discord/reddit/youtube——fork 用户第一天拿到的是**一个空列表**+正文写着 "reach out on Discord"(页面上没有 Discord 链接)。修复:`official` 渠道永远渲染;新增可选 `site.contactEmail`(site.ts 接口+demo 值+CLI 写出模板三处同步)渲染 mailto——不开任何社交渠道的用户填邮箱即可;硬编码 "reach out on Discord" 改为指向列表内渠道;"community-run wiki" 改 "fan-made wiki"。
- **CLI 模板残留虚假承诺**:site description 默认值 "Updated by the community."、codes 首页徽章 "Updated daily"、hero 描述 "tested daily"——fork 用户第一天的站就挂着兑现不了的日更/社区招牌(与 v2.6.0 demo 端修正同源,当时漏了 CLI 写出模板这层)。全部改诚实口径。
- **空 nav → fork 第一次 check-config 就红**:`rewriteLocaleJson` 原设计清空 nav/overview 让用户自己填,后果是 SiteHeader 渲染裸 key、**八门禁之一的 check-config 开箱七项全红**。改为按所选栏目自动填充 `nav.<key>` 标签 + `overview.<key>` 条目(英文默认值+固定键恢复,titleCase 与脚手架一致);用户要做的只剩翻译。
- **demo 语言文件残留**:选 `en,zh` 后 demo 的 `ja.json`(完整 Anvil Quest 翻译)原样留在 fork——身份泄漏,且 check-config 报「locale 文件存在但不在 routing.ts」。清理规范里「空语言 JSON 是无害孤儿」的说法**两处皆错**,已推翻:CLI 现在直接删除未选语言的 locale 文件。
- **wrangler.toml [vars] 重写锚点错位**:`/\[vars\]/` 匹配到第 7 行注释里的字样,替换块插进注释、真正的 demo Giscus 段原样留存(重复 [vars] 表+demo 身份泄漏+评论指向官方 Discussions);修复锚定行首。顺带修掉两个 JS 正则陷阱(`\Z` 在 JS 是字面量 Z 导致整段匹配静默失败;`m` 标志下 `$` 是行尾)——教训沉淀在代码注释里。demo 头部 FORKER 警示块重写后一并移除(内容已失真)。
- **DEMO_COVERS 清单漏 v2.6.0 新增 4 张封面**(按名删除清单未随内容批同步,fork 会残留 demo 封面);`setup.yml` rm 清单同步——两通道清单必须一致的铁律。

### Added

- **E2E 五条新断言 + check-config 步骤**:`nav/overview` 自动填充(en+zh 双语)、site description 无虚假承诺、wrangler 单 [vars] 段、零 demo Giscus 值、警示块已移除;`pnpm check-config` 在 fork 产物上必须绿——「fork 第一次 CI 就是绿的」从口号变成契约。

### 验证

- 完整 fork 模拟两轮(修复前后各一):修复前 check-config ❌ 7 项 + template-audit ❌ 9/11;修复后 **check-config ✅ 0 问题 + template-audit ✅ 11/11** + E2E 全断言绿。八门禁全绿(lint/typecheck/test 97/check-config/check-content/check-i18n/build/check-links)。

## [2.6.0] — 2026-08-31

**Demo 内容整备批:依据 seo.web.cafe AdSense 预检报告核查整改——9 篇 wiki 文章全部达到 800-1500 词深度(新增 4 篇含 items 分类),页脚补齐 Contact 信任页入口,ads.txt 内置就绪授权行,不实「社区每日更新」文案改诚实。⚠️ 面向 fork 用户的两处行为说明:页脚新增 Contact 链接(fork 受益)、footer UI 键 +1(en/ja 已同步)。**

### Added

- **4 篇全新成型内容页(800-1200 词,均带 gen-covers 封面 + 作者署名)**:`items/forging-materials-guide`(全材料出处/刷新时间/周常 farm 路线——**空 `items` 分类就此补齐**,v2.4.0 的 noindex 兜底不再是常态)、`items/emberforged-armor-set`(五件套造价/套装加成数值/与混搭装对比)、`bosses/frostbound-monarch`(Act 3 门槛 Boss:暴风雪叠层/罗盘火盆机动/Shatter 破甲机制,与 Stormcaller 构成元素镜像——火武器自此有实战归宿)、`guides/forging-guide`(锻造五阶/附魔重骰期望 11 次出满值/分解返还 60% 宝石的套利数学)。
- **5 篇既有文章扩写到 800-1284 词**(原 170-665 全部不达标):codes 页补兑换排障/奖励价值分析/码源规律/过期码保留策略;Emberfang 补战前清单/备选配装/FAQ 手风琴/刷本经济;Stormcaller 补逐分钟时间轴/双打路线;beginner guide 补设置优化/金币经济/FAQ;武器 tier list 补测试方法论/元素覆盖表/每把武器的升级路径。全部配结构化 H2/H3 + 表格 + FAQ 手风琴 + ≥3 站内互链(内容簇)。

### Fixed

- **页脚信任页缺口**(预检 ADS-UX-05):`SiteFooter` legalLinks 缺 `contact`——联系页自 v1.x 就存在且在 sitemap 里,页脚却无入口;补上并新增 `footer.contact` UI 键(en/ja)。
- **ads.txt 注释升级为就绪行**(预检 ADS-TXT-01/PUB-09):原注释只说「替换你的 ID」,现在直接内置 `# google.com, pub-XXXXXXXXXXXXXXXX, DIRECT, f08c47fec0942fa0` 标准行——过审后删一个 `#` 填 16 位 ID 即生效;注释同时写明「未过审保持注释态才是正确的」(占位 pub-ID 是无效数据行)。
- **「Updated daily by the community」不实文案**(预检 ADS-PUB-05 证据之一):en/ja 两处站点描述改为「逐篇标注最后验证日期」的诚实口径——demo 无社区,虚称社区更新恰是审核员一票否定的身份失真。

### Demo AdSense 预检整改对照(seo.web.cafe 报告 → 本批动作)

| 预检发现 | 核查结论 | 本批动作 |
| --- | --- | --- |
| ADS-CONTENT-01/02/03 薄内容(Blocker) | ✅ 属实:5 篇文章 170-665 词 | 9 篇全部 800-1284 词 + 4 篇新页,零薄页 |
| ADS-PUB-05/UX-02 身份漂移(Blocker/High) | ⚠️ demo 特有:landing/手册/页头模板入口 fork 时整体移除(apply-template 删除清单),fork 站无此问题 | 虚假 community 文案已修;demo 本体不建议申请 AdSense(展示站) |
| ADS-TXT-01/PUB-09 ads.txt 无 Google 行(Blocker/High) | ⚠️ 设计使然:过审前不可能有 pub-ID | 就绪行内置,过审后一行启用 |
| ADS-UX-05 缺 Contact 页脚链接(Medium) | ✅ 属实:页有链无 | 已修 |
| ADS-CONTENT-08 门页风险(Medium) | ✗ 不成立:列表页链接的全是实文页,内容批次后每个 URL 有正文;首页标题为栏目枚举非堆砌 | 内容深化间接缓解 |
| ADS-PRIV-04 无 CMP | ⚠️ 误测:CookieConsent 存在,`gaId \|\| adsenseClient` 配置即渲染并门控广告加载;demo 未配 env 故工具不可见 | 无需修改 |

**八门禁全绿**(lint / typecheck / test 97 / check-config / check-content / check-i18n --strict-ui 134/134 含新 contact 键 / build / check-links,sitemap 101→120 URL)。

## [2.5.1] — 2026-08-31

**AdSense 审计实证批:按 `/anvil-adsense-audit` 技能对 demo 站(anvilwiki.pages.dev)跑了一次 22 项全项体检——裁决 Not ready(demo),但全部缺口都在内容经营侧(篇数/时效/空分类/免费域名),模板机制层零 Fail;据此实证修正技能两处判定基准,并把清单落成 docs/ads.md 速查规范。**

### Fixed

- **技能判定基准两处按实证原地修正**(「结论被推翻就在原地改」):① AD-17「隐私政策是否提到广告 cookie」原写为"模板只保证有页面、内容是 fork 用户责任、Fail 重灾区"——实证 `LegalContent.astro` **正文内置**了 Google AdSense 广告 cookie 披露段(法律五页是代码层组件而非空壳路由,fork 用户不改代码就不会丢),线上 `/privacy-policy/` 渲染确认;改为模板已解决项,默认 Pass,仅当改写过 LegalContent.astro 才复查。② 「模板已解决」表同步补披露段证据位置;AD-08 空分类判定维持(v2.4.0 noindex 兜底在,但申请期导航挂空分类仍是未完成信号)。

### Added

- **docs/ads.md 新节「申请 AdSense 前的体检:22 项 AD-\* 清单」**:六组速查表(资格/内容/技术/体验/隐私/时机 + 各组高频 Fail 项),canonical 清单归 `/anvil-adsense-audit` 技能维护;附 **demo 站审计基线实例**(机制层全 Pass,Not ready 仅因 5 篇英文文章 <15、codes 页 8 天未更新、`items` 空分类、pages.dev 域名——四项正是 fork 用户申请前自己要补的内容经营功课),让 fork 用户有对照样例。

### Audit record(2026-08-31,demo 站)

- **证据**:`refresh-audit` P0×2(codes 页 en/ja 均 8 天未更新);en 已发文 5 篇(bosses 2/codes 1/guides 2)、ja 2 篇;navigation 含 `items` 分类但 `src/content/wiki/*/items/` 目录不存在(列表页 noindex+sitemap 缺席验证:dist sitemap 101 URL 中 items 出现 0 次);`wrangler.toml` AdSense 变量全部注释(申请期零广告)、`affiliates.ts` 默认空;playwright 线上抽查 `/privacy-policy/`(含 AdSense 披露)、`/bosses/emberfang/`、`/sitemap-index.xml` 均 200。
- **裁决**:**Not ready**(demo 作为申请主体);Blocker×2(AD-01 免费子域 / AD-03 篇数 5<15)、High×2(AD-06 codes 时效 / AD-08 空分类),其余 18 项 Pass/N-A——**模板机制层没有需要修的 Blocker**,缺口全部属于 fork 用户的内容经营功课(已由 game-selection.md 与学习手册第 4 章覆盖方法论)。

## [2.5.0] — 2026-08-31

**生态技能吸收批:向两个开源技能项目致谢并吸收其方法论——新增 AdSense 申请前体检技能(灵感致谢 yantoumu/adsense-site-auditor-skill,清单为模板特化重写),选品文档引入机会判决框架(参考 yan-labs/yan-skills 的 game-opportunity,MIT),外链章补验证纪律。零代码行为变更(仅 landing footer 渲染致谢行,该层 fork 时整体移除)。**

### Added

- **`/anvil-adsense-audit` 技能**(`.agent/skills/`,随模板分发给 fork 用户):按 Google 官方政策(计划政策/发布商政策)对站点做 AdSense 申请前逐项体检——22 项 AD-\* 清单四态判定(Pass/Fail/Unknown/N/A)+ Blocker/High/Medium 分级 + 完整性门(收尾数项,少一行即未完成)+ Blocker 未清零不许建议提交。AnvilWiki 特化:模板已解决项(ads.txt 占位/法律页路由/env 门控零广告/noindex 空分类)预填证据直接核对,审计火力集中在 fork 用户侧(内容原创度/隐私页广告 cookie 声明/过期码/空分类);主动提示模板已知缺口(自带无 robots.txt,用户自加时不得挡 `Mediapartners-Google`)。审计框架受 [yantoumu/adsense-site-auditor-skill](https://github.com/yantoumu/adsense-site-auditor-skill) 启发(该仓库无 LICENSE,未复制其文本,清单自 Google 公开文档重写),文末致谢。
- **选品判决框架**([docs/sourcing.md](docs/sourcing.md) 第四节,并从 [game-selection.md](docs/game-selection.md) 第 3 层互链):搜索需求轨七项打分参考表(量/KD/SERP 弱位/趋势/意图/供给/交叉)+ KD 分档动作表(<20 直进 / 20-39 新站主战场 / 40-49 深查触发线 / ≥50 不做主攻)+ 早期爆发轨(新游无搜索量时看传播信号)+ 两条防自欺判据(**平台内流量 ≠ 独立需求;未测 ≠ 零**)+ 新词第 3/7/14/28 天复查节奏(决策管理表加「下次复查日」列,候选池不再堵死)。框架参考 [yan-labs/yan-skills](https://github.com/yan-labs/yan-skills) 的 game-opportunity 技能(MIT,有裁剪改写),节末致谢。
- **外链验证纪律**([docs/seo.md](docs/seo.md) 外链章新节「怎么验证外链真的生效」):已提交 ≠ 已公开 ≠ 已收录三态台账 + 公开页两暗坑(跳转计数链/`rel` 属性核对)+ 现实校准(743 条社区清单实测仅 5.5% 可直接提交、两成死站)+ 推荐 yan-skills `backlink` 机读提交入口库(MIT,持续实测回写)作为最新数据源。
- **手册证据落盘纪律**(中英同步,零 tldr 改动):第 7 章 enable-ads「懒人通道」小节接 `/anvil-adsense-audit`(口头「应该没问题」不算过,有 Blocker 别交申请——被拒记录跟着账户走);第 8 章 weekly-ops「复盘纪律:只认面板上的数」(结论要有出处/动作不是成果/旧结论被推翻当场改口)。
- **致谢三处**(中英同步):README 中英两区「致谢 / Credits」段;官网落地页 footer(en/zh)新增致谢行(`landing.ts` footer 接口加 `creditsLabel`+`credits` 字段,`LandingLayout.astro` 渲染——fork 时 landing 层整体移除,fork 站不受影响);docs/README.md 新增「致谢」节。

## [2.4.1] — 2026-08-31

**CLI 真实模式 E2E 加固批:合并首个外部代码贡献(PR #10),并全仓同类排查清掉 apply-template 的真实模式 bug 全家——它们全部只在非 dry-run 模式触发,而测试套件对该 CLI 零覆盖、demo 仓永远不跑它,故八个门禁全军漏过。**

### Added

- **`apply-template --answers answers.json` 非交互模式 + CI E2E job**:CLI 的 bug 全部只在真实(非 dry-run)模式触发,而测试套件对该 CLI 零覆盖、demo 仓永远不跑它——三个真实模式 bug 因此全部漏过八道门禁(PR #10 ENOENT、home 模板 schema 漂移、authors 虚报)。新增 `pnpm test:e2e`(scripts/e2e-apply-template.mjs):`git archive HEAD` 导出模板到临时目录 → 真实模式跑 CLI(--answers 驱动,与交互走同一 ask/askBool 路径)→ 断言输出形态(landing 删净/meta/CTA 字段类型)→ **对产物跑完整 build**(fork 用户的第一闪构建必须成功);CI 新增 `e2e-template` job 跑它,workflows.test.ts 钉契约防删。

### Fixed

- **`apply-template` 真实模式删 landing 目录 ENOENT 崩溃**(社区 PR #10, oyjq0000):`removeLandingPage()` 先 `rmSync` 删目录再 `readdirSync` 同路径数条目,非 dry-run 必抛 ENOENT 中断初始化(dry-run 不触发、测试套件零覆盖该 CLI,故自 v1.12 存活);改为先计数后删除,dry-run 行为与计数不变。
- **`apply-template` home 模板 schema 漂移——fork 首次 build 必崩**(全仓同类排查发现,同属「仅真实模式触发」的 CI 盲区):CLI 写出的 `home.meta` 仅 `{watermark}`(无 title/description),`HomePage` 将 undefined title 传入 BaseLayout 的 `title.includes()` 崩溃;`hero.ctaPrimary/ctaSecondary`、`closingCta.primary/secondary` 写成 `{label,href}` 对象而组件按字符串渲染。模板全量对齐 demo `en.json` 形态(meta 补 title/description、四处 CTA 改字符串、`start.cards` 补 `number`、popular 标签首字母大写、移除无消费者的 watermark);`HomePage.astro` meta 改逐字段兜底(`home.meta?.title ?? site.name`),单一坏字段不再炸构建。新增 E2E 验证:codes/guides 双预设真实模式(expect 驱动)跑通 + 产物 build 全绿。
- **`apply-template` authors.ts demo 清理虚报成功**:demo 作者正则不匹配时也打印 ✅,改为仅在确实移除时输出。

## [2.4.0] — 2026-08-29

**三站踩坑复盘加固批:依据《Aniimo / No Man's Sky / Steal An Egg 三站生产事故复盘》(48 类问题)对照模板全量审计,落地 16 项缺口修复。⚠️ 含一个行为变更(trailingSlash `never`→`always`),fork 站合并本批后需全站内链跟随翻转(check-content 新规则会拦)。**

### Changed

- **尾斜杠策略全站翻转为 `trailingSlash: 'always'`**(复盘 #8,三站共识终态):Cloudflare Pages 以 `/path/` 提供目录式构建,旧 `never` 下 canonical/sitemap/内链全部多一跳 308、自述权重信号打偏。同步翻转全部触点:`src/lib/url.ts` localizePath(全站 path 构造唯一龙头,root 特判反转);astro.config sitemap filter/serialize 统一 strip 归一化(lastmod/noindex/hreflang 查找键为无斜杠形态)+ alternates 输出带斜杠;Pagefind 搜索结果 processResult 从「剥斜杠」反转为「保斜杠」并删除子结果点击拦截器;SiteHeader 导航高亮 `startsWith(path + '/')` 归一化(斜杠态下拼出 `//` 会静默杀死子页高亮);`handbook.ts` handbookPath、llms.txt、BaseLayout privacyHref、LegalContent、SiteHeader `/landing` 链接、`landing.ts` 46 处硬编码内链(en+zh)全部补斜杠;demo 文章内链迁移 + 各篇补足 ≥3 条内链;`_redirects` 反向重定向明确禁用(模板期曾无限循环)。
- **空分类/空语言列表页 noindex + 移出 sitemap**(复盘 #13):ListPage 空态自动 `noindex`(LocaleLayout 既有通路);astro.config 新增 categoryCoverage(fs 扫描),(分类×语言)零文章的列表路径进 noindexPaths;列表页 hreflang alternates 从「无条件全语言」改为按真实 MDX 覆盖,页面级(sitemap 同源 `localesForCategory()`)与 sitemap 级一致——Google 会丢弃冲突的 hreflang 簇,两侧必须同真相。配套硬规范「新建分类必须先有文章再进 navigation.ts」写入 content-format.md 与 AGENTS.md。
- **文章级 FAQ frontmatter 字段**(复盘 #12):可选 `faq: [{question, answer}]`,渲染为可见 `<details>` 区块(原生零 JS)并与 codes FAQ 合并为**单个** FAQPage JSON-LD(一页一个;markup 必须可见,符合 Google 富结果政策);新增 `shared.faqTitle` i18n 键(en/ja)。
- **智能标题后缀**(复盘 #11):`pageTitle()` 三分支——title 已含游戏名(`site.game.name`)不加后缀、>50 字符用短后缀 `site.shortName`(关键词留在 SERP ~60 字符窗口内)、否则全名;BaseLayout 后缀守卫同步检查全部三个身份名,杜绝双重拼接。NMS 实测旧写法 76-86 字符 title 被后缀挤出展示窗。
- **相关文章三层兜底**(复盘 #15/#44):tags 交集 → 同分类补足 → 全站最新(仅在零匹配时,无关文章的「相关」比没有更糟);选择逻辑下沉 `lib/content-utils.ts` 纯函数(vitest 可测),Aniimo 曾 54/56 篇因 tags 单层匹配零关联。
- **Adsterra 教程改写为 iframe 隔离模式**(复盘 #33/34/36):docs/ads.md「脚本粘哪里」整节重写——每广告位独立 `public/ads/*.html`(防 `window.atOptions` 全局串号)+ iframe `sandbox="allow-scripts allow-same-origin allow-popups allow-forms"`(缺 allow-same-origin 素材空白;**绝不加 allow-top-navigation**,防移动端创意劫持整页跳转);新增「怎么验证广告真的在展示」(只信手机 4G 实测 + 后台 Impressions;无头浏览器 403 是反自动化检测非故障)。
- **twitter:card 非文章页 `summary`→无条件 `summary_large_image`**(复盘 #10):全站 og:image 均 ≥1200 宽(hero 1200×630 / 封面 1200×675),全局大卡分享不再被压成小条。
- **footer 版权行与免责声明分开渲染**(复盘 #44 同款短路):`copyrightText ?? legalNotice` 改为两行各渲各的——apply-template 重写 copyrightText 后 fork 站不再丢失免责声明;footer 补 `/recent` 与 `/tags` 入口(复用 `shared.recentTitle`/`allTags` 现成键,零新增 i18n;两页此前为零内链孤儿页)。

### Added

- **`pnpm submit-indexnow`**(复盘 #16/Q15):读 `dist/sitemap-index.xml` 递归展开全部 URL,按 10,000/批 POST `api.indexnow.org`;密钥自动检测/生成(`public/<key>.txt`,hex 文件名=内容,IndexNow 协议密钥本就公开);首次运行生成密钥后提示「提交+部署再重跑」;`--dry-run` 零副作用。手册第 6 章双语新增「第 4 步:用 IndexNow 把全站网址推一遍」。
- **`pnpm gen-assets`**(复盘 #26):按 globals.css 实时品牌色生成 favicon 全套(favicon.svg + 16/32/180/192/512 PNG,satori+Resvg,CJK 首字母经 Noto 子集)+ hero.webp(1200×630 品牌渐变+站名,sharp 转 webp)+ manifest theme_color 同步——**写入现有文件名,零引用改动**;hash 缓存放 node_modules/.cache(不进 git 不进部署产物);favicon.ico 因 sharp 不支持 ICO 有意保留不引用(BaseLayout 改指 svg+png)。fork「demo 铁砧图标上线」事故从根上关闭。
- **check-content 新规则 5/6**:非默认语言正文内链必须带语言前缀(`error` 级——ja 正文裸 `/guides/x/` 静默跳英文页,Aniimo 177 处事故);正文站内链接 <3 条出 `warning`。
- **deployment.md 三块防事故内容**(复盘 #1/#45/#4):「一个站只允许一个部署源」🚨 警告(NMS 双仓库互相覆盖生产事故)、「先绑域名→改 SITE_URL→再部署」顺序铁律、Crawler Hints + IndexNow 上线日推送;content-format.md 新增关键词密度指引(游戏名 1-3%,模板默认标题堆到 5-6% 属堆砌)+ ≥3 内链规则。
- **.gitignore 密钥模式**(复盘安全守则):`*-secret.json`/`*.pem`/`*.key`/`seo-reports/`,建站期即生效而非出事再补。
- **手册第 6 章双语新增 GSC「网页索引」四状态灯速查**(已编入/已发现-未编入/已抓取-未编入/已排除)。

### Fixed

- **rss.xml.ts / check-links.ts / SearchButton 等处陈述 `trailingSlash:'never'` 的注释全部随翻转更新**(否则误导后续维护);skills(anvil-new-article / anvil-batch-articles)内链写作规则口径同步反转;AGENTS.md authoring 硬规则新增「Body link rules」条目、命令清单登记两个新脚本、分类约束补「先有文章再进导航」。
- **复盘认定不动的项**:StickyBanner 桌面端 sticky 设计保留(复盘 #37 针对的是 Adsterra 320×50 移动条桌面误显;本模板为 728×90 桌面 leaderboard + dismiss + CLS 预留 + 移动端明确排除,场景不同源)。

## [2.3.1] — 2026-08-27

**紧急修复批:根除 `tailwind.config.mjs` 在 ESM 文件内误用 CommonJS `require()` 的开箱即炸地雷。单文件级修复,fork 常规 merge 即得。**

### Fixed

- **`tailwind.config.mjs` 插件行改纯 ESM 写法**:第 76 行 `plugins: [require('@tailwindcss/typography')]`(CommonJS `require()` 出现在 `.mjs` 纯 ESM 文件里,自 v0.1.0 就存在)改为顶部 `import typography from '@tailwindcss/typography'` + `plugins: [typography]`。根因链(Windows fork 用户下载 ZIP 后 `pnpm dev` 报障实证):Tailwind 3.4 配置加载器先试原生 `require(config)`、同步抛错才回退 jiti(jiti 会给模块注入 `require`,缺陷因此被长期掩盖);但在部分 Node 构建(require(esm) 路径)上,被原生 require 的 ESM 模块内部抛出的 ReferenceError 以异步 unhandledRejection 上报而非同步 throw——catch 接不住,dev server 启动一切正常、浏览器首次请求页面触发 CSS 处理时炸出 `Unhandled rejection: require is not defined`(Astro 错误 overlay)。本机(Node 22.23)最小复现为同步抛出被 catch 救回,与用户环境的行为分岔即解释了「为什么我们一直没炸」。修复后两条加载路径(jiti / require-esm)均干净求值;经双路径最小复现脚本 + `pnpm build` + typecheck(0 错)+ lint + test(9 套件 89 用例)+ dev 冒烟(首页 HTTP 200、无 rejection 日志)全绿验证;全仓扫描确认无其他 `.mjs` 含 `require()`,文档无旧写法引用。

## [2.3.0] — 2026-08-26

**新手动线优化批:README 按零基础标准重构、落地页转化动线修复(Fork 直达 + 站内链接)、仓库文档漂移清理。含少量代码变更(landing 文案层 + HandbookHub),fork 常规 merge 即得。**

### Changed

- **README.md 全面重构(新手动线三硬伤修复)**:快速开始新增 pnpm 一行安装前置(此前新手第一条命令就 `command not found`)、补上缺失的「push 回你的 fork」步骤(此前第 3 步改完直接跳 Cloudflare,连到的仍是 demo 远端)、新增零终端路径旁路(fork → Actions → Initialize AnvilWiki → Run workflow——专为不会编程人群设计的通道此前从未在 README 出现);wrangler.toml 技术警告从第一屏下沉到部署步骤提示框(SITE_URL 已由 apply-template 写入 `[vars]`、dashboard 同名变量被忽略的因果首次讲清);特性区长句压缩为每条 ≤2 行 + 细节链接化(content-pipeline/multi-site/ads);文档导航 11 行表收敛为 4 入口(站内文档中心 / docs/README.md 全索引 / requirements/ / PRD),消除与 docs/README.md 的双头漂移;英文区新增快速链接表与中文区逐节对齐(此前英文文档导航比中文少 4 项,恰好漏掉 v2.1/v2.2 的变现/挖词文档);新增语言切换锚点、首屏 demo 截图(此前零截图)、中文区 License 行、尾部 Contributing & Changelog 入口(两文件一直存在但零链接)。
- **落地页转化批(中英同步)**:hero 与 FinalCta 主 CTA 改为直达 `github.com/PNGTRID/AnvilWiki/fork`(此前整页无 Fork 按钮、主 CTA 只是页内锚点,核心转化动作被降级);docsEntry SEO 卡与 DevGuide 五步链接全部从出站 GitHub 改为站内手册对应章(第 3/4/5/8 章,不再把访客半途送离官网);landing.ts 写死的 6 处手册章数移除(Hub 卡片本就动态计算,永不漂移)、「stars 仍是两位数」时效措辞中性化(星数破百即成不实陈述);公告条压缩到一行;hero 副标题双语压缩(hero 截图链接复用 tertiaryCta,故 tertiary 保持指向 Demo)。
- **手册小修**:`templatize-your-site` 与 `sync-and-contribute` 两章「下一步」补 markdown 链接(zh/en,此前为纯文本);HandbookHub 文档中心新增「完全零基础?从学习手册第 1 章开始」start-here 胶囊(landing.ts 接口 + en/zh 数据 + 组件三处联动,新增 `beginnerHint` 字段)。

### Fixed

- **仓库文档漂移清理(专家团三线审计产出)**:`Comments.astro` 头注释指向已不存在的 v1.4 spec 改指 `docs/comments.md`;PRD §15.2 文档策略表 7→20 项补齐(v2.1/v2.2 新文档全部入表);`docs/roadmap.md` 版本头 v2.0.1→当前版;`docs/ROADMAP-v1.5-v1.6.md` 归档至 `docs/superpowers/`(docs/README.md + PRD 两处引用同步);AGENTS.md Status 头「v2.0.0 released」开头漂移修正为标明当前最新版;`landing.astro` 头注释节序编号修复(两个 6)。
- **README 徽章与按钮修正**:删除指向上游仓库的 Deploy to Cloudflare 按钮(未 fork 的新手点它会部署官方 demo 且走 Workers 流程,与快速开始的 Pages Connect 路径无任何说明地并存);Docs 徽章从中文文档中心改链英文站(国际访客不再落地中文页);`#5-分钟快速开始` 锚点保留,deployment.md 反链不受重构影响。
- **CHANGELOG 引用区补漏**:`[Unreleased]` compare 行停在 v2.1.1(v2.2.0 发版时漏更),补 `[2.2.0]` 行并随本次更新至 v2.3.0。

## [2.2.0] — 2026-08-26

**变现 + 外链实操文档批:广告链路三教程(AdSense 收款 / Adsterra 接入 / 平台全景含游戏垂直四家)+ 外链九渠道操作层。零代码变更,fork 常规 merge 即得。**

### Added

- **`docs/ads.md` 新增「AdSense:让钱真正进你的银行卡」完整教程**:三道验证逐个拆开——W-8BEN 税务表(个人 + 国家选中国 + 勾「申请税收协定优惠」Royalties 条款 = 协定税率 10%,不交默认预扣 30%)、地址 PIN 明信片($10 触发、平信 2-4 周、4 次寄送机会、生成后 4 个月未验证暂停广告展示、4 次用尽走人工验证)、KYC 身份验证(姓名用汉字而银行收款人用拼音,两处不一致是正常的);电汇绑卡(收款人拼音 + SWIFT 码 + 普通储蓄卡即可 + 开自动付款);出账节奏($100 起付、每月 21 日打款、1-3 工作日到账、当月 20 日截点);到账后手机银行结汇。动机:最亏的翻车剧本是攒到 $100 才发现 PIN 没验证、付款挂起。
- **`docs/ads.md` 新增「Adsterra 接入:从注册到广告上线」教程**:注册加站 5 步(分钟级自动审核、零流量门槛、三种被拒原因:违法成人/误导/采集拼凑)+ 五种广告格式取舍表(Banner 首选 / Direct Link 零成本灵活 / In-Page Push 可选补充 / Social Bar 流量大了再试 / Popunder 禁用)+ **与 AdSense 共存红线**(Google 广告投放位置政策:挂 AdSense 的站不允许触发 popunder——哪怕弹出的页面里没有 Google 广告也算违规;共存只开 Banner / Direct Link / In-Page Push,别做成 AdSense 同款样式,全页广告总数 ≤4-5)+ 脚本粘贴位置(全站格式粘 `BaseLayout.astro` `<head>` 同 Clarity 一位一法、Banner 进 `ArticlePage.astro` 指定槽位、模板 3 个 AdSense 位零改动互不干扰)。
- **`docs/ads.md` 新增「广告平台全景:起步/进阶/成熟三档」**:七平台阶梯表用 2026-08 调研快照——起步主力 AdSense、备胎 Adsterra + PropellerAds/HilltopAds(约 $20-100 起付按方式);进阶 Journey by Mediavine(2026 年起门槛降到 1,000 sessions/月 + GA4 + 原创内容,发布商约七成分成)、Monumetric Propel(10,000 pageviews + 一次性 $99 安装费 + NET-60,小站先算账);成熟 Mediavine 主产品(改年广告收入 $5,000+ 门槛,取消 5 万 sessions)、Raptive(25,000 pageviews,原 10 万)+ 管理型平台申请制四步(先装 GA4 → 如实填 → 按邮件指引接入 → 切换=换主力不是叠加)+ 三条铁律(同一时期主力只挂一家/门槛起付数字会变申请前核对官方页/Ezoic 接管 DNS 与 Cloudflare Pages 架构冲突明确不推荐 + Media.net 偏美英加金融流量不匹配)。
- **Adsterra 收款节起付信息对齐官方 2026 口径**:USDT(TRC-20)$100、Paxum $5、PayPal $25、本地货币 $25、wire 默认 $1000 + 手续费、**前两笔付款所有方式放宽到 $20**;两条主路线(USDT/OKX 与 Payoneer)流程不变。
- **学习手册第 7 章双语新增「第三步:通过审核后,先把收款三件事办了」**(zh/en):W-8BEN/PIN/电汇三件事操作级概要 + 出账节奏,指向 ads.md 逐步细节;tldr「两步走」改「三步走」(zh 168 / en 354 字符,均低于 480 上限);「卡住了怎么办」补「PIN 明信片一直没到」(4 次寄送机会 + 官方人工验证通道);「先说时机」节的 ads.md 引用描述随新范围更新(时机/收款/Adsterra 接入/平台全景)。
- **全仓描述一致性同步**:docs/README.md 三处(文档索引表 / 路径 A 学习路线 / 问题路由图)+ README.md 文档导航一处,ads.md 描述统一为「广告时机 + AdSense 收款 + Adsterra 接入 + 平台全景三档」。
- **`docs/ads.md` 平台全景节补「游戏垂直网络」层**(全网调研批):全景表从 7 家扩到 11 家,全部平台名挂官网直链(AdSense/Adsterra/PropellerAds/HilltopAds/Journey=journeymv.com/Monumetric/Raptive/Mediavine + 新增 4 家)——新增 **NitroPay**(Overwolf 旗下,100k PV 门槛可人工批、发布商 80% 分成、NET-7 全行业最快档,官方定位原话 "niche gaming wikis")进阶·游戏垂直档,新增 **Venatus**(约 150 万 PV + 20% Tier-1,客户 Rovio/EA/OP.GG——游戏工具站同画像)、**Playwire**(约 100 万 PV + 英语流量,案例 Raider.IO)、**PubNation**(Mediavine 旗下游戏/体育/科技排他线,游戏站申请 Mediavine 会被主动转介至此)成熟·游戏垂直档;新增「游戏垂直网络:你这类站的隐藏加分项」小节(游戏受众 CPM 天生偏低的定价逻辑 + NitroPay RPM 下滑社区报告的"先并行测试再切换"实操 + Snigel/Freestar 同量级小注 + AdInPlay 偏页游门户不进表)+「游戏 wiki 站的分阶段路线」五档表(0-1k/1k-10k/10k-100k/100k-100 万/100 万+,含 RPM 锚点:突破靠 Tier-1 占比与竞价密度,不是多挂几家);「进阶/成熟档怎么接」扩为含全部垂直网络的申请制说明。
- **`docs/seo.md`「外链策略」章从策略层扩到操作层**(章标题同步扩为「什么时候做、做多少、去哪找、怎么接」):新增**九渠道优先级清单表**(Reddit 回答式/Steam 社区指南/Discord 资源频道/DR 换链/YouTube 小创作者/资源页收录/断链替代/HARO 询源/目录站兜底,各标链接属性+成功率,附 nofollow 价值注解:游戏社区链接多为 nofollow 但带来精准玩家流量)+ **逐渠道操作步骤**(Reddit 10% 全站规则与 1-2 周养号姿势/答案先于链接铁律、Steam 指南写作要点与「开发者自推受限但第三方攻略站不受限」辨析、Discord 版主收录路线、YouTube 小创作者换挂的价值锚点、资源页 Google 搜索操作符组合、断链替代工作流)+ **三份英文 outreach 邮件模板**(换链/资源页收录/断链替代,照抄改)+ **免费工具箱表**(Ahrefs Backlink Checker/Broken Link Checker/Hunter.io/搜索操作符)+ **「多久做一次、做多少」节奏节**(outreach 每周 1-2 小时发 10-20 封逐封改过的邮件、社区类一周带链 2-3 次守 10% 规则、每周新增 3-10 条健康曲线 vs 暴涨=作弊信号)。调研校准:HARO 2024-12 被 Cision 关停、2025-04 由 Featured 收购在 helpareporter.com 复活(免费),游戏垂类询源少如实标低优先级;Reddit 10% 自推规则为全站口径非单社区;手册第 11 章双语引用句随新范围同步。

## [2.1.1] — 2026-08-26

**手册同步批 + 初始化清理规范批:v2.1.0 的仓库文档层喂进站内学习手册(7 章双语),fork 初始化的删除清单首次文档化并修两处通道漂移。章数不变(learn 11/dev 7)、提示词 18 不变。**

### Added

- **学习手册第 7 章新增「统计三件套」完整接入教程**(zh/en):选型对比表(Cloudflare Web Analytics 无 cookie 必装 / GA4 同意横幅门控可选 / Clarity 热力图链第 8 章)+ CF Web Analytics 2 分钟步骤(Analytics & Logs → token → `PUBLIC_CF_BEACON_TOKEN`)+ GA4 10 分钟步骤(建媒体资源 → 数据流拿 `G-` 衡量 ID → `PUBLIC_GA_ID` → 点同意 → 实时报告验证),含「装完没数据」两大坑(GA 是 CookieConsent 点同意后才加载、报表 24-48h 延迟);开发手册「功能开关」章变量总表后补教程交叉引用。此前 GA/GSC 只有变量开关说明、无操作级教程(GSC 整章在第 6 章本就有,GA 是补齐)。
- **站内学习手册 7 章双语同步**(zh/en 各 7 文件,`updated` 2026-08-26):第 1 章发现层接 `docs/sourcing.md`(9 渠道操作指南+选词决策管理表)、第四关补「意图满足度」信号(第一页位置满 ≠ 没机会);第 4 章素材步接 `requirements/` 两张准备表(事实来源+对标参考)、新增「多少篇算够:首版 10-15 篇分批放」结论;第 6 章补上线 3-7 天首次数据复盘指引;第 8 章动作三升级为**四条及格线指标表**(CTR≥2%/每日点击 1000 目标/人均浏览≥1.5 页/每周新增 10+ 只加不改)+ 新增 Clarity 免费热力图小节(装一次每周看 5 分钟);第 10 章第 3 步补「翻正节奏」(生成可 40-60 篇、上线首版 10-15、每周 10+);第 11 章新增「外链:什么时候做、做多少」节(弱竞争期质量>外链、两阶段、DR 换链、别买垃圾外链);第 7 章「先说时机」随 v2.1.0 已就位。
- **`docs/apply-template.md` 新增「初始化清理规范」章节**:fork 后两条初始化通道(`pnpm apply-template` / Actions Initialize workflow)的完整删除清单表(demo 文章+配图按名删、项目官网含站内文档中心、wrangler demo 凭据、demo 作者)、保留不删清单(二进制资产/handbook markdown 源)、逃生口旗标(`--dry-run`/`--no-clear-content`/`--keep-landing`)与 `pnpm template-audit` 事后体检——此前该规范只存在于代码注释里,fork 用户读配置手册看不到。

### Fixed

- **`setup.yml` 中文官网删除路径收窄**:`rm -rf src/pages/zh` → 精确删 `src/pages/zh/landing.astro` + `src/pages/zh/landing`,与 `apply-template.ts` 的 `LANDING_PATHS` 逐项对齐。原整目录删除今天恰好等价(该目录只有 landing 文件),但属潜在漂移:模板未来在 `src/pages/zh/` 下加任何真实页面都会被 workflow 误删。
- **`apply-template.ts` 重置的 wrangler `[vars]` 与 setup.yml 对齐**:CLI 版 newVars 补 `PUBLIC_CF_BEACON_TOKEN = ""` 与 AdSense/GA/GSC 注释槽——两条初始化通道产出的 wrangler.toml 从此逐行一致(此前 CLI 走一遍会静默丢掉 beacon 行和可选槽注释)。

## [2.1.0] — 2026-08-26

**SEO 实战文档批:社区实战经验落库(挖词渠道/外链策略/内容准备模板/数据复盘/广告时机与收款)。零代码变更,模板架构与依赖不动——fork 常规 merge 即得。**

### Added

- **`docs/sourcing.md` 挖词与选词完整指南**:9 个挖词渠道按优先级(SteamDB 趋势图实操/社媒低粉异常值/聚合站 sitemap 扫描/趋势时下流行/开发者追更/经典爆款二创/预告游戏埋伏/Similarweb·SEMrush 循环打法/AI 类游戏新赛道)+ 第 7 条选词判断「意图满足度」(搜索意图未被 SERP 满足 = 强可做信号)+ 选词决策管理表(做/不做/考虑,【考虑】隔天复判);`game-selection.md` 四层漏斗互链接入。
- **`docs/seo.md` 新增「外链策略」章节**:外链 ≈13% 权重但弱竞争新词期页面质量/体验/停留时长优先(个位数外链胜几千外链实战案例)、两阶段策略排序(排名没起来先内容)、DR 换链 + 人肉确认后批量发实操、垃圾外链警告。
- **`requirements/` 内容准备模板**:`00事实来源.md`(AI 按页面矩阵联网调研生成事实来源表,来源含竞品分析 + YouTube 字幕,E-E-A-T 凭证)+ `00对标参考.md`(1-3 个对标站四维拆解:首页结构/内页结构/广告位布局),建站前素材工作区,与「AI 不编造游戏数据」规则闭环。
- **`docs/deployment.md` 新增两节**:「上线后的数据复盘(3-7 天)」指标表(CTR ≥2% 合格/每日点击 1000 目标/人均浏览 ≥1.5 页 = 内链线/每周新增 10+ 内页只加不改)+ Microsoft Clarity 免费热力图与录屏接入(10 分钟,含 CSP 放行域名提示)。
- **`docs/ads.md` 广告时机与收款**:上线后 1-2 天再开广告 + 同类站原则(banner 致主关键词下滑又恢复的实战案例 + 开前自查清单);Adsterra 收款两条路线——USDT(OKX,TRC-20 网络核对警告)与 Payoneer(欧元账户 wire transfer,客服调 $100 门槛英文话术、签协议提现),默认全关的广告位 env 设计与时机策略互证;站内学习手册第 7 章(zh/en)同步补「先说时机」小节并互链。

### Changed

- **首版页数建议**:`game-selection.md` 明确首版只上线 10-15 篇核心页(codes/tier list/guide 高价值词),批量生成 40-60 篇草稿可以但**部署分批**(每周 10+ 翻正一篇上一篇,配合 draft 门控与内容管道)——第一版页面太多质量被稀释,反拖整站排名。
- **`docs/README.md`**:快速索引 + 路径 A + 一页决策地图收编 sourcing.md / ads.md / requirements/。

## [2.0.1] — 2026-08-24

**v2.0.0 发布当日的全面审计修复(5 视角:代码层/CI+脚本/ops CLI/文档一致性/内容+依赖)。机械门禁当时全绿——本批修的全是门禁看不见的层。**

### Fixed

- **`category` 变硬门禁**:`src/content.config.ts` 从 `z.string()` 改为 `z.enum(CONTENT_TYPES)`——打错分类名此前会产出 HTTP 200 的软 404 页并被 sitemap/RSS/llms.txt 照常发布,现在构建直接失败。
- **第八道门禁真正能红**:`check-i18n` 新增 `--strict-ui` 模式(缺 UI key = 模板缺陷,exit 1;文章翻译深度仍为报告项——内容选择不是模板错误),共享门禁 action 改跑 strict-ui,「八道门禁」的承诺从 7+1 报告变成 8 道真门禁。
- **`setup.yml` fork 初始化 PR 开出前先验证构建**:此前是破坏性变更(rm landing/删 demo MDX)零验证——GITHUB_TOKEN PR 不触发 CI、workflow 自己也不跑 build,清单漂移要等 fork 首次 Cloudflare Pages 构建才炸;现在开 PR 前跑 `pnpm install && pnpm build`,且 wrangler.toml 重写步骤断言正则命中(subn 计数,静默 no-op 直接失败)。
- **`auto-content.yml` 两个静默缺陷**:粘贴的 `csv_text` 会被提交进 PR 合入 main → create-pull-request 加 `add-paths: src/content/**`(PR 只含内容变更);`bulk-new-posts` 零产出时 exit 0 导致「全绿但无 PR」→ 新增 `--require-output` 旗标,管道使用之。
- **tools/anvil-ops 测试进主 CI**:ci.yml 新增 `ops-toolkit` job(typecheck/test/build)——此前动 ops 代码的 PR 落 main 零测试信号,发布时才炸(7993ae6 事故的根因)。
- **release-ops 发布守卫**:tag `ops-vX.Y.Z` 与 `tools/anvil-ops/package.json` 版本一致性校验(不符即 fail);publish job 补 `timeout-minutes`;npm 全局升级钉在 major 11(`npm@11`,不再浮动 `^11`)。
- **sitemap hreflang 与页面 head 的矛盾**:去掉 sitemap `i18n` 全量选项(它给每个 URL 虚构所有语言的 alternate,与回退页「只有 en」的页面级声明冲突,Google 会丢弃冲突簇);改为 `serialize` 钩子按真实 MDX 存在性生成 alternates(文章按覆盖语言、列表页按全部语言路由)。
- **anvilwiki-ops MCP 站点解析吞错**:`resolveEffectiveRoot` 只把「无站点配置」的 OpsError 落到 defaultSite,TOML 解析错误直接抛出——此前 cwd 的 wrangler.toml 损坏会把 submit_pr 静默指到另一个站的仓库。
- **anvilwiki-ops GSC 错误处理死代码激活**:gaxios 对非 2xx 直接 throw,精心写的 403「共享 SA」修复指引从未被执行——现在统一包装 HTTP 错误(403/401/429 各带修复指引)。
- **anvilwiki-ops doctor 从子目录运行误报**:`.env` 改从发现的站点根(`site.root`)读取,与 metrics/insights 行为一致。
- **anvilwiki-ops MCP stdio 冻结**:audit/submit_pr 等重生成操作改经 worker 线程执行(spawnSync 曾把 Node 事件循环冻住几分钟,keepalive 超时的客户端会误杀进行中的调用);源码/注入测试运行自动回退进程内。
- **anvilwiki-ops 健壮性批**:GSC 失败不再连累 CF 半份报告(独立降级,全失败才报错)+ GSC 1000 行/CF 100 行截断显式提示;GSC 窗口差一修复(`--days 28` 真的是 28 天);`sites.toml` 写入原子化(临时文件+rename);`sites add` 站点名合法字符校验;AIO 归档同日导入不再静默覆盖;`git add -A` 后检测已暂存的 `.env` 并拒绝提交;`submit` 失败提示不再引用不存在的 push-only 命令;`sites`/`mcp` 子命令收到全局 `--site/--all` 时明确报错而非静默忽略。
- **脚本批**:`bulk-new-posts`/`new-post` 的 navigation/routing 解析失败改为响亮报错(删硬编码回退清单);slugify Unicode 化(CJK slug 可用,`新手攻略` 不再变空串);YAML 模板反斜杠转义(标题含 `\` 不再炸/腐化 frontmatter);`new-post` 描述超 165 也警告;`new-locale` 四处正则重写全部断言命中(不再「打印成功但文件没动」);`gen-covers` 字体下载加 120s 超时;`content-pipeline.yml` 的 `!failure()` 改 `success()`(取消状态不再落入建 issue 分支)。
- **代码层批**:英文回退页的「相关文章/上一篇下一篇」改从 servedLocale 取集合(此前静默消失);相关文章按日期排序(原为路径字母序);tag 路由统一走 `parseEntryId`(两处内联解析行为不一致);画廊灯箱空 `src=""` 的伪请求移除;handbook TechArticle 缺 `updated` 时省略日期(不再用构建时间伪造新鲜度);ListPage 无 overview 时的 meta description 走 i18n(`shared.defaultListDescription` 新键 en/ja);HomePage 硬编码英文兜底删除;`summary` schema 上限 200→400 字符(40-60 词的英文实际 250-350 字符,旧上限与字数规则自相矛盾);死导出清理(`getAllEntriesByCategory`/`allLocales`/`NAV_BY_KEY`/`localeFromPath`)。
- **workflows.test.ts 契约硬化**:SHA 钉断言覆盖全部 5 个 workflow(含 setup.yml)+ 一切非本地 `uses:` 必须 40 位 SHA(含 create-pull-request);门禁断言改为解析 YAML 后精确比对 8 条命令(顺序敏感、各自独立 step,注释里的字样不再能骗过测试);新增 setup.yml「build 先于 PR」与 ci.yml ops-toolkit job 断言。
- **文档一致性批**:`anvil-new-article` skill 仍教 800×450 旧封面标准(会持续毒化 AI 生成内容)→ 1200×675 + gen-covers;AGENTS.md 测试注释 6→9 套件、Commands 补 `gen-covers`、ops 测试计数更新(111→125);PRD 工作流计数 4→5(补 release-ops.yml);v2.0.0 发布日期三处统一为 2026-08-23;CHANGELOG 2.0.0 条目重复短语修正;EN 发布横幅补「eight quality gates」与中文对齐;孤儿平台验证 TXT 删除。
- **demo 内容批**:codes 页(en/ja)刷新(过期 1 码+新增 ANVIL-DAWN,lastModified 2026-08-23,补 `gameVersion: v2.5`,违反自家 7 天新鲜度规则 8 天的问题闭环);3 篇英文 summary 增重至 40-60 词(规则本意,AI Overviews 候选字段不再欠重);emberfang(en/ja)补 gallery 机制图 2 张(gen-demo-media 新增 SVG 绘制)、stormcaller(en)补视频嵌入——boss 指南媒体配对规则(videos+gallery)全部达标;ja tags 对齐 en(freebies/ash-warden);`ja/guides/` 目录补齐(routing.ts 约定)。

### anvilwiki-ops(随本批发布 1.0.1)

- 测试 111→125(新增 cli-flags 纯函数测试 9 例、resolveEffectiveRoot 错误判别 3 例、包完整性 smoke 3 例替换占位断言;smoke 从 `1+1` 变成 bin/files/version 真校验)。

## [2.0.0] — 2026-08-23

**内容经营操作系统:PR 门控内容管道 + 多站管理 + 封面产能 + 变现建议位。模板仓库零 breaking——fork 用户常规 merge 即可,无迁移步骤;唯一契约变化在 `anvilwiki-ops` 0.x→1.0.0(MCP 工具加可选 `site` 参数,不传行为与 0.x 一致)。**

### Added

- **PR 门控内容管道 `.github/workflows/auto-content.yml`**:workflow_dispatch(仅 collaborator,天然鉴权)→ 确定性生成器(`import-csv` 任务 → `pnpm bulk-new-posts` 脚手架)→ **八道质量门禁前置**(全绿才开 draft PR——2026 年起 GITHUB_TOKEN 创建的 PR 不自动跑 CI,验证前置比「先开 PR 再等 CI」更严格)→ create-pull-request@v8(固定分支 `chore/auto-content` 幂等、无 diff 静默跳过);**LLM 永不进 CI**(`secrets` 零引用,tests/workflows.test.ts 钉死契约);权限仅 `contents: write` + `pull-requests: write`;配套文档 `docs/content-pipeline.md`(fork 启用两步设置)。
- **八道门禁抽成共享 composite action `.github/actions/gates`**:ci.yml 与 auto-content.yml 同源复用同一份门禁定义,杜绝两处漂移;ci.yml 行为不变。
- **`anvilwiki-ops` 1.0.0(多站管理)**:站点注册表 `~/.config/anvil-ops/sites.toml`(`[[sites]]` name/path/siteUrl 覆盖,**凭据永不入注册表**——各站 `.env` 各自保管)+ `--site <name>` / `--all`(doctor/metrics/audit/insights 批处理,单站失败不中断)+ `sites list/add/remove` 子命令;无旗标时行为与 0.1.3 完全一致;`submit` 刻意拒绝 `--all`(批量发布不一键化)。
- **AI 引用追踪(anvilwiki-ops 1.0)**:① CF Web Analytics AI referrals(`metrics` 末尾自动追加——chatgpt.com / chat.openai.com / perplexity.ai / gemini.google.com / claude.ai / copilot.microsoft.com 的 referrer host 聚合,GSC gen-AI 报告无 API 故此为主通道);② GSC `searchAppearance=AI_OVERVIEWS` 探测(`insights` 列被 AI Overviews 展示的页面,标注 experimental);③ `metrics --import-aio <csv> [--save]` 导入 GSC UI 导出的 Search Generative AI 报告 CSV(容忍 BOM/引号/缺列,`--save` 归档 `ops/ai-visibility/<date>-aio.csv`)。
- **`pnpm gen-covers` og:image 封面生成**(`scripts/gen-covers.ts` + `src/lib/covers.ts`):satori + @resvg/resvg-js + subset-font;**封面尺寸标准 800×450 → 1200×675**(Google Discover 大图预览要求 ≥1200px 宽);品牌色运行时解析 globals.css `--brand`(单一真相);中/日文标题按字符运行时子集 Noto Sans CJK JP/SC(OTF 首次下载缓存 `node_modules/.cache/gen-covers/fonts/`,不进 git;`--fonts-dir` 离线逃生),拉丁字体内置 OFL Lato(`scripts/fonts/`);manifest hash 缓存(`--force` 重生成;`--out <dir>` 预览模式渲染全部且不动 frontmatter);默认模式只为无封面文章生成并自动写入 frontmatter `image`。
- **全站 `max-image-preview:large`**(`BaseLayout.astro` 非 noindex 分支):Google Discover 大图预览的硬前提,此前全站缺失。
- **`AffiliateSuggestion` 文末建议位**(`src/components/ads/AffiliateSuggestion.astro` + `src/config/affiliates.ts` + `src/lib/affiliates.ts`):config 层驱动(affiliate 是逐站内容数据非部署密钥),默认空数组 = 不渲染(保 Lighthouse 4×100 开箱契约与 fork 纯净);渲染至多 2 张 AffiliateLink 卡片,`categories` 可选按栏目限定;`shared.sponsoredLabel` i18n(en/ja),AffiliateLink 新增可选 `sponsoredLabel` prop 向后兼容。
- **新文档**:`docs/content-pipeline.md`(管道安全契约六条 + fork 启用步骤 + 与每周审计分工)、`docs/multi-site.md`(注册表心智模型 + AI 引用三通道 + 新站流程),均入 `docs/README.md` 快速索引与决策地图;开发手册第 7 章「AI 自动化运营」双语补「一套工具管 N 个站」「关键词清单直接变草稿 PR」两节(章数不变 learn 11 / dev 7,提示词 18 不变)。
- **决策记录与 ADR**:`docs/superpowers/specs/2026-08-22-v2.0-content-os-design.md`(六项定档);PRD 新增 ADR-004(内容管道=确定性+PR 门控,LLM 永不进 CI)、ADR-005(多站=工具层,模板一仓一站)。
- **测试**:root 测试套件 6→9(新增 workflows/covers/affiliates 三套件)——tests/workflows.test.ts(管道安全契约:dispatch-only/权限精确/门禁先于 PR/draft/零 secrets/审计只读)、tests/covers.test.ts(品牌色解析/CJK 判定/字号启发/manifest hash)、tests/affiliates.test.ts(建议位筛选);anvilwiki-ops 60→111。

### Changed

- **PRD §14.2 消歧撞号**:历史行「v2.0 | 套用模板 CLI」标注为「v1.x 期里程碑,原标 v2.0」,与正式 v2.0.0 区分;「更新记录」表补 v2.0.0 行并指向 CHANGELOG;§5/§13 能力与工作流计数同步(脚本 11→12、工作流 3→4)。
- **demo 封面 5 张重生成/升采样至 1200×675**(`scripts/gen-demo-media.mjs` 封面走 viewBox 缩放渲染,注释同步;其余 4 张 sharp lanczos 升采样);`docs/content-format.md` 封面字段表与质量指引同步新标准 + gen-covers 提及;AGENTS.md 媒体密度行同步。
- **`docs/roadmap.md`**:演化主线表加 v2.0 段;「中期(v2.0 方向)」标记交付(邮件订阅明确留 v2.1);近期候选池滚动(新增 Astro 5→7 升级、管道生成器扩展)。
- **`docs/staying-up-to-date.md`**:MAJOR 措辞从「=breaking change」修订为「=重大里程碑;含 breaking 必附迁移说明」;新增「升级到 v2.0」一节(常规 merge + `pnpm install` + 两个可选动作)。
- **README 中英**:AI 全链路/工具链/变现三条特性升级为 v2.0 表述;顺手修英文对比表遗留的「8-chapter manual」漂移(v1.18 漏改,中文侧已是 11 章)。
- **CHANGELOG compare 链接补齐**:[Unreleased] 指针更新为 v2.0.0...HEAD,补 1.15.0–1.19.0 六个缺失链接行。
- 全仓计数与版本同步:package.json / landing.ts `PROJECT_VERSION` / 中英发布横幅 / AGENTS.md Status 与 Commands(`gen-covers`)与 Ops Toolkit(1.0.0 能力清单)。

## [1.19.0] — 2026-08-22

**SEO 进阶:从被收录到排上去,再到被 AI 引用——对齐 2026 搜索新格局。**

### Added
- **学习手册第 11 章「SEO 进阶」**(`docs/handbook/{zh,en}/seo-traffic.md`,learn 10→11 章,提示词 16→18 个):一页一词选词地图(意图匹配/长尾甜点/可超越性三判据 + 关键词选题提示词)、单页做满自检清单(title/H2 问句/summary/表格/内链/封面图/lastModified 八槽位表格 + 全站 SEO 自检提示词)、站点信任三慢变量(新鲜度/作者署名/内链网络)、2026 新规则失效清单(FAQ 富结果移除、llms.txt 对 Google 无效但对 ChatGPT 有用、AI Overviews 引用偏好、封面图成图片搜索入口)、2026-08 反 spam 三红线;第 10 章结尾衔接同步(中英)。
- **`docs/seo.md` 新增「Google 官方规范更新记录(2026)」**:9 条时间线(Spam update / preferred sources 自定义按钮 / GSC 社交视频分析 / review snippet 违规规则 / canonicalization 澄清 / llms.txt 官方澄清 / FAQ 富结果移除 / og:image 成选图首选 / Discover core update),每条附「对本模板的影响」;文末 FAQPage 备注从「限制到政医站」修正为「已完全移除」。
- **`docs/roadmap.md` 公开路线图**:八段演化主线(v0.1 地基 → v1.19 SEO 进阶,每段方向+代表能力)、近期候选池(AI 引用追踪/封面图产能/preferred sources 适配/选品决策支持)、v2.0 方向(PR 门控 CI 内容管道/多站管理/变现深化)、不做清单;`docs/README.md` 快速索引与 seo.md 描述同步收录。

### Changed
- `docs/content-format.md` 媒体密度表新增封面图质量三原则(2026-03 起 Google 选图首选 og:image,封面从装饰升级为图片搜索流量入口)。
- 全仓计数同步:学习手册 10→11 章、可复制提示词 16→18——README 中英(4+2 处)、docs/README(2 处)、PRD §5/§11/§15、`landing.ts` 手册简介(中英 4 处)+ 发布横幅(中英)+ `PROJECT_VERSION`;发版横幅文案与版本号同步(吸取 v1.18.0 漏改横幅的教训)。

## [1.18.0] — 2026-08-20

**关卡7 模板化 + 关卡8 批量内页:跑通一个站之后的两条放大路径。**

### Added
- **`pnpm template-audit` 模板健康检查**(`scripts/template-audit.ts`):代码层纯净度(剥离注释后扫 demo 字符串,注释里的用法示例不算违约)/配置层换皮(域名/站点名+游戏名/分类三处一致)/内容层可替换性(每类文章数、draft 遗留)/换皮残留(demo 封面与机制图、**demo 文章**(按内容含 demo 游戏名检测,文件名相同的 fork 自有页面不误报)、wrangler.toml demo 值)四组检查,✅⚠️❌ 三级输出 + 健康度评分(如「3/11」);仅 ❌ 违反分层契约才非零退出,demo 仓库上 ⚠️ 遗留是预期。demo 资产清单与 `apply-template.ts` / `setup.yml` 保持同步(keep-in-sync 注释)。
- **`pnpm bulk-new-posts` 批量内页脚手架**(`scripts/bulk-new-posts.ts`):读 `new-posts.csv`/`.tsv` 关键词清单(列 `locale,category,slug,title,description`,支持 RFC-4180 引号转义、`#` 注释行、表头前注释、Excel BOM/TSV 自适应),全量校验(locale∈routing / category∈navigation / slug 自动规范化与冲突去重 / description 40-165)后**全部合法才写入**;生成的全部是 `draft: true` 草稿(不进 build),目标文件已存在则跳过绝不覆盖;`--dry-run` 预览计划;边界清晰报错——description 占位符在长标题下自动降级为固定文案(schema 40-165 恒通过)、未闭合引号、目录入参、`-n` 别名。
- **`.agent/skills/anvil-batch-articles` 批量内容技能**:关键词清单 → 意图归类(照抄 anvil-new-article 分类表)→ 生成 `new-posts.csv` → 每类意图用同一份统一提示词模板批量填充 → `check-content` + `build` 全批验收;内置 5 条铁律(批量≠灌水、禁编造数据、内链只指真实页面、同批禁模板句复用、draft 逐篇转正)。
- **学习手册第 9 章「把第一个站打磨成模板」+ 第 10 章「批量做内页」**(zh/en,`templatize-your-site.md` / `batch-pages.md`,learn 手册 8→10 章):第 9 章讲 template-audit 用法、换皮清单沉淀提示词、复制第二个站的 30 分钟四步;第 10 章讲内页流量逻辑、关键词四来源、统一内页生成提示词、批量三步法与灌水红线。新增 2 个可复制提示词(总 16 个)。

### Changed
- 全仓计数同步:学习手册 8→10 章、可复制提示词 13→16 个(v1.17.1 加媒体提示词后实际已 14 处但宣传数未同步,本次一并校正)、脚本 9→11、技能 3→4——README 中英、docs/README、PRD §5/§11/§15、`landing.ts` 手册简介、AGENTS.md Status/Commands/技能清单、手册内交叉引用(第 4 章技能数、第 8 章结尾接第 9 章)。
- `docs/apply-template.md` 末尾新增「模板化进阶:audit + 沉淀」一节;PRD §14 roadmap 补 v1.18 行。

## [1.17.1] — 2026-08-20

**专家团复审补丁:demo 图内事实校正 + fork 素材清理 + 指引闭环。**

### Fixed
- **demo 图与正文事实矛盾**(复审 A 批):竞技场图 4 个固定陨石标记→3 个靠边标记(正文"每 30s 标 3 个点,引到边缘");"permanent lava"→"fire puddles last 20s"(正文 20 秒);机制图 "~1.5s dodge window"→"2s to move after each mark"(正文标记后 2 秒落地)、"save your dash for the volley"(Emberfang 的设定串台)→"melee: stand at her side or back" 并补 Flame Whip "1.2s wind-up · 600 damage" 数据;Frostpike 卡 "Freeze on hit"(图自创触发条件)→"Freeze utility"(正文原话);stormcaller gallery 图注同步改"meteor marks near the edges"。
- **fork 选 "Clear demo content" 后留下 11 张孤儿 demo 图**(约 340KB):`apply-template` 新增 `clearDemoAssets`(按名删 5 张 demo 封面 + 整删 `src/assets/gallery`、`public/images/articles`,不误伤用户自换素材),`setup.yml` 清理步骤同步同一清单(fork 真模拟构建验证)。

### Docs
- PRD §14 roadmap 补 v1.17 行(v1.15/v1.16 惯例对齐)。
- 学习手册「前 10 篇文章」章中英新增**提示词 D:配图与视频**(截图/视频来源红线、放置路径、密度表指引),frontmatter description 三段→四段;`content.config.ts` gallery 注释补 demo 目录约定。

## [1.17.0] — 2026-08-20

**demo 媒体增强:每类文章完整示范模板的媒体能力,补齐 AI 内容工作流的媒体密度指引。**

背景:模板的媒体系统(封面/gallery/内联图/视频 + ImageObject/VideoObject JSON-LD)早已齐备,但 demo 文章几乎没用到(7 篇正文内联图 0 处、gallery 1 处且复用封面、视频 1 处、codes 页无封面、ja 侧 0 媒体)——fork 用户与 AI agent 照 demo 学,只能学出纯文字站。本版把"能力 vs 示范"倒挂拉平。

### Added
- **demo 素材生成脚本 `scripts/gen-demo-media.mjs`**:demo 游戏是虚构的,没有真截图——7 张扁平风示意图(封面/竞技场地图/机制图/职业卡/路线图/武器卡)以 SVG + sharp 光栅化,可复现可改;全部 800×450(16:9)。
- **媒体密度指引**(按页面类型给封面/内联图/gallery/视频建议密度表):`docs/content-format.md` 新增专节,`.agent/skills/anvil-new-article` 同步补图片四条规则,AI 生成文章默认带上媒体。

### Changed
- **codes 页补封面**(en/ja):og:image 不再回退全站 hero,分享卡片有辨识度;codes 恰是分享最频繁的页面类型。
- **stormcaller gallery 换独立机制图**(竞技场俯视图 + Flame Whip 安全区/陨石时间线),不再复用封面充当画廊。
- **weapon-tier-list 补正文内联卡片图 ×2**(S 档 Voidforge / A 档 Frostpike)——此前正文内联图 0 示范。
- **beginner-guide 补 gallery**(四职业卡 + 前两小时路线图,与正文六步严格对应)。
- **ja/emberfang 补视频**(frontmatter 登记 + 正文内联,与 en 版对齐)——i18n 媒体示范对齐。
- **globals.css 新增 `.prose img:not([class])` 规则**:markdown 正文图预留 16:9 盒子(零 CLS,信箱式不裁剪);`:not([class])` 只命中裸 markdown `<img>`,不影响视频缩略图等组件图。
- demo 演示视频加注释说明:占位 YouTube ID,fork 后两处(内联 `id` + frontmatter `videos`)替换。

## [1.16.1] — 2026-08-19

**专家团三轮审计修复批:fork 主路径致命 bug + SEO 合规 + 性能 + 文档全面同步。**

### Fixed
- **fork 一键初始化后构建必炸**:setup.yml 的 landing 删除清单与 apply-template 的 `LANDING_PATHS` 双源漂移,漏删 `src/pages/landing/`(docs 路由)与 `public/images/showcase`,合并初始化 PR 后 build 因 unresolved import 失败;已对齐两处清单(fork 真模拟验证构建通过)。同修:setup.yml 输入改 env 传递防注入、`--force-with-lease` 幂等重跑。
- **CJK 标签页生产 404**:`slugifyTag` 预编码非 ASCII 标签导致 Astro 写出字面量 `%E7…` 目录,站内链接(单编码)全部 404;改为返回原始标签,两种 URL 形态均可达。
- **`anvil-ops submit` 在多语言仓库永远失败**:门禁 `check-i18n --strict` 与 wiki 回退设计冲突(locale 缺文章是合法状态),改非 strict 与 CI 同口径;手册/技能文件同步去「严格」表述。
- **codes 页 FAQPage 结构化数据标记不可见内容**(Google 政策风险):同组 FAQ 现以原生 `<details>` 可见渲染(JSON-LD 与可见文案逐字一致,中英日三语)。
- **英文回退页错误自宣 `hreflang="ja"`**:alternates 改为仅含真实翻译语言;语言切换器 UI 行为不变。
- **sitemap noindex 过滤补 locale 前缀路径**:en 文章设 `noindex: true` 时其 `/<locale>/` 回退 URL 一并剔除(有真实翻译版本时由该版本自身 frontmatter 决定)。
- **公告栏版本漂移**:PROJECT_VERSION 落后于已发版本(v1.16.0 发布时漏同步)。

### Changed
- **anvilwiki-ops 0.1.3(npm)**:MCP serverInfo 版本号改运行时读 package.json(原硬编码 0.1.0 已漂移);npm 包补 LICENSE;doctor 网络异常空 `reason:` 兜底;submit 非 strict(见上)。
- **广告位预留高度**(Sticky 90px / InContent 250px / Sidebar 600px):开启 AdSense 后填充不再推挤页面(CLS),默认关闭契约不变。
- **landing 截图 PNG→WebP**(273K→104K)+ hero 改 `eager`+`fetchpriority="high"`;`_headers` 补 `/images/*`、`/pagefind/*` 缓存规则。
- **GitHub Actions 供应链加固**:3 个 action 全部钉 commit SHA;ci.yml 加 concurrency。
- **`OG_LOCALE_MAP` 放宽为 `Record<string,string>`**:`new-locale` / `apply-template` 重写 locales 后不再 typecheck 报错;zh landing 输出 `og:locale=zh_CN`。

### Docs
- README 英文区补齐中文区 4 个章节(AI 技能表/平台对比/FAQ/技术栈+社区)、"Development 6"→7;AGENTS.md 测试清单与 anvil-ops 60 测试数同步、发布状态更新;deployment.md 死锚点修复;PRD §5 目录树/§5.1/§6.1 schema/§13.2 CI/§15.3 全部同步至当前现实。

## [1.16.0] — 2026-08-18

**社区案例库:首批 3 个真实用户站点上线展示。**

### Added
- **社区案例库(Showcase)**:首批 3 个真实用户站点(aniimo.wiki / nomanssky.wiki / steal-anegg.wiki)三处展示——官网中英落地页新增「Built with AnvilWiki」区块(`CommunitySites.astro` + `landing.ts` 的 `COMMUNITY_SITES` 数据)+ README 中英双语案例表格 + PRD §15.6;数据与组件均随 landing 层分发,fork 时被 `apply-template` 自动清理。

### Fixed
- **GSC 接入步骤修正**(手册第 7 章 + ops README,中英):服务账号邮箱会被 GSC「添加用户」直接拒收(「无效电子邮件地址」),改为官方推荐的 Google 群组中转四步法,并补「服务账号=机器人编号,非邮箱」概念段。
- **学习手册第 3 章新增第 5 步「换上你的图标」**(中英):favicon 全套 + hero 图的手把手替换(favicon.io),原验收步顺延为第 6 步;`apply-template` CLI 结尾提示同步扩写——修复零基础主路径不教换图标、站点顶铁砧图标上线的缺口。
- **手册第 6 章两处措辞**(中英):IndexNow 表述修正(仅自有域名接入 Cloudflare 后有 Crawler Hints,纯 pages.dev 无);GSC 验证变量补「网页 Variables vs wrangler.toml [vars]」双模式指引。
- **anvilwiki-ops 0.1.2**(npm):删了 wrangler.toml 的学习路径用户从 `.env` 读 SITE_URL/PUBLIC_CF_BEACON_TOKEN 回退(原 doctor 必挂且误导);`sc-domain:` 域级资源不再强拼尾斜杠。
- **根 package.json 设 `private: true`**:模板与 fork 永不可能被误 `npm publish`(当日误发 anvilwiki@1.15.0 已在 72h 窗口内撤回,疫苗性加固)。

## [1.15.0] — 2026-08-18

**站长运营 CLI + MCP:anvilwiki-ops(npm 包)—— AI 拉数据、给洞察、内容走 PR 上线的自动化运营闭环。**

### Added
- **`tools/anvil-ops/` 独立 npm 包 `anvilwiki-ops`(0.1.1 已上架 npmjs.com,`npx` 免安装)**:CLI(`anvil-ops`,含包名别名)+ stdio MCP server(`anvil-ops mcp`,一行接入 Claude/ZCode 等 MCP 客户端);core / CLI / MCP 三层解耦,56 测试 + 真实 git bare 仓库集成测试;根 tsconfig/eslint exclude `tools/`,模板与工具互不干扰。
- **5 命令 = 5 MCP 工具**:`doctor`(wrangler/gh/GSC/CF 配置体检,逐项给修复指引)/ `metrics`(GSC 点击曝光 CTR 排名 + CF Web Analytics 访问,table/json/md 三格式,凭据未配自动降级)/ `audit`(refresh-audit / check-i18n / check-content / check-links 聚合报告)/ `insights`(规则引擎:低 CTR 改写、排名 5-15 加深、零曝光排查、流量结构、过期 codes,阈值常量集中)/ `submit`(check-content + check-i18n --strict + build 校验 → ops/submit-* 分支 → push → gh 开 PR,**永不 push main**)。
- **数据接入契约**:GSC 服务账号 JSON(`{` 开头内联,否则路径)+ CF API token 存 .env(gitignored,空 = 功能禁用);CF site tag 直接读 `wrangler.toml PUBLIC_CF_BEACON_TOKEN`,零额外配置;错误信息全部带「现象 + 修复指引」。
- **开发手册第 7 章「让 AI 替你运营:anvilwiki-ops 与 MCP」(中英)**:体检 → 接数据 → 看数据拿清单 → MCP 交给 AI → submit 上线五步(四段式),含「安全线:为什么它改不了你的线上站」与可复制的 AI 指挥提示词;ch6 完结段迁至 ch7,zh「开发 4」标题笔误修正为「开发 6」。
- **三个 `.agent/skills` 技能补可选引用**:anvil-refresh → `insights` 流量×新鲜度合并巡检;anvil-new-article / anvil-update-codes → `submit` 校验后一键开 PR。

### Changed
- 全仓手册计数与描述同步(开发手册 6→7 章):landing 中英 hub 副标题 + 手册卡、README 中英、docs/README、AGENTS 状态行 + 新增 Ops Toolkit 章节(含 pnpm workspace 劫持警示)、PRD roadmap v1.15 行。
- AGENTS.md 产页规则 4 增补 `anvil-ops submit` 可选收尾。

## [1.14.1] — 2026-08-17

**状态同步版:README 重构升级 + 官网/仓库文档全面刷新到最新状态(v1.14 手册分册、8+6 章、零基础优先)。**

### Changed
- **README.md 重构**:新增「快速链接」表(零基础→学习手册 8 章/全景→文档中心/定制→开发手册/在线 Demo,一眼分流);核心特性压缩为 8 条并把「零基础双手册」提为第一条;快速开始压缩为 4 步并引导新手去学习手册第 2 章;新增「常见问题」(要花多少钱/不会编程能做吗/多久有收入/会被上游覆盖吗);对比表加「AI 产页/上手门槛」两行;英文区同步镜像重写;尾部新增 Design Notes。badges 的 Project page 更新为 Docs 徽章。
- **Landing 首页文案刷新**:hub 副标题与两本手册卡片描述改为最新事实(相互独立、8 章/6 章、零基础标准、每步 SOP+提示词)。
- **仓库文档同步**:`docs/README.md` 手册条目改为 8+6 章 + 两个手册独立页链接;`AGENTS.md` 状态行从 v1.9.0(严重滞后)更新到 v1.14.0(含文档中心/手册结构/源码位置说明)。

## [1.14.0] — 2026-08-17

**手册分册成页 + 章节拆细:学习手册与开发手册各自独立页面,5+4 章拆为 8+6 章,手册页改编号列表展示。**

### Changed
- **两本手册独立成页**:`/landing/docs`(及中文版)改为选择页(全景清单 + 两张手册大卡);新增 `/landing/docs/learn` 与 `/landing/docs/dev` 手册专属页(中英四页)。左侧手册树的册名、章节页面包屑同步链接到手册页。
- **学习手册 5 → 8 章**(沿自然接缝拆):①选对游戏 ②出发前:装好 6 样工具(原第 2 章第一幕独立成章——最大流失点值得独立入口)③复制模板跑起你的站 ④让 AI 写 10 篇攻略 ⑤网站上线(含买域名)⑥让 Google 认识你(GSC/sitemap/收录独立成章)⑦接广告开始赚钱 ⑧每周保鲜与增长。
- **开发手册 4 → 6 章**:①改动地图 ②加栏目与加语言 ③换主题色与改首页(原「定制」一分为二)④功能开关总表 ⑤CI 门禁与安全底线(原「集成」一分为二)⑥同步与回流。
- **手册页列表化**:每本手册的页面用编号列表逐章展示(序号徽章 + 标题 + 一行简介 + 箭头),比卡片网格更直观;hub 手册卡显示章数。
- **互链全面重接**:roadmap 10 项、DocsEntry 卡片、章间「下一步」、跨章引用全部指向新 slug;旧 slug(customize/deploy-and-get-indexed/monetize-and-grow)零残留(en 14 章 2 并行 agent 同源重写,13 提示词块守恒,事实限定词逐条存活)。

## [1.13.1] — 2026-08-17

**建站全景清单 + 全书直达链接:回答「一个游戏站要完成哪些工作」,每个「去哪做」都能点进去。**

### Added
- **文档中心 hub 新增「建站全景清单」**:从零到赚钱的 10 件工作(选游戏 → 装工具 → 建站 → 10 页 → 上线 → Google 登记 → 买域名 → 接广告 → 周保鲜 → 定制),每项带耗时标注,点击直达对应章节——新访客 10 秒看到全部工作量的地图。
- **手册外链补齐(zh+en 同步)**:找新游四来源([itch.io newest](https://itch.io/games/newest) / [Steam 新品](https://store.steampowered.com/explore/new/) / [Roblox Discover](https://www.roblox.com/discover) / YouTube)、竞对站([Fandom](https://www.fandom.com) / [Game8](https://game8.co))、工具链([brew.sh](https://brew.sh) / [pnpm.io](https://pnpm.io) / [Claude Code](https://claude.com/claude-code) / [Codex](https://openai.com/codex) / [Cursor](https://cursor.com))、域名注册商([Cloudflare Registrar](https://www.cloudflare.com/products/registrar/) / [Porkbun](https://porkbun.com))、维护文档(development.md)——全部从纯文本变为可点击直达。

## [1.13.0] — 2026-08-17

**双手册全量重写:按「完全零基础也能跟着走」标准,四专家(科普写作/第一性原理架构/新手测试员/模板守门)定档。旧版实测服务的是「半熟手」,新版服务真正的目标用户。**

### Changed
- **统一七段骨架(9 章)**:①你在哪·解决什么(第一性原理链:赚钱←广告←流量←排名←收录←上线←你的文件←选品,每章开头「已有 X 缺 Y 本章给 Y」)②本章产出清单 ③概念垫底(新术语=一句白话+固定类比,首现定义后文直用)④分步实操(**四段式:做什么/怎么做/你会看到/确认做对了**)⑤卡住了怎么办(症状→原因→修法)⑥验收 ⑦下一步。
- **补最大流失点**:学习手册第 2 章新增「第一幕:出发前装好 6 样东西」——终端怎么打开(Mac/Win)、注册 GitHub、装 Node 22、装 pnpm、装 Git、装 AI 助手,每样带确认点(小白实测:旧版最大劝退环节,装环境从一句话变成完整序幕)。另补:域名购买支线(Cloudflare Registrar/Porkbun)、AdSense 广告位编号从哪来、upstream 月度同步完整三行命令(旧版断链)、GSC 验证的逐步点击路径。
- **小白实测卡点清零式修复**:wrangler.toml 二选一给新手唯一答案(删文件)+进阶折叠;`<你>.pages.dev` 占位符讲清含义;pnpm install/dev/build 全部补「你会看到」;frontmatter/SERP/RPM/搜索意图/Lighthouse 全部首现定义;意图决策表从第 1 章后移第 3 章(读者见到页面再讲页型);删前置噪音(第 2 章 wrangler 预警段、报错 2 三处一致、第 4 章 hreflang 检查、console.log 诊断法→挪开发手册)。
- **固定类比库全书统一**:fork=整店复制蛋糕店(并声明边界:原店新品要 merge 才进来)、部署=书上货架、env=开关面板、build=印刷厂、终端=打字指挥电脑的窗口、三层=一栋三层楼。类比只用于「是什么/为什么」,操作句保持逐字精确。
- **中英 18 章全部重写同源**(2 并行 agent + 事实守恒校验):13 个提示词块数量守恒、验证条款与禁令原义保留、全部数字与限定词(仅上游生效/不含换肤/8 行主题变量/P1 仅 bosses+tier-list/NODE_VERSION 进 [vars]/2-8 周/15-20 篇/≥60 分/双源)逐条 grep 验收存活。

### Fixed
- en 两章 title 超 80 字符(schema 拒收)裁剪;frontmatter 全部双引号转义防 YAML 冒号问题。

## [1.12.1] — 2026-08-17

**CLI 清理完整性修复:landing 专属 showcase 截图此前不在删除清单,fork 仓库会残留 3 张无用图片。**

### Fixed
- `apply-template` 的 `LANDING_PATHS` 补上 `public/images/showcase/`(demo-article/home/mobile 三张截图,仅 landing Showcase 组件引用)——此前只删 `wechat-qr.jpg`,fork 的 `public/` 与 `dist/` 会残留这 3 张图。CLI 头部注释/汇总文案同步,组件计数注释修正(13)。
- **全量 fork 模拟验证零残留**:按最终清单删除全部 8 个路径 + 翻转 `landingLinkEnabled` 后 `pnpm build` 绿;dist 无 landing 路由、无 showcase/wechat 图,llms.txt / sitemap / robots 均零 landing 痕迹。幸存文件中的 landing 引用全部为 flag 门控(SiteHeader / llms.txt)或有意保留(`docs/handbook` 手册源 + `lib/handbook.ts` 纯函数,fork 可直接复用提示词 SOP)。dry-run 计数 23 文件,与清单逐项吻合。

## [1.12.0] — 2026-08-17

**手册章节页三栏布局:左侧手册目录树 + 右侧本页内容目录(scrollspy)。**

### Added
- **左侧手册目录树**(新组件 `HandbookNav.astro`):两本手册全部章节按序分组列出,当前章高亮(`aria-current="page"`),顶部回文档中心;xlarge 屏吸顶,以下折叠为 `<details>`。纯 HTML/CSS 零 JS。
- **右侧本页内容目录**:复用 wiki 的 `TableOfContents`(H2/H3 锚点 + IntersectionObserver scrollspy 跟随高亮);组件新增 `desktopAt` prop(`lg` 默认 wiki 不变 / `xl` 手册三栏用),以下屏折叠为 `<details>` 置于 TL;DR 卡之后。
- 章节页网格 `xl:grid-cols-[13rem_minmax(0,48rem)_13.5rem]`,中列正文 max-w-3xl;`landing.ts` 新增 `onThisPageLabel`/`manualsLabel` 中英文案。

## [1.11.2] — 2026-08-17

**Landing 导航栏手册入口:头部新增「学习手册 / 开发手册」链接,锚定文档中心对应手册区块。**

### Added
- LandingLayout 头部新增两个导航项(Learning Manual / Development Manual,图标 lucide:graduation-cap / wrench,移动端隐藏与 GitHub/Demo 同策略),链接按当前语言指向 `/landing/docs#learn|dev` 或 `/zh/landing/docs#learn|dev`;对全部 landing 族页面(官网/文档 hub/章节页)生效。
- HandbookHub 手册区块加 `id="learn"` / `id="dev"` + `scroll-mt-20`(锚点定位不被吸顶头部遮挡)。

## [1.11.1] — 2026-08-16

**手册文档专家审查修订版:9 项事实校正(P0×2 + P1×4 + P2×3),中英双语 + 3 份关联文档同步。**

### Fixed
- **[P0] fork 保鲜工作流误导**:monetize 章原称"仓库已配每周自动开 issue 的 freshness 工作流"——实际 `content-pipeline.yml` 带 `if: github.repository == 'PNGTRID/AnvilWiki'`,fork 永远收不到 issue。改为:fork 每周本地跑 `pnpm refresh-audit`(并说明删 `if` 可开启),周 SOP 重排为三步。
- **[P0] Initialize AnvilWiki workflow 范围夸大**:launch/integrations 章原称与 apply-template CLI"等价"——实际 workflow 只做收尾清理(wrangler vars/删 landing/清 demo),不含游戏名/主题色/语言。改为如实描述。
- **[P1] 主题色"4 行"错误(连带 3 处文档陈旧)**:v1.9 引入 `--brand-text` 派生后实际是 8 行(`--brand`/`--brand-light`/`--brand-h`/`--brand-s` × 亮/暗);手册 3 处 + **AGENTS.md 约束 #2 + docs/apply-template.md + docs/migration-from-nextjs.md ×3 处**全部改正——只改 4 行会留下旧色相文字色。
- **[P1] zh 章节内链语言断裂**:10 处站内链接写死 `/landing/docs/…`(英文路由),中文读者点击静默切英文;统一加 `/zh` 前缀。
- **[P1] refresh-audit P1 语义不准**:P1 仅覆盖 bosses/tier-list 两类文章超 90 天(其他分类不产生 P1),非"分类 90 天无新文"。
- **[P1] NODE_VERSION 与方案 B 矛盾**:保留 wrangler.toml 时 dashboard 的 NODE_VERSION 被忽略——补充方案 B 需把 `NODE_VERSION = "22"` 写进 `[vars]`。
- **[P2] SEO 体检提示词 SITE_URL 位置**(site.ts → wrangler.toml/.env)、**CLI 提示表补 Release date 行**、**CI 门禁枚举补全**(八道:lint/typecheck/test/check-config/build/check-content/check-links/check-i18n)。

## [1.11.0] — 2026-08-16

**站内文档中心版:`/landing/docs` + `/zh/landing/docs`——学习/开发双手册(9 章 × 中英),每步 SOP + 可复制 AI 提示词,四专家(游戏wiki站/SEO/自动化/模板架构)讨论定档。**

### Added
- **站内文档中心**(`HandbookHub` + `HandbookChapter` 组件,4 条路由):手册源码 `docs/handbook/{en,zh}/*.md` 单一真相源(GitHub 可浏览 + 站内渲染);**fork 用户保留手册**(学习手册的提示词 SOP 对站长有直接价值),apply-template CLI 只删 landing 路由——删除清单实测 19 文件,fork 模拟(删 landing 全套后)`pnpm build` 仍绿。
- **学习手册 5 章**:选品四层漏斗(含 P01 选品分析/P02 首日规划提示词)→ 半小时建站(CLI 逐项填法+三类新手报错)→ 首日 10 页 AI 产页(P03 攻略/P04 codes/P06 tier list + 逐篇验收三件套 + 7 条反模式)→ 部署与首次收录(wrangler.toml 二选一 + GSC/sitemap/请求收录 SOP)→ 变现与周运营(AdSense 前置清单 + P05 codes 更新/P08 巡检/P11 SEO 体检 + 每周 30 分钟节奏)。
- **开发手册 4 章**:三层架构与改动决策树(Astro 5 六坑)→ 定制 SOP(加分类/加语言/主题/首页,含 P07 翻译/P09 文案/P10 新语言提示词)→ 集成与工程(env 门控全表 + CI 三工作流 + 安全基线)→ 同步上游与贡献回流(merge 策略 + SemVer 承诺 + 发版流程)。
- `handbook` content collection(Zod schema:title/description/manual/order/icon/tldr/updated)+ `src/lib/handbook.ts` 纯函数(parseHandbookId/sortChapters/prevNext/handbookPath)+ `tests/handbook.test.ts`(**中英 1:1 parity 硬门禁**:slug 镜像、manual/order 孪生、字段齐全、order 唯一)。
- 文档页 SEO:任务式 H2 + TL;DR 卡 + BreadcrumbList/TechArticle JSON-LD + en/zh hreflang 成对真实 + sitemap lastmod(astro.config 扫描 `updated` 字段)+ llms.txt 新增 Handbook 段(`landingLinkEnabled` 门控,fork 站零污染)。
- LandingLayout 支持 `pageTitle`/`pageDescription`/`togglePath`/`extraJsonLd`;语言切换器在文档页内互切;自动跳转脚本收窄到 landing 根路径(不再把读者从章节页弹走)。DocsEntry 3 卡改站内链接,DevGuide「全部文档」入口改指 /landing/docs。

### Fixed
- en 手册 frontmatter 的 ASCII 冒号破坏 YAML 解析(plain scalar 含 `: `)——18 文件统一 JSON 双引号转义;tldr 上限 300→480 字符(en 译文天然更长)。
- DocsEntry 4 卡网格在 3 列下 3+1 孤行换行(v1.10.0 已修,此处确认保持)。

## [1.10.0] — 2026-08-16

**官网开发指南版：landing 新增「怎么用」5 步上手板块——此前只有 4 张文档卡，缺一条"从头到尾怎么走"的向导。**

### Added
- **Landing「怎么用」5 步开发指南板块**（`/landing` + `/zh/landing`，位于 DocsEntry 与 Community 之间）：fork 本地跑 → `pnpm apply-template` → 与 AI 对话产页 → 免费部署 → 保持新鲜。每步附可直接照抄的命令（含对话式产页示例 prompt）与对应文档链接，板块底部链接文档中心（`docs/README.md` 四条阅读路径：建站 / 写作 / AI Agent / 贡献者）。新组件 `DevGuide.astro` + `LandingContent.devGuide` 类型与中英文案。
- DocsEntry 卡片网格修正：`sm:grid-cols-3` → `sm:grid-cols-2 lg:grid-cols-4`（4 张卡在 3 列网格会 3+1 孤行换行），陈旧注释（"3 cards"）同步修正。

### Changed
- `apply-template` CLI 删除范围确认覆盖新板块：CLI 本就整目录删除 `src/components/landing/`（现为 10 组件）+ `src/config/landing.ts`（含 devGuide 文案）+ 两个 landing 页面；注释计数同步（8 → 10）。dry-run 实测「Removed 15 project landing page files」，fork 用户套用模板后仓库零 landing 残留。

## [1.9.0] — 2026-08-16

**专家团全面审计修复版：5 视角深挖（运行时/配置 CI/SEO i18n/安全 a11y/文档 DX），P0×5 + P1×10 + P2×30 全部清零。**

### Fixed (P0)
- **5 个日文 legal 页 soft-404**：`[locale]/[legal].astro` 误从 `Astro.props` 读路由参数（AGENTS.md gotcha #4 原样违例），全部页面渲染成 HTTP 200 的 "Not Found" 空壳并被 sitemap/hreflang/footer 收录——改读 `Astro.params`。`check-links` 新增 soft-404 断言防止复发（状态码检查看不见这类问题）。
- **JSON-LD 注入面关闭**：`JsonLd.astro` 的 `JSON.stringify` 不转义 `<`，frontmatter 含 `</script>` 即可逃逸 script 标签（社区 PR 工作流下的存储型 XSS 面）——序列化后统一 `\u003c` 转义。
- **`pnpm apply-template` 产物缺 `ogImageWidth/ogImageHeight`**：fork 用户 typecheck 必挂 + 线上 `content="undefined"`——重写模板补齐两个必填字段。
- **README 快速开始克隆 URL 指向上游仓库**（中英两处）：fork 用户按字面走完 push 必被拒——改为占位符 `<你的用户名>`。
- **环境变量三表矛盾**：实际消费 15 个 env，`wrangler.toml [vars]` 只有 9 个（AdSense×4/GA/GSC 连注释占位都没有）、`setup.yml` 重置块同样、deployment.md 只列 8 个——三处对齐；保留 wrangler.toml 的 fork 现在有处可填广告变量（此前按文档去 dashboard 配置会被静默忽略）。

### Fixed (fork 扩展性 / 跨平台)
- 语言切换器硬编码 `/^\/(ja)(\/|$)/` 剥前缀——新增语言后切换器全部产出 404/假链接，改为从 `locales` 动态构建（与 BaseLayout 同模式）。
- 文章页 hreflang 用全量 `locales`——ja-only 文章会产出指向 404 的 `hreflang="en"`/x-default；改用 `localesForEntry()`（原为死导出）∪ 当前 locale，x-default 由 BaseLayout 从 alternates 推导（不存在死链）。语言切换器同步受 `availableLocales` 约束。
- `check-links.ts` 在 Windows 上全站内链误报（`path.relative` 反斜杠未归一化）；`check-content.ts` 对 CRLF 检出不健壮（frontmatter 定界符精确匹配）——归一化 + 新增根级 `.gitattributes`（`* text=auto eol=lf`）根治。
- sitemap lastmod 对非 ASCII slug 因 percent-encoding 静默失配——`decodeURIComponent` 归一化。
- `check-i18n` 以 `locales[0]` 充当默认语言——改为 regex 读取真实的 `defaultLocale`。

### Fixed (SEO / 结构化数据)
- sitemap 不过滤 `noindex` 文章（rss/llms.txt 都过滤了）——`filter` 选项补上。
- `rss.xml.ts` 硬编码回退域名违反约束 #9——改用 `siteUrl`。
- 空列表页输出 `itemListElement: []` 的非法 ItemList——仅在有条目时注入。
- og:image:width/height 恒 1200×630 与真实封面（800×450）不符——文章页传真实尺寸，未知时省略（错误的尺寸比没有更糟）。
- 回退页 `<html lang="ja">` 包英文正文——`contentLocale`（servedLocale）修正 lang/og:locale；og:locale 格式改为 `en_US`/`ja_JP`（OG 规范）。
- 新增 `og:locale:alternate`、`article:published_time`/`modified_time`。
- `codes[].source` 定义于 schema 却从不渲染——Active label 与 Expired 表格补 Source 列（E-E-A-T 信号不再被静默丢弃）。
- 面包屑 Home 硬编码 `href="/"`（5 个组件）→ `homeUrl(locale)`；BreadcrumbList JSON-LD 的 `name: 'Home'` → 本地化 `nav.home`。
- 日期展示固定 `timeZone: 'UTC'`（schema 的 `z.coerce.date()` 把日期解析为 UTC 零点，负偏移时区本地构建会"早一天"）。
- gallery 图片 JSON-LD 用 `caption` 当 name——优先作者写的 `alt`。
- landing 自动跳转对爬虫渲染器关闸（bot UA guard），保留中文浏览器自动跳转的 UX。

### Fixed (a11y / 前端)
- **skip-to-content 链接**（WCAG 2.4.1 A 级此前失败）——`#main` + sr-only 焦点样式，文案走 locale JSON。
- **亮色模式品牌色文本对比度 3.1:1 → 4.8:1**：新增派生变量 `--brand-text`（从 `--brand-h/--brand-s` 计算，fork 只改 `--brand` 两个主变量仍然生效），`nav.DEFAULT`/TOC 激活态/搜索高亮全部切到文本安全色；StepByStep 步骤徽章白字改 `text-background`（暗色模式同步达标）。
- 硬编码英文 UI 文案全部 i18n 化（en/ja 双语 key）：CodeBlock "Tap to copy"、ExploreModules "View all"、QuickStart "Open"、LazyYouTube 播放标签（顺带去掉 `▶` emoji 字形，与 lucide 图标一致）、StickyBanner/ThemeToggle/TableOfContents aria-label、footer "Community/Legal"、回退页 "English fallback" 徽章、快速答案复制/有用反馈按钮的 aria/title、面包屑与上下篇导航 aria；补上被引用却不存在的 `nav.language` key。
- LazyYouTube 降级链接的 Enter 被 keydown `preventDefault` 吞掉（键盘用户在缩略图挂掉时无法打开 YouTube）——放行 fallback 链接自身。
- StickyBanner localStorage 未包 try/catch（存储被禁的访客抛未捕获异常，与其他脚本模式不一致）。
- theme-color meta 值 `hsl(var(--brand))` 永不解析——改为运行时从计算样式注入 + 主题切换时跟随（MutationObserver）。
- `/contact` 双 H1 → h2。
- CJK 阅读时长判定从 `locale === 'ja'` 放宽为 `['ja','zh','ko']`。

### Changed (CI / 工程化)
- CI 补跑自家门禁 `check-config` + `check-content`；加 `permissions: contents: read` 与 `timeout-minutes`；`setup.yml` 幂等化（`checkout -B` + `--force-with-lease` + 空 commit/已存在 PR 跳过）；`content-pipeline.yml` 去掉重复 audit 执行、失败不再吞掉建空 issue。
- **测试 34 → 51**：`parseEntryId`/`isPossiblyOutdated`/`STALE_*` 下沉到 `lib/content-utils.ts`（原在 `astro:content` 依赖模块内，vitest 无法加载）；补 `slugifyTag` CJK/纯符号分支、`absoluteUrl`、`languageAlternates`（含"never emits x-default"契约）测试。
- 移除零引用的 playwright devDependency。
- 隐私声明补 giscus / YouTube / Cloudflare Web Analytics 条目；cookie 同意横幅链接到隐私政策（ePrivacy 知情同意最佳实践）。
- vitest 路径别名改用 `fileURLToPath`（中文路径下 `.pathname` 会 percent-encode 导致 `~/lib/*` 解析失败——真实项目 dogfooding 发现）。

### Docs
- PRD Node 20 → 22（两处）；AGENTS.md 版本状态行、组件词汇表补 StatBar、命令表提 pagefind postbuild；deployment.md 期望页数改为不写死数字、curl 示例去尾斜杠、新增 CSP 配置 FAQ；CHANGELOG 补 1.8.1/1.8.2 compare 链接；apply-template.md navigation 示例补必填字段 `isContentType`、home 模块数 4→6；Giscus 口径统一"4 必填 + 1 可选"；anvil-update-codes 技能措辞对齐 frontmatter 时代；seo.md "v1.5–v1.8 资产"章节移到"下一步"之前；3 处注释从 legacy 路径 `src/content/<locale>/` 更正为 `src/content/wiki/<locale>/`。

## [1.8.2] — 2026-08-15

### Fixed
- **Lighthouse a11y 100 restored** (regression introduced by v1.5–v1.8 components, caught by a full re-test): small brand-orange text on tinted backgrounds (gameVersion badge, Quick Answer label, BossStatCard labels, codes table headers, article tag chips) now uses foreground color while keeping brand icons/borders; CodeBlock copy button's accessible name no longer mismatches its visible text.
- **`pnpm check-config` deployment domain gate**: errors when the effective SITE_URL host (env > wrangler.toml) ≠ `site.ts` domain — the wrangler.toml trap that caught the first real fork user is now machine-blocked.
- LandingLayout unused-catch lint warning cleared (lint fully clean).

### Fixed (v1.8.1)
- **Inline video placement** (from real-project dogfooding): new `<Video id title>` MDX component renders a YouTube player wherever the author places it in the body; the frontmatter `videos` array becomes the structured-data registry (VideoObject JSON-LD) + bottom fallback, with inline IDs auto-deduped from the fallback. Player core extracted to a shared `LazyYouTube` (event-delegation script — no more per-instance duplication; keyboard accessible; broken-thumbnail fallback to a plain link where i.ytimg.com is unreachable, e.g. mainland China).
- Article layout: bottom video section moved up to right after the body; Comments moved to the very end (body → videos → gallery → tags → related → prev/next → feedback → comments → sponsor).
- i18n: "On this page" (TOC) and "Quick Answer" hardcoded English now read from locale JSON (en/ja).

## [1.8.0] — 2026-08-15

**AnvilWiki v1.8 — AI 原生内容生产 + 新鲜度管道:第一性原理路线落地(技能分发、codes 数据结构、定时审计、选品工作流)。**

### Added
- **`.agent/skills/` ships with the template** (Agent Skills open standard — Claude Code / ZCode / Codex / Cursor auto-discover): `anvil-new-article` (any source material → build-passing MDX), `anvil-update-codes` (apply new/expired codes incl. multilingual sync), `anvil-refresh` (freshness audit report). Plus a "Conversational Content Authoring" section in AGENTS.md as the zero-install fallback — fork users generate pages by just talking to their AI tool, scripts become the verification backend (`check-content` + `build`).
- **Structured `codes` frontmatter**: `{code, reward, status, expiryDate, source}` array → auto-rendered CodesTable (Active section with one-click-copy CodeBlocks + freshness labels; Expired table kept for long-tail "is X still working" queries) + localized 4-question FAQPage JSON-LD. Demo codes articles (en/ja) migrated.
- **`pnpm refresh-audit`**: deterministic freshness engine (codes pages unverified >7d = P0, stale categories >90d = P1) — markdown report, no LLM, no mutations.
- **`content-pipeline.yml`**: weekly cron workflow that runs the audit and files a tracking issue. Never mutates content — fixing stays human/AI-gated.
- **`docs/game-selection.md`**: the fork-user funnel the template was missing — game selection (4-layer scoring incl. Trends demand validation + SERP gap check + two-source rule), then "first-day 10 pages" (codes → beginner guide → bosses → tier list) to compress the 2-8 week golden window.

## [1.7.0] — 2026-08-15

**AnvilWiki v1.7 — 内容表达力二期 + E-E-A-T:画廊、作者体系、联盟链接与内容 lint。**

### Added
- **Image gallery + lightbox**: `gallery` frontmatter (image/caption/alt) renders a thumbnail grid below the article body with a native `<dialog>` lightbox (prev/next/ESC/backdrop close). Each image emits ImageObject JSON-LD (Google Images eligibility). Thumbnails via Astro Image (WebP/srcset).
- **Author system**: `src/config/authors.ts` registry — registered authors link out from the article byline and upgrade Article JSON-LD author from Organization to **Person** (with `sameAs` knowledge-graph signal). Bare `author:` names keep working unchanged.
- **`<AffiliateLink>` MDX component**: affiliate/outbound CTA card with `rel="sponsored nofollow noopener"` baked in — an SEO-compliant second monetization channel (Steam links, game passes). Zero JS, no env gating (it's content, not infrastructure).
- **`pnpm check-content`**: content lint — no H1 in body, heading level skips, images without alt text, internal links with trailing slashes. Exits 1, CI-ready.

### Changed
- Demo: Stormcaller article now carries a gallery + named author; beginner guide demonstrates `<AffiliateLink>`; fixed a duplicate "What to Do Next" link.

## [1.6.0] — 2026-08-15

**AnvilWiki v1.6 — 创作者维护工具 + 部署自动化:翻译覆盖率、内链审计、一键初始化 workflow。**

### Added
- **`pnpm check-i18n`**: translation coverage report — missing articles & UI keys per locale vs English (`--strict` to gate CI). Wired into CI as a report step.
- **`pnpm check-links`**: internal-link audit over the built `dist/` — catches renamed-slug body links, homepage JSON links to unwritten articles, and locale links to pages that don't exist. Exits 1 on any broken link; wired into CI.
- **"Initialize AnvilWiki" workflow** (`.github/workflows/setup.yml`): fork → Actions → Run once with your domain — resets `wrangler.toml [vars]`, removes the project landing page, opens a review PR.
- **Cloudflare Web Analytics** env gating (`PUBLIC_CF_BEACON_TOKEN`): cookieless beacon, injected directly (no consent gate), empty = zero JS.
- **`docs/staying-up-to-date.md`**: how to merge upstream after forking (three-layer merge matrix), SemVer compatibility promises, post-sync checklist.
- **apply-template content scaffolding**: after clearing demo content, one schema-valid starter article is generated per chosen category.
- **README growth pack**: AnvilWiki vs Fandom vs DIY comparison table, suggested repo topics, and a "built a site? add it to the Showcase" PR invitation.

### Fixed
- Article tag links on English-fallback pages now point at the served locale's tag pages (was: requested locale → 404).
- Tag pages: hreflang alternates and the language switcher only offer locales where the tag actually exists (tag pages don't fall back).
- Demo content dead links: `/guides/fastest-leveling`, `/updates`, `/guides/video-walkthroughs` (caught by the new check-links on its first run).

## [1.5.0] — 2026-08-15

**AnvilWiki v1.5 — 内链 + 时效性 + 表达力:标签系统、版本号、最近更新页、MDX 组件与草稿流。**

### Added
- **Tag system landing pages**: `/tags` (per-locale cloud) + `/tags/<tag>` aggregation pages; article-page tags are now clickable links; tag pages carry ItemList + Breadcrumb JSON-LD and land in the sitemap with hreflang. No English fallback (list accuracy rule).
- **`gameVersion` frontmatter**: optional badge on the article header ("applies to v2.5") — freshness / E-E-A-T signal for fast-patching games. Demo articles tagged.
- **`/recent` page** (all locales): full recently-updated listing, feeding "patch notes"-style queries; pairs with sitemap lastmod.
- **`Callout` MDX component** (`~/components/mdx/Callout.astro`): info/tip/warn/danger callout boxes, zero JS.
- **`Accordion` MDX component** (`~/components/mdx/Accordion.astro`): native `<details>` collapsible panels, zero JS.
- **Draft mechanism**: `draft: true` frontmatter — visible in `pnpm dev`, fully excluded from production build (pages, lists, recent, related, hreflang, sitemap). `pnpm new-post` asks.
- **VideoObject JSON-LD**: one per `videos` frontmatter entry — Google Video search eligibility.
- **404 page recovery**: Pagefind search trigger + category entry points instead of a bare "back home".
- **Sponsor card (env-gated)**: `PUBLIC_SPONSOR_URL` / `PUBLIC_SPONSOR_IMAGE_URL` — empty = renders nothing (same contract as AdSense/Giscus). Plus `.github/FUNDING.yml`.
- **README fork warning**: wrangler.toml sole-source-of-truth warning surfaced next to the deploy button; `apply-template` also resets the new sponsor vars.

## [1.4.0] — 2026-08-15

**AnvilWiki v1.4 — 官网国际化版:中文官网 + 微信交流群 + demo 双向入口。**

### Added
- **Chinese landing page (`/zh/landing`)**: full bilingual landing — every section localized (hero, features, comparison table, showcase, docs, CTA), EN ↔ 中文 toggle, hreflang alternates (x-default → English). The landing speaks for the PROJECT, so it ships its own en/zh pair independent of the demo game's en/ja content locales.
- **Locale auto-detection**: visiting `/landing` with a Chinese browser language auto-redirects to `/zh/landing` (client-side, pre-render, zero runtime cost). Manual toggles are remembered in localStorage and always win.
- **WeChat community group**: QR-code card on both landing pages + README (Chinese & English sections) — "scan to add the maintainer and join the discussion group". Image optimized 952×1374 PNG → 480×693 JPG (44 KB).
- **Demo → landing entry**: hammer icon in the demo site header (desktop) + "AnvilWiki Template" link in the mobile menu, gated by `landingLinkEnabled` in `src/config/project.ts` — `apply-template` flips the flag when it removes the landing pages, so the entry never dead-links.
- **Maintainer attribution**: footer on both landing pages and README — 由 PNG 部落团队主理人 袁锐钦 开源 / "Open-sourced by 袁锐钦 (Yuan Ruiqin), lead of the PNGTRIBE team".

### Changed
- Landing announcement bar is now driven by a `PROJECT_VERSION` constant (kept in sync with package.json) — no more stale hand-written version strings.

## [1.3.0] — 2026-08-15

**AnvilWiki v1.3 — 审计清零版:未完成清单全部落地(codes 范式 + 阅读体验全家桶 + fork 工具链)。**

The final batch of the 2026-08 expert-audit backlog: a complete codes-content paradigm (the #1 traffic entry for game wikis), a full reading-experience suite, and fork-user tooling (locale scaffolding, homepage presets, schema validation).

### Added
- **Codes content paradigm**: `CodeBlock.astro` one-tap copy component + a complete demo codes article (en/ja) — 5 copyable codes, expiry table, "how to redeem" question-style H2s. Codes pages are the highest-traffic wiki entry; the template now ships a reference implementation.
- **Stale-content notice**: articles in time-sensitive categories (bosses / tier-list) older than 90 days automatically show a "possibly outdated" banner (pure `isPossiblyOutdated()` function).
- **Reading-experience suite on articles**: prev/next navigation within a category, reading-time estimate (CJK-adapted), top-edge reading progress bar, Quick Answer copy button, "was this helpful?" feedback, related lazy-loaded videos (`videos` frontmatter, YouTube IDs), print stylesheet (`@media print` strips chrome/ads), and drop-rate `StatBar` visualization component (used in the demo boss guide).
- **AMOLED black theme**: theme toggle now cycles light → dark → pure-black (`html.dark.black`, battery-saving surfaces for OLED phones), persisted + no-FOUC.
- **`pnpm new-locale`**: scaffolds a new language end-to-end (routing.ts + ui.ts + locale JSON clone + content dir) — the 4-place sync that was error-prone by hand.
- **Homepage presets in `apply-template`**: codes-focused / guides-focused / keep-demo skeletons generated from your game name and categories, instead of hand-editing a 270-line demo JSON.
- **`docs/home.schema.json`**: JSON Schema for the locale `home` namespace (displayType enum enforced); `$schema` refs wired into en/ja JSON for VS Code validation.
- **Landing page**: real demo screenshots (desktop home, boss article, mobile) replace skeleton placeholders; announcement bar; "Deploy to Cloudflare" button and `/landing` badge in README.
- **Mobile search entry**: prominent Search item at the top of the mobile menu (readers don't know Cmd+K).
- **i18n smoke tests**: 6 regression tests guarding against hardcoded-locale arrays in routes (the v1.1.0 bug class).

### Changed
- **README repositioned**: tagline and feature list now lead with "100% ad revenue yours"; feature list rebuilt to cover all shipped capabilities.
- **`apply-template` theme rewrite is line-based**: replaces only the 6 `--brand*` variable lines (tolerates custom vars/indentation in globals.css — the old whole-block regex silently broke on user edits).
- **`apply-template` resets `wrangler.toml [vars]`**: forks no longer risk shipping the demo site's Giscus config (SITE_URL set to their domain, Giscus values blanked).
- `new-post` scaffold now guides AI-Overview-friendly writing (question-shaped H2s, 40–60-word direct answers, summary field).
- `organizationJsonLd` emits `sameAs` (configurable in site.ts) for knowledge-graph entity association.
- docs/seo.md gains an "AI search era" chapter (what's built-in + 5 writing rules); content-format.md documents all frontmatter fields and the MDX components (`CodeBlock` / `StatBar`) + patch-notes paradigm.

### Fixed
- `migration-from-nextjs.md` now carries an honesty disclaimer (estimates not battle-tested).

## [1.2.0] — 2026-08-15

**AnvilWiki v1.2 — 专家团审计落地版:项目官网 + 阅读体验 + AI 搜索卡位 + 隐私合规。**

This release lands the findings of a 4-expert audit (SEO/growth · developer experience · reader UX · competitive analysis): a project landing page, wiki-grade reading infrastructure (scrollspy, boss data cards, mobile fixes), AI-search visibility (llms.txt, RSS), and consent-gated analytics.

### Added
- **Project landing page (`/landing`)**: 7-section marketing page introducing the AnvilWiki template itself (Hero with "100% ad revenue" positioning · Lighthouse proof bar · feature grid · comparison table vs Fandom/Starlight/DIY · showcase · docs entry · final CTA). Self-contained in `src/components/landing/` + `src/config/landing.ts`. `apply-template` CLI removes it automatically for fork users (`--keep-landing` to keep).
- **RSS feed (`/rss.xml`)**: default-locale articles, newest first, capped at 50, excludes `noindex`. `<link rel="alternate">` auto-discovery in `BaseLayout`. Uses the already-installed `@astrojs/rss`.
- **llms.txt (`/llms.txt`)**: Markdown site index for AI crawlers (ChatGPT/Perplexity/Claude), generated at build time from the content collection.
- **TOC scrollspy**: the in-view section's TOC link is highlighted while scrolling (pure IntersectionObserver, zero framework runtime).
- **Share button on articles**: native `navigator.share` sheet with clipboard fallback; labels via locale JSON (en/ja).
- **Back-to-top button**: appears after 600px of scroll on article pages.
- **Boss stat card**: optional structured `boss` frontmatter object (hp / weakness / resistant / location / recommendedLevel) rendered as a scannable data card above the article body (`BossStatCard.astro`). Demo boss guides filled in (en + ja).
- **`pnpm check-config`**: cross-validates nav-key / locale / displayType three-place consistency (AGENTS.md rules #4–#5) that `pnpm build` does not enforce.
- **Cookie consent (consent-gated tracking)**: GA / AdSense are no longer injected statically — they load only after the visitor accepts. Choice persists in localStorage; declining means trackers never load. Banner only renders when tracking env vars are set (zero-JS contract unchanged).
- Related-articles cards now show the description (line-clamp-2).

### Changed
- **Ads system rebuilt as Google AdSense-only**. Removed the iframe isolation ad setup (`public/ads/*.html`, `AdBanner.astro`, 7 `PUBLIC_AD_*` env vars) in favor of a streamlined AdSense integration. Ads now use 3 positions (Sticky / Sidebar / InContent), each an `<AdSenseSlot position="...">` component gated on `PUBLIC_ADSENSE_CLIENT` + one slot ID env var. The Sticky banner keeps its dismiss button + localStorage logic. Empty env = no ads rendered (Lighthouse 4×100 contract preserved). See PRD §10 for details.
- **Sticky banner is desktop-only by default** (`hidden md:block`): a 320×50 strip under the header permanently eats ~16% of a phone's first screen — a proven bounce driver. Remove the class to re-enable mobile.
- **sitemap `<lastmod>` injection**: article/list URLs now carry `lastModified ?? date` from frontmatter (the only sitemap field Google trusts for crawl scheduling).
- **Static asset caching**: `/_astro/*` served with `Cache-Control: public, max-age=31536000, immutable`.
- Mobile menu now includes the language switcher (was navigation-only — non-English readers couldn't switch on phones).

### Fixed
- **Third-locale forks fully 404**: five `getStaticPaths` implementations hardcoded `['ja']` while the CLI accepts any locale list — adding a 3rd language killed every route. All now derive from the `locales` array in `routing.ts`.
- **SearchAction pointed at a nonexistent `/search` route** (Pagefind is a client-side modal) — removed from `websiteJsonLd()`.
- **`noindex` frontmatter was never wired up** — now emits `<meta name="robots" content="noindex, nofollow">` via `BaseLayout`.
- **Cover-image docs contradicted the schema**: docs said "path under `/public`", but the Zod `image()` helper expects a path relative to the MDX (Astro Image pipeline). Docs unified.
- **Node version docs said 20** — pnpm 11 requires ≥22.13. CONTRIBUTING.md / deployment.md now say 22.
- **RSS links 404'd**: `@astrojs/rss` appends a trailing slash to relative links, but this site uses `trailingSlash: 'never'` — now passed absolute URLs.
- **GFM tables overflowed on mobile**: `.prose table` is now a scrollable block site-wide.

### Removed
- `public/ads/` directory (6 standalone ad HTML files) and `src/components/ads/AdBanner.astro` (iframe wrapper component).
- 7 `PUBLIC_AD_*` env vars (`PUBLIC_AD_MOBILE_320X50`, `PUBLIC_AD_SIDEBAR_160X300/600`, `PUBLIC_AD_BANNER_300X250/728X90/468X60`, `PUBLIC_AD_NATIVE_BANNER`).

## [1.1.0] — 2026-08-14

**AnvilWiki v1.1 — SEO & E-E-A-T 增强版。**

This release adds AI-Overview-oriented SEO features (TOC, Quick Answer, author byline, VideoGame JSON-LD) and broadens ad support (Google AdSense alongside the iframe ad isolation). Includes a round of naming normalization to keep config/locales schema generic (no demo-game-specific terms).

### Added
- **Article TOC**: Auto-generated table of contents from H2/H3 headings. Sticky on desktop, collapsible `<details>` on mobile (`TableOfContents.astro`).
- **Quick Answer summary block**: Optional `summary` frontmatter field rendered as a callout above the article body — optimized for AI Overviews and featured snippets.
- **Article author byline**: Optional `author` frontmatter field (falls back to `site.defaultAuthor`). E-E-A-T signal.
- **VideoGame JSON-LD**: Injected on the homepage for game entity recognition (`videoGameJsonLd()` in `seo.ts`).
- **Contact page**: New legal page at `/contact` with community links. E-E-A-T trust signal.
- **Google AdSense support**: `AdSenseSlot.astro` component + `PUBLIC_ADSENSE_CLIENT` env var. Coexists with the iframe ad isolation setup.

### Changed
- Homepage `displayType` enum renamed to generic names (`code-cards`→`badge-list`, etc.).
- CSS theme variable renamed: `--nav-theme` → `--brand`.
- Homepage JSON field names renamed (`eyebrow`→`badge`, `primaryCta`→`ctaPrimary`, etc.).
- Demo boss renamed: `gelum`→`emberfang`, `pyra`→`stormcaller`.
- `skinning.md` → `apply-template.md` (restructured as file-organized config reference).
- Ad HTML templates: ad network domain changed to placeholder.
- SEO docs: all knowledge claims cite public authoritative sources.

## [1.0.0] — 2026-08-13

**AnvilWiki v1.0 — 正式发布 / First stable release.**

This release covers everything since v0.2.0: the full PRD roadmap (v1.1–v2.0) is now ✅, the demo site ships Lighthouse 4×100, and optional features (search, ads, comments, image optimization, apply-template CLI) are all production-ready.

### Added
- **Comments system (Giscus, opt-in)**: `Comments.astro` component, env-gated (default off = zero JS, preserves Lighthouse 4×100). Official `<script async data-loading="lazy">` + dual MutationObserver dark-mode sync via postMessage. pathname mapping → different locales get independent threads. `data-lang` follows page locale. See `docs/comments.md`.
- Image `decoding="async"` + explicit `width`/`height` to prevent CLS (ListPage covers, VideoSection thumbnails)
- FAQ accessibility: `aria-expanded` sync on toggle + `data-faq-group` container
- WikiSidebar now visible on tablet (md breakpoint, was lg-only)
- Migration cost breakdown in `docs/migration-from-nextjs.md` (2-hour estimate per site)

### Changed
- PRD status updated: "设计中 · 待 review" → "已实现"
- PRD §14.2: v1.1 (frontmatter migration guide) marked as done
- PRD §14.2: v1.4 (Giscus comments) marked as done — `Comments.astro` env-gated, default off
- AGENTS.md: Hard Rule 9 now requires `SITE_URL` to include `https://` protocol (bare domain fails Astro build with `Invalid url`)
- AGENTS.md: added Hard Rule 11 (comments env-empty = null render contract)
- AGENTS.md: added Hard Rule 12 (`wrangler.toml` 接管 Cloudflare Pages env — dashboard env vars ignored when this file exists)
- Demo `home.hero.videoId` cleared (was placeholder)

### Fixed
- **Cloudflare Pages env injection**: `wrangler.toml` was missing the `[vars]` section, so the build process received ZERO env vars (including `SITE_URL` and all `PUBLIC_GISCUS_*`). Root cause: when `wrangler.toml` exists for a Pages project, it becomes the sole source of truth and the dashboard's "Environment variables" UI is ignored ([Cloudflare docs](https://developers.cloudflare.com/pages/functions/wrangler-configuration/)). Fix: declare all build-time env vars in `[vars]`. This bug was previously masked because `process.env.SITE_URL || 'https://...'` fallback in `astro.config.ts` covered for the missing env.
- **`SITE_URL` protocol requirement**: now enforced — bare domain `anvilwiki.pages.dev` fails Astro build with `Invalid url`. `.env.example` was already correct (`https://...`), but the Cloudflare dashboard config had a bare domain. Documented in AGENTS.md Hard Rule 9 + `docs/deployment.md`.

## [0.2.0] — 2026-08-12

### Added
- `scripts/check-sitemap.ts` — verifies every sitemap URL returns 200
- `scripts/new-post.ts` — interactive MDX article scaffold
- `docs/content-format.md` — frontmatter format spec + migration guide from JS metadata format
- ESLint flat config (`eslint.config.js`) + Prettier config (`.prettierrc` + `.prettierignore`)
- `VideoSection` component — lazy-loaded YouTube embed (zero JS until click)
- `WikiSidebar` component — dynamic article navigation (auto-generated from MDX files)
- `TrendingNow` component — horizontal scroll-snap card row
- `InContentAd` component — page-internal ad slot
- Ad integration: `StickyBanner` in LocaleLayout, `SidebarAd` in WikiSidebar, `InContentAd` in ArticlePage
- Google Analytics + Search Console verification injection (env-var gated)
- CI workflow (`.github/workflows/ci.yml`) — lint + typecheck + build on every PR
- Issue templates (bug report + feature request) and PR template
- `CONTRIBUTING.md`
- `wrangler.toml` for local Cloudflare preview

## [0.1.0] — 2026-08-11

### Added
- Initial public release
- Astro 5 static site (`output: 'static'`, zero adapter, Cloudflare Pages native)
- Content Layer API + Zod schema for type-safe MDX articles
- i18n: as-needed prefix (English no prefix, others prefixed) with single-article English fallback
- Homepage: 8 JSON-driven modules with 4 displayTypes (badge-list / steps / ranked-grid / labeled-cards)
- SEO: Organization / WebSite / Article / BreadcrumbList / ItemList / FAQPage JSON-LD, hreflang, dynamic sitemap, robots.txt
- Theme: CSS variable theming (4 lines to re-theme) + dark mode with no-FOUC
- Ads: 广告 iframe isolation (6 slots), Sticky 320×50 with dismiss button, env-var gated
- Legal pages: about / privacy-policy / terms-of-service / copyright
- Demo content: fictional "Anvil Quest" game (5 MDX articles, en + ja)
- Docs: PRD (1600+ lines), deployment, apply-template (4-step guide), content-format, seo, ads, migration-from-nextjs
- Build: 27 pages, typecheck 0 errors

[Unreleased]: https://github.com/PNGTRID/AnvilWiki/compare/v2.39.0...HEAD
[2.39.0]: https://github.com/PNGTRID/AnvilWiki/compare/v2.38.0...v2.39.0
[2.38.0]: https://github.com/PNGTRID/AnvilWiki/compare/v2.37.0...v2.38.0
[2.37.0]: https://github.com/PNGTRID/AnvilWiki/compare/v2.36.1...v2.37.0
[2.36.1]: https://github.com/PNGTRID/AnvilWiki/compare/v2.36.0...v2.36.1
[2.36.0]: https://github.com/PNGTRID/AnvilWiki/compare/v2.35.2...v2.36.0
[2.35.2]: https://github.com/PNGTRID/AnvilWiki/compare/v2.35.1...v2.35.2
[2.35.1]: https://github.com/PNGTRID/AnvilWiki/compare/v2.35.0...v2.35.1
[2.35.0]: https://github.com/PNGTRID/AnvilWiki/compare/v2.34.0...v2.35.0
[2.34.0]: https://github.com/PNGTRID/AnvilWiki/compare/v2.33.1...v2.34.0
[2.33.1]: https://github.com/PNGTRID/AnvilWiki/compare/v2.33.0...v2.33.1
[2.33.0]: https://github.com/PNGTRID/AnvilWiki/compare/v2.32.0...v2.33.0
[2.32.0]: https://github.com/PNGTRID/AnvilWiki/compare/v2.31.1...v2.32.0
[2.31.1]: https://github.com/PNGTRID/AnvilWiki/compare/v2.31.0...v2.31.1
[2.31.0]: https://github.com/PNGTRID/AnvilWiki/compare/v2.30.0...v2.31.0
[2.30.0]: https://github.com/PNGTRID/AnvilWiki/compare/v2.29.1...v2.30.0
[2.29.1]: https://github.com/PNGTRID/AnvilWiki/compare/v2.29.0...v2.29.1
[2.29.0]: https://github.com/PNGTRID/AnvilWiki/compare/v2.28.0...v2.29.0
[2.28.0]: https://github.com/PNGTRID/AnvilWiki/compare/v2.27.1...v2.28.0
[2.27.1]: https://github.com/PNGTRID/AnvilWiki/compare/v2.27.0...v2.27.1
[2.27.0]: https://github.com/PNGTRID/AnvilWiki/compare/v2.26.1...v2.27.0
[2.26.1]: https://github.com/PNGTRID/AnvilWiki/compare/v2.26.0...v2.26.1
[2.26.0]: https://github.com/PNGTRID/AnvilWiki/compare/v2.25.1...v2.26.0
[2.25.1]: https://github.com/PNGTRID/AnvilWiki/compare/v2.25.0...v2.25.1
[2.25.0]: https://github.com/PNGTRID/AnvilWiki/compare/v2.24.0...v2.25.0
[2.24.0]: https://github.com/PNGTRID/AnvilWiki/compare/v2.23.0...v2.24.0
[2.23.0]: https://github.com/PNGTRID/AnvilWiki/compare/v2.22.0...v2.23.0
[2.22.0]: https://github.com/PNGTRID/AnvilWiki/compare/v2.21.0...v2.22.0
[2.21.0]: https://github.com/PNGTRID/AnvilWiki/compare/v2.20.0...v2.21.0
[2.20.0]: https://github.com/PNGTRID/AnvilWiki/compare/v2.19.0...v2.20.0
[2.19.0]: https://github.com/PNGTRID/AnvilWiki/compare/v2.18.1...v2.19.0
[2.18.1]: https://github.com/PNGTRID/AnvilWiki/compare/v2.18.0...v2.18.1
[2.18.0]: https://github.com/PNGTRID/AnvilWiki/compare/v2.17.0...v2.18.0
[2.17.0]: https://github.com/PNGTRID/AnvilWiki/compare/v2.16.1...v2.17.0
[2.16.1]: https://github.com/PNGTRID/AnvilWiki/compare/v2.16.0...v2.16.1
[2.16.0]: https://github.com/PNGTRID/AnvilWiki/compare/v2.15.1...v2.16.0
[2.15.1]: https://github.com/PNGTRID/AnvilWiki/compare/v2.15.0...v2.15.1
[2.15.0]: https://github.com/PNGTRID/AnvilWiki/compare/v2.14.1...v2.15.0
[2.14.1]: https://github.com/PNGTRID/AnvilWiki/compare/v2.14.0...v2.14.1
[2.14.0]: https://github.com/PNGTRID/AnvilWiki/compare/v2.13.0...v2.14.0
[2.13.0]: https://github.com/PNGTRID/AnvilWiki/compare/v2.12.0...v2.13.0
[2.12.0]: https://github.com/PNGTRID/AnvilWiki/compare/v2.11.0...v2.12.0
[2.11.0]: https://github.com/PNGTRID/AnvilWiki/compare/v2.10.0...v2.11.0
[2.10.0]: https://github.com/PNGTRID/AnvilWiki/compare/v2.9.0...v2.10.0
[2.9.0]: https://github.com/PNGTRID/AnvilWiki/compare/v2.8.0...v2.9.0
[2.8.0]: https://github.com/PNGTRID/AnvilWiki/compare/v2.7.1...v2.8.0
[2.7.1]: https://github.com/PNGTRID/AnvilWiki/compare/v2.7.0...v2.7.1
[2.7.0]: https://github.com/PNGTRID/AnvilWiki/compare/v2.6.3...v2.7.0
[2.6.3]: https://github.com/PNGTRID/AnvilWiki/compare/v2.6.2...v2.6.3
[2.6.2]: https://github.com/PNGTRID/AnvilWiki/compare/v2.6.1...v2.6.2
[2.6.1]: https://github.com/PNGTRID/AnvilWiki/compare/v2.6.0...v2.6.1
[2.6.0]: https://github.com/PNGTRID/AnvilWiki/compare/v2.5.1...v2.6.0
[2.5.1]: https://github.com/PNGTRID/AnvilWiki/compare/v2.5.0...v2.5.1
[2.5.0]: https://github.com/PNGTRID/AnvilWiki/compare/v2.4.1...v2.5.0
[2.4.1]: https://github.com/PNGTRID/AnvilWiki/compare/v2.4.0...v2.4.1
[2.4.0]: https://github.com/PNGTRID/AnvilWiki/compare/v2.3.1...v2.4.0
[2.3.1]: https://github.com/PNGTRID/AnvilWiki/compare/v2.3.0...v2.3.1
[2.3.0]: https://github.com/PNGTRID/AnvilWiki/compare/v2.2.0...v2.3.0
[2.2.0]: https://github.com/PNGTRID/AnvilWiki/compare/v2.1.1...v2.2.0
[2.1.1]: https://github.com/PNGTRID/AnvilWiki/compare/v2.1.0...v2.1.1
[2.1.0]: https://github.com/PNGTRID/AnvilWiki/compare/v2.0.1...v2.1.0
[2.0.1]: https://github.com/PNGTRID/AnvilWiki/compare/v2.0.0...v2.0.1
[2.0.0]: https://github.com/PNGTRID/AnvilWiki/compare/v1.19.0...v2.0.0
[1.19.0]: https://github.com/PNGTRID/AnvilWiki/compare/v1.18.0...v1.19.0
[1.18.0]: https://github.com/PNGTRID/AnvilWiki/compare/v1.17.1...v1.18.0
[1.17.1]: https://github.com/PNGTRID/AnvilWiki/compare/v1.17.0...v1.17.1
[1.17.0]: https://github.com/PNGTRID/AnvilWiki/compare/v1.16.1...v1.17.0
[1.16.1]: https://github.com/PNGTRID/AnvilWiki/compare/v1.16.0...v1.16.1
[1.16.0]: https://github.com/PNGTRID/AnvilWiki/compare/v1.15.0...v1.16.0
[1.15.0]: https://github.com/PNGTRID/AnvilWiki/compare/v1.14.1...v1.15.0
[1.14.1]: https://github.com/PNGTRID/AnvilWiki/compare/v1.14.0...v1.14.1
[1.14.0]: https://github.com/PNGTRID/AnvilWiki/compare/v1.13.1...v1.14.0
[1.13.1]: https://github.com/PNGTRID/AnvilWiki/compare/v1.13.0...v1.13.1
[1.13.0]: https://github.com/PNGTRID/AnvilWiki/compare/v1.12.1...v1.13.0
[1.12.1]: https://github.com/PNGTRID/AnvilWiki/compare/v1.12.0...v1.12.1
[1.12.0]: https://github.com/PNGTRID/AnvilWiki/compare/v1.11.2...v1.12.0
[1.11.2]: https://github.com/PNGTRID/AnvilWiki/compare/v1.11.1...v1.11.2
[1.11.1]: https://github.com/PNGTRID/AnvilWiki/compare/v1.11.0...v1.11.1
[1.11.0]: https://github.com/PNGTRID/AnvilWiki/compare/v1.10.0...v1.11.0
[1.10.0]: https://github.com/PNGTRID/AnvilWiki/compare/v1.9.0...v1.10.0
[1.9.0]: https://github.com/PNGTRID/AnvilWiki/compare/v1.8.2...v1.9.0
[1.8.2]: https://github.com/PNGTRID/AnvilWiki/compare/v1.8.1...v1.8.2
[1.8.1]: https://github.com/PNGTRID/AnvilWiki/compare/v1.8.0...v1.8.1
[1.8.0]: https://github.com/PNGTRID/AnvilWiki/compare/v1.7.0...v1.8.0
[1.7.0]: https://github.com/PNGTRID/AnvilWiki/compare/v1.6.0...v1.7.0
[1.6.0]: https://github.com/PNGTRID/AnvilWiki/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/PNGTRID/AnvilWiki/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/PNGTRID/AnvilWiki/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/PNGTRID/AnvilWiki/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/PNGTRID/AnvilWiki/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/PNGTRID/AnvilWiki/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/PNGTRID/AnvilWiki/compare/v0.2.0...v1.0.0
[0.2.0]: https://github.com/PNGTRID/AnvilWiki/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/PNGTRID/AnvilWiki/releases/tag/v0.1.0
