# 仓库指南

## 项目结构与模块组织

- `app/` 存放 Next.js 路由、共享 TypeScript 模块和 React 组件。路由入口放在 `app/<route>/page.tsx`，可复用界面组件放在 `app/components/`。
  全局样式以 `app/globals.css` 为唯一入口，按功能物理拆分到 `app/styles/` 下的各文件中，入口仅保留按原级联顺序排列的 `@import` 清单。
- `app/components/WubiApp.tsx` 负责各路由的应用外壳、主题、共享设置、音效与卡顿加练状态；顶栏、页脚与外壳 Hook 位于 `app/components/shell/`（`AppHeader.tsx`、`AppFooter.tsx`、`useAppSettings.ts`、`useHesitationPractice.ts` 和 `useKeySound.ts`），通用离开保护与跨窗口数据同步 Hook 位于 `app/components/hooks/`（`useLeaveGuards.ts`、`useLocalDataSync.ts`、`useLocalDateKey.ts`）；文章测速、字码挑战、五笔查码、本地成绩和设置页面分别位于 `app/components/views/` 下的 `TypingView.tsx`、`ChallengeView.tsx`、`LookupView.tsx`、`HistoryView.tsx` 和 `SettingsView.tsx`，文章测速的文章库、练习会话、幽灵赛与码长诊断 Hook 位于 `app/components/views/typing/` 下的 `useArticleLibrary.ts`、`useTypingSession.ts`、`useGhostRace.ts` 和 `useTypingDiagnostics.ts`，输入法事件适配与指标展示分别位于同目录的 `TypingInput.tsx` 和 `TypingMetrics.tsx`，练习区与结算区分别位于 `TypingPracticeArea.tsx` 和 `TypingResult.tsx`，文章与常用字选择弹窗、自定义文本模态框及输入复盘分别位于 `ArticlePicker.tsx`、`CommonCharacterPicker.tsx`、`CustomTextModal.tsx` 和 `InputReview.tsx`，`TypingView.tsx` 保留页面组装、实时指标计算与会话协调；训练中心、进阶训练、成绩趋势、周报、按键画像、卡顿热力图与三连练、数据管理、PWA 安装和根级音乐播放器分别拆分在 `TrainingCenter.tsx`、`AdvancedCenter.tsx`、`TrendPanel.tsx`、`WeeklyReportPanel.tsx`、`KeySummary.tsx`、`HesitationHeatmap.tsx`、`HesitationPracticeModal.tsx`、`DataManagement.tsx`、`PwaControl.tsx` 和 `MusicPlayer.tsx`，按键画像图表细拆分位于 `app/components/summary/`（`KeyboardHeatmap.tsx`、`UsageCharts.tsx`），本地音乐导入弹窗位于 `LocalMusicImport.tsx`，桌面宠物组件位于 `PetCompanion.tsx` 与 `PetArt.tsx`。训练中心的计划与到期复习操作分别位于 `training/useTrainingPlan.ts` 和 `training/useDueReviews.ts`，计划、到期队列、每日目标和卡顿队列展示分别位于同目录的 `DailyTrainingPlanCard.tsx`、`DueReviewQueue.tsx`、`DailyGoalCard.tsx` 和 `HesitationQueueCard.tsx`；错题、词组和字根专项界面分别位于 `ReviewPractice.tsx`、`PhrasePractice.tsx` 和 `RootPractice.tsx`，共享编码专项会话位于 `training/CodeDrill.tsx`，进阶练习会话与共享节奏展示位于 `advanced/AdvancedPractice.tsx` 和 `advanced/RhythmSummaryView.tsx`。首次使用引导位于 `FirstUseGuide.tsx`，查码工作区拆分在 `app/components/lookup/`。共享的成绩待保存与未完成练习离开保护位于 `app/components/Ui.tsx`。`WubiApp.tsx` 使用 `next/dynamic` 按当前路由按需加载页面视图。
- `app/storage.ts` 负责存储键、基础本地/会话读写和多键写入失败回滚，不依赖业务模块；`app/practice-schema.ts` 负责业务读取与备份共用的纯校验、文章进度与目标规范化，以及配套默认值和自定义文章构造，不执行存储 I/O；`app/lib.ts` 仅保留旧 API 的兼容导出，应用代码直接引用职责模块；设置读取、文章构造与选择、训练题池、成绩聚合、数据清理 I/O 和时长格式化分别由 `app/settings-store.ts`、`app/article-practice.ts`、`app/training-pools.ts`、`app/practice-statistics.ts`、`app/maintenance-store.ts` 和 `app/format.ts` 负责，业务数据与备份分别由 `app/practice-store.ts` 和 `app/backup.ts` 处理。内容加载与打字指标分别位于 `app/content-loader.ts` 和 `app/typing-metrics.ts`；文章进度按 `articleId` 与 `articleVersion` 联合唯一，身份键与偏好分别在 `app/article-progress.ts` 和 `app/article-preferences.ts`，同版本旧重复记录读取时会按有界规则合并；未记录版本的旧进度保留，但不计入当前正文的完成度与训练推荐。首次引导进度与短测建议分别由 `app/onboarding.ts` 和 `app/onboarding-baseline.ts` 处理。码长教练、幽灵赛、词组专项、自适应处方、间隔复习、卡顿复练、节奏实验、阶段目标、周报、数据维护、备份提醒与输入复盘的纯逻辑分别位于 `app/code-length-coach.ts`、`app/ghost-race.ts`、`app/phrase-training.ts`、`app/training-plan.ts`、`app/spaced-review.ts`、`app/hesitation-practice.ts`、`app/rhythm-lab.ts`、`app/advanced-training.ts`、`app/weekly-report.ts`、`app/data-maintenance.ts`、`app/backup-reminder.ts` 和 `app/input-review.ts`。共享类型、按键统计、音乐目录、本地音乐导入、主题皮肤、桌面宠物、分享卡片和 ChatGPT 授权逻辑分别位于 `app/types.ts`、`app/key-usage.ts`、`app/music.ts`、`app/local-music.ts`、`app/theme.ts`、`app/skin.ts`、`app/pet-events.ts`、`app/share-card.ts` 和 `app/chatgpt-auth.ts`。
- `tests/` 存放 Node 测试套件，测试文件统一命名为 `*.test.mjs`。核心逻辑、卡顿三连练、词组专项、间隔复习、周报、进阶训练、数据维护、文章库、备份提醒和依赖安全分别放在同名的测试套件中；存储、备份、练习状态、设置、PWA、模式校验、构建验证和输入复盘也各有专门套件；内容数据、正文文风、界面契约与构建后 HTML 分别由 `content-data.test.mjs`、`article-style.test.mjs`、`ui-interaction-contract.test.mjs` 和 `rendered-html.test.mjs` 覆盖。跨浏览器无障碍检查脚本位于 `scripts/check-accessibility.mjs`。
- `public/` 存放 PWA 清单、Service Worker、生成的 JSON 数据、图标和离线音频。
- `scripts/` 用于生成常用字与五笔数据，并校验文章语料。300 篇分级文章（短文 120、中篇 105、长文 45、水文 30）的正文是人工语料，存放在 `scripts/article-corpus/`（写作规则见该目录 `README.md`）；`generate-articles.mjs` 只做规范化、契约校验和写出，不再用模板拼装正文。原始数据和许可证位于 `third_party/`；重新分发时必须保留来源与授权信息。
- `worker/`、`db/`、`drizzle/`、`vite.config.ts`、`build/sites-vite-plugin.ts` 和 `.openai/hosting.json` 支撑 Vinext/Sites/Cloudflare 运行环境；当前 D1 与 R2 均未启用，`db/schema.ts` 默认为空，`examples/d1/` 仅保留可选 D1 用法示例。GitHub Pages 静态导出配置位于 `next.config.ts` 和 `.github/workflows/pages.yml`。

文章练习的纯状态转换与结算结果生成分别位于 `app/typing-session.ts` 和 `app/typing-outcome.ts`，事件序列测试位于 `tests/typing-session.test.mjs`。重置练习时必须保留并同步页面可见性，不能将后台状态当作练习统计清空。浏览器操作回归入口为 `scripts/check-browser-regression.mjs`，拆分场景位于 `scripts/browser/`，覆盖说明见 `tests/browser-coverage.md`；与无障碍检查共用 `scripts/browser-test-server.mjs` 启停服务。

## 构建、测试与开发命令

使用 Node.js 26.13 或更高的 26.x 版本，并通过 `npm ci` 按锁文件精确安装依赖。

- `npm run dev`：启动支持热更新的 Vinext 开发服务器。
- `npm run build`：生成 Vinext 生产构建，默认输出到 `dist/`。
- `npm run build:pages`：生成供 GitHub Pages 使用的 Next.js 静态导出，产物位于 `out/`。
- `npm run start`：在本地运行已完成的生产构建。
- `npm run data:generate`：重新生成四组文章文件、文章索引、常用字数据、完整五笔码表及挑战码表。
- `npm test`：运行逻辑与数据测试，构建应用，再验证渲染后的 HTML。
- `npm run lint` 和 `npm run typecheck`：分别执行 ESLint，以及刷新 Next.js 路由类型后的严格 TypeScript 检查。
- `npm run test:a11y`：启动开发服务器并用 Playwright 检查主要路由的键盘、响应式和无障碍行为；需先安装 Chromium、Firefox 和 WebKit 浏览器，不包含在 `npm test` 中。
- `npm run test:browser`：启动开发服务器并运行 Chromium、WebKit 的关键交互回归，需先安装对应浏览器；不包含在 `npm test` 中。`-- --pages` 运行静态导出的离线更新回归，先按 README 构建生产子路径产物。
- `npm run db:generate`：仅在可选的 Drizzle/D1 schema 发生变化时生成迁移。

## 编码风格与命名约定

遵循现有 TypeScript/React 风格：使用两个空格缩进、双引号、分号，并在多行结构末尾保留逗号。组件和类型使用 `PascalCase`，函数与变量使用 `camelCase`，路由目录使用含义明确的 kebab-case。能提升可读性时优先使用 `@/*` 路径别名。仅供浏览器运行的模块必须显式声明 `"use client"`。ESLint 已启用 Next.js Core Web Vitals 和 TypeScript 规则；项目未配置独立格式化工具。

## 测试规范

测试使用 `node:test` 和 `node:assert/strict`。测试名称应描述可观察行为，而非内部实现。根据改动范围，将用例加入最相关的套件：通用计算与幽灵赛放入 `core-logic`，词组、复习、卡顿、周报、进阶与数据维护分别放入 `phrase-training`、`spaced-review`、`hesitation-practice`、`weekly-report`、`advanced-training` 和 `data-maintenance`，文章库与备份提醒分别放入 `article-library` 和 `backup-reminder`，基础存储读写与多键事务放入 `storage`，共享校验与规范化放入 `practice-schema`，备份、练习状态、设置、PWA 和输入复盘分别放入 `backup`、`practice-store`、`settings`、`pwa` 和 `input-review`，依赖安全性、补丁与内容加载分别放入 `dependency-security` 和 `content-loader`。码长、Unicode 字符计数和输入法按键识别需覆盖边界情况；修改界面结构、文案或响应式布局时，同步更新 `ui-interaction-contract`；修改本地存储、备份或 PWA 时，覆盖异常输入、失败回滚、部署子路径及离线回退。不要移除 `next.config.ts` 中基于 `process.cwd()` 的 Turbopack 根目录设置，它用于保证中文路径下的静态构建稳定。修改生成逻辑后必须提交全部重新生成的数据文件，并确认文章长度、标点、唯一性、内部重复及跨文章重复度测试通过。

GitHub Pages 工作流在 PR 和 main 推送时运行全量依赖审计（含开发与构建工具）、lint、类型检查、完整测试、双浏览器操作回归、手机与桌面无障碍检查及生产子路径离线回归；只有 main 推送或 main 手动运行可进入部署。`npm test` 本身不包含 lint 和类型检查，本地交付前需要分别运行三项检查。

## 提交与拉取请求规范

本项目由一人维护。完成相应检查后，默认直接在 `main` 分支提交；需要推送时，直接推送到 `origin/main`。只有维护者明确要求时才创建拉取请求（PR）。

近期提交采用简洁、动作导向的中文标题，例如 `新增…`、`修复…` 和 `优化…`。每个提交只包含一项逻辑完整的改动。拉取请求应说明用户可见影响、列出验证命令、关联相关议题，并为界面改动附上截图。若涉及生成数据、第三方许可、存储结构、PWA 缓存或部署，必须明确说明。严禁提交密钥或本机专用的 `.env*` 配置。

## 临时依赖保护

`npm ci` 的 postinstall 会运行 `scripts/patch-braces.mjs`，为尚无上游修复版的 braces 3.0.3 加入深度限制；版本和源码哈希变化必须人工复核。不得通过跳过安装脚本或删除安全测试来消除失败。上游修复后升级、移除临时补丁，并重新跑全量审计与测试。详见 README 的依赖安全维护。

## 多窗口事务

浏览器的练习持久化操作应使用 `app/practice-transactions.ts` 异步入口，等待保存结果后再更新成功状态。复合操作使用 `app/storage-lock.ts` 的 `withStorageWriteLock` 包裹完整读改写；回调必须同步，不在锁内等待网络或其它异步任务。同步存储核心仅供锁内组合和单元测试使用。读取修复使用带旧值比较的 `repairLocalValue`，不能在读取路径无锁覆盖整份数据。
