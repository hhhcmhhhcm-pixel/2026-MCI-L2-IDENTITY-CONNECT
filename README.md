# 身份通 Identity Connect — V12.1

> 滴灌通 9 通产品的统一登录入口 · 主操作台 · 路由中枢

## Quick Start (本地部署)

```bash
# 1. 安装依赖
npm install

# 2. 构建
npm run build

# 3. 本地运行
npx wrangler pages dev dist --port 3000

# 4. 打开浏览器
open http://localhost:3000
```

## Demo 账号

| 类型 | 账号 | 凭证 |
|------|------|------|
| 发起方 | 13800001234 | 验证码 123456 |
| 参与方 | investor@fund.com | 密码 demo123 |

## 页面路由

| 路径 | 说明 |
|------|------|
| `/` | 登录页 — 9通环形轨道动画 + 信任徽章 |
| `/dashboard` | 主操作台 — Pipeline + Timeline + Deal弹窗 |
| `/settings` | 账户设置 — 个人信息 / 安全 / 通知偏好 / 安全日志 |
| `/notifications` | 通知中心 — 5种通知类型 / 未读筛选 / 一键已读 |
| `/entity-verify` | 机构认证 — 公司信息 + 职位 + 证明材料 |

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/auth/verify-code` | 发送验证码 |
| POST | `/api/auth/register` | 注册新用户 |
| POST | `/api/auth/login` | 登录 |
| POST | `/api/auth/sso-token` | 生成跨通 SSO Token |
| GET | `/api/user/profile` | 获取用户信息 |
| POST | `/api/user/unlock` | 解锁能力（发起方/参与方/机构） |
| POST | `/api/entity/verify` | 认证机构 |
| GET | `/api/deals/initiated` | 获取已发起的机会 |
| GET | `/api/deals/participated` | 获取已参与的机会 |
| GET | `/api/deals/all` | 获取全部关联机会 + Pipeline |

## 项目结构

```
├── src/
│   ├── index.tsx       # 入口：API路由 + 页面路由
│   ├── core.ts         # JWT · 数据模型 · Demo数据 · i18n · 共享组件
│   ├── login.ts        # 登录页（环形轨道动画）
│   ├── dashboard.ts    # 主操作台（Pipeline · Timeline · Modal）
│   └── pages.ts        # 账户设置 · 通知中心 · 机构认证
├── public/static/
│   ├── style.css       # V12.1 设计系统（CSS变量 · 动画 · 响应式）
│   └── favicon.svg     # 品牌图标
├── ecosystem.config.cjs # PM2 配置（开发用）
├── wrangler.jsonc      # Cloudflare Pages 配置
├── vite.config.ts      # Vite 构建配置
├── tsconfig.json       # TypeScript 配置
└── package.json        # 依赖与脚本
```

## 核心概念

- **发起方** — 可发起融资机会，上传经营数据（对应发起通）
- **参与方** — 可浏览、筛选和参与投资机会（对应参与通）
- **机构** — 以机构名义管理投融资机会
- **Pipeline** — 8阶段全生命周期：发起 → 评估 → 风控 → 参与 → 条款 → 合约 → 结算 → 履约
- **SSO** — 点击九通产品卡片，自动获取 Token 后跳转到对应通

## 技术栈

- **Hono** + TypeScript (Cloudflare Pages)
- **Vite** 构建 + **Wrangler** 开发/部署
- **CSS** 自定义设计系统（无 Tailwind 依赖）
- **FontAwesome** 图标 + **Google Fonts** 字体
- **i18n** 中英双语支持（`?lang=en`）

## 部署到 Cloudflare Pages

```bash
# 构建并部署
npm run build
npx wrangler pages deploy dist --project-name your-project-name
```

## NPM Scripts

```bash
npm run build          # Vite 构建
npm run dev            # Vite 开发服务器
npm run dev:sandbox    # Wrangler 本地开发
npm run deploy         # 构建 + 部署到 Cloudflare
```
