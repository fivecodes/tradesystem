# Gold Trading App (Simulated)

一个用于演示的“黄金模拟交易”程序：平台提供实时（金价模拟）行情；用户可注册登录后按当前价进行买/卖市价单交易，并查看余额、持仓、盈亏与交易历史。

## Monorepo 结构

- `apps/web/`：Next.js（页面 + API）
- `apps/mobile/`：Expo（React Native）
- `packages/shared/`：共享类型、校验、常量（单位/精度等）
- `packages/db/`：Prisma schema、DB client 封装
- `docs/`：设计与接口文档

## 功能范围（MVP）

- 模拟行情：持续产生 `USD/oz` 金价（tick）并提供最新价查询
- 交易：市价单立即成交（买入/卖出）
- 风控：余额不足禁止买入；持仓不足禁止卖出；可配置手续费
- 资产与历史：余额、持仓、均价、未实现/已实现盈亏、交易流水
- 鉴权：Web（Cookie Session）+ App（Bearer Token）

非目标：限价单/撮合订单簿、杠杆保证金、真实资金通道、KYC。

## 本地开发命令（代码落地后）

以下命令以 `pnpm + Prisma + SQLite` 为默认：

- `pnpm install`：安装依赖
- `cp .env.example .env`：创建根目录环境变量模板
- `cp .env.example apps/web/.env`：创建 Web/API 环境变量（Next.js/Prisma 读取）
- 修改 `apps/web/.env` 中的 `ADMIN_PASSWORD`（至少 8 位）
- `pnpm db:migrate`：初始化 SQLite 与表结构
- `pnpm db:seed-admin`：创建默认管理员（邮箱/口令来自 `.env`）
- `pnpm dev`：启动 Web（含 API）与相关服务
- `pnpm test`：运行测试
- `pnpm lint` / `pnpm format`：静态检查与格式化

## 浏览器验证流程

1. 启动：`pnpm dev`，打开 `http://localhost:3000`
2. 注册普通用户：访问 `/register`，输入邮箱与口令（会自动登录）
3. 交易：访问 `/trade`，查看最新价并下单（买/卖）
4. 管理员：
   - 设置 `ADMIN_EMAIL`/`ADMIN_PASSWORD` 后运行 `pnpm db:seed-admin`
   - 用管理员账号登录后访问 `/admin`，可修改手续费与暂停交易，并查看用户/交易列表

也可以用脚本一键启动（PowerShell）：`powershell -ExecutionPolicy Bypass -File scripts/start-web.ps1`

## 文档入口

- `docs/architecture.md`：架构与数据流
- `docs/data-model.md`：数据模型与计算口径
- `docs/api.md`：API 说明（鉴权/行情/交易/资产/历史）
- `docs/mobile.md`：移动端（Expo）开发与配置
- `docs/config-and-security.md`：配置与安全建议
