# ACGTI

ACGTI（ACG Type Indicator）是一个以 MBTI 四维为底层框架的二次元角色原型测试项目。用户完成情境式题目后，系统会在浏览器本地计算人格维度、匹配 8 类角色原型，并输出唯一命中的角色代码与结果页。

## 当前功能

- 首页、测试页、结果页、角色库、统计页、关于页、赞助页的完整前端闭环。
- 39 道情境式题目，覆盖 E/I、S/N、T/F、J/P 四个维度。
- 8 个角色原型与 110+ 角色数据，支持角色代码、命中概率、稀有度、角色标签和解析文案。
- 结果页支持复制文案、导出 PNG 身份卡、匿名统计上报、可选 MBTI 反馈。
- 多语言文案：简体中文、繁体中文、英文、日文。
- 顶部和底部保留项目入口：官网 `https://official.jxalk.cn`，系统 `https://system.jxalk.cn`。

## 技术栈

- 前端：Vue 3、TypeScript、Vue Router、Vite。
- 构建与类型检查：vue-tsc、Vite。
- 图片导出：html-to-image。
- SEO：`@unhead/vue`。
- 后端运行环境：Cloudflare Pages Functions。
- 数据存储：Cloudflare D1。

## 目录结构

```text
src/
├── components/              # 可复用组件
├── composables/             # useQuiz、useShare、useSeo 等组合式逻辑
├── content/characters/      # 单角色源数据
├── data/                    # 构建后的题库、原型、角色、概率数据
├── i18n/                    # 多语言文案
├── pages/                   # 页面组件
├── router/                  # 路由配置
├── utils/                   # 评分、统计上报、运行时 API、存储工具
├── App.vue                  # 应用外壳
└── main.ts                  # 入口文件

functions/                   # Cloudflare Pages Functions API
migrations/                  # Cloudflare D1 数据库迁移
docs/                        # 项目说明与运维文档
```

## API 接口

前端通过 `src/utils/runtimeApi.ts` 生成运行时接口地址，主要调用 Cloudflare Pages Functions：

- `POST /api/submit-result`：匿名提交测试结果。
- `POST /api/feedback`：提交可选 MBTI 反馈。
- `GET /api/stats/overview`：统计总览。
- `GET /api/stats/archetypes`：原型分布。
- `GET /api/stats/characters`：角色命中排行。
- `GET /api/stats/result`：结果页相关统计。

本地只启动 Vite 时，前端页面可正常浏览和答题；统计 API 需要使用 Cloudflare Pages Functions 环境运行。

## 本地运行

```bash
npm install
npm run dev
```

默认访问：

```text
http://127.0.0.1:5173/
```

构建校验：

```bash
npm run build
```

全栈本地联调（含 Pages Functions + D1）：

```bash
npm run build
npm run dev:pages
```

## 架构图

```mermaid
flowchart TD
  User["用户浏览器"] --> Vue["Vue 3 单页应用"]
  Vue --> Quiz["本地答题与评分引擎"]
  Quiz --> Result["结果页与身份卡导出"]
  Result --> Reporter["匿名统计上报"]
  Reporter --> Pages["Cloudflare Pages Functions"]
  Pages --> D1["Cloudflare D1"]
  Vue --> Stats["统计页"]
  Stats --> Pages
```

## 继续升级线索

- 内容扩展：新增角色、作品分类、隐藏角色、多套题库版本。
- 统计增强：按时间区间筛选、角色趋势、原型变化图、反馈校准面板。
- 产品体验：移动端结果分享优化、结果页主题切换、用户可选的轻量收藏功能。
- 工程治理：补充单元测试、E2E 测试、数据 schema 校验、发布前检查脚本。
- 部署运维：完善 Cloudflare 环境变量、D1 迁移流程、线上监控和回滚说明。

## 开源协议

项目代码基于 Apache-2.0 协议发布。再分发或二次开发时，请保留适用的许可证文本、版权声明和 NOTICE 文件，并对修改内容作出说明。
