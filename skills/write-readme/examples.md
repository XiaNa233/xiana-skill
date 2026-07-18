# README 范例（多形态）

以下展示**同一骨架**在不同项目上的填法。只学结构与密度，勿照抄技术栈。

---

## 1. 桌面 + Web 应用（参考 desk）

要点：多入口用短标签；技术栈带版本；核心依赖写用途。

````markdown
# 百捷字帖

基于 Tauri + React + TypeScript 构建的桌面应用。

## 技术栈

- **前端框架**: React 19.2.0
- **构建工具**: Vite 7.2.4
- **桌面框架**: Tauri 2.x
- **UI 组件库**: shadcn/ui (基于 Radix UI)
- **样式方案**: Tailwind CSS 4.1.17
- **类型系统**: TypeScript 5.9.3

## 核心依赖

- `hanzi-writer`: 汉字笔顺动画
- `pinyin-pro`: 拼音转换
- `jspdf` + `html2canvas`: PDF 导出

## 环境要求

- Node.js 24
- pnpm
- Rust（Tauri 开发构建需要）

## 安装

```bash
pnpm install
```

## 开发

web开发
```bash
pnpm dev
```

桌面开发
```bash
pnpm tauri dev
```

## 构建

```bash
pnpm build
pnpm tauri build
```

## 项目结构

```
.
├── src/           # 前端
├── src-tauri/     # Tauri / Rust
└── package.json
```

## 技术说明

- **路径别名**: `@/` → `src/`
- **状态管理**: React Context

## 代码规范

```bash
pnpm lint
```

## 开发工具推荐

- VS Code + Tauri 扩展 + rust-analyzer
````

---

## 2. 后端 API 服务

要点：技术栈偏语言/框架/存储；「开发」即本地运行；可带迁移。

````markdown
# billing-api

基于 Go + Gin 的计费 HTTP 服务。

## 技术栈

- **语言**: Go 1.22
- **框架**: Gin
- **数据存储**: PostgreSQL 16
- **迁移**: golang-migrate

## 核心依赖

- `pgx`: PostgreSQL 驱动
- `golang-migrate`: 数据库迁移

## 环境要求

- Go 1.22+
- 可访问的 PostgreSQL（或 Docker）

## 安装

```bash
go mod download
```

## 开发

```bash
cp .env.example .env
make migrate-up
go run ./cmd/server
```

## 构建

```bash
go build -o bin/server ./cmd/server
```

## 项目结构

```
.
├── cmd/server/    # 入口
├── internal/      # 业务逻辑
└── migrations/    # SQL 迁移
```

## 技术说明

- **配置**: 环境变量，见 `.env.example`
- **鉴权**: 网关注入的 JWT，服务内只校验 claims

## 代码规范

```bash
golangci-lint run
go test ./...
```
````

---

## 3. 库 / SDK

要点：安装后给最小「使用示例」；构建侧重测试与发布。

````markdown
# pretty-time

格式化相对时间的 TypeScript 小库。

## 技术栈

- **语言**: TypeScript 5.6
- **构建**: tsup
- **测试**: vitest

## 核心依赖

- 无运行时依赖

## 环境要求

- Node.js 18+
- pnpm

## 安装

```bash
pnpm add pretty-time
```

## 使用示例

```ts
import { fromNow } from 'pretty-time'
fromNow(Date.now() - 60_000) // => "1 minute ago"
```

## 开发

```bash
pnpm install
pnpm test
```

## 构建

```bash
pnpm build
```

## 项目结构

```
.
├── src/           # 源码
├── test/          # 测试
└── package.json
```

## 技术说明

- **双包导出**: ESM + CJS（tsup）
````

---

## 4. Docker 优先服务

要点：环境与命令以 Compose 为主；本地语言工具链可降级为可选。

````markdown
# search-stack

基于 Meilisearch + API 的检索服务，本地以 Docker Compose 启动。

## 技术栈

- **检索引擎**: Meilisearch
- **API**: Node.js (Fastify)
- **编排**: Docker Compose

## 核心依赖

- `meilisearch`: 全文检索
- `fastify`: HTTP API

## 环境要求

- Docker / Docker Compose

## 安装

```bash
cp .env.example .env
docker compose pull
```

## 开发

```bash
docker compose up
```

## 构建

```bash
docker compose build
```

## 项目结构

```
.
├── api/                 # API 服务
├── docker-compose.yml   # 本地编排
└── .env.example
```

## 技术说明

- **数据卷**: Meili 数据在 `meili_data` volume
- **端口**: API `7701`，Meili `7700`
````

---

## 结构对照（写的时候自检）

| 信息职责 | 桌面应用 | 后端 | 库 | Docker |
|---|---|---|---|---|
| 一句话 | 形态 + 主技术 | 形态 + 主技术 | 形态 + 主技术 | 形态 + 主技术 |
| 技术栈 | 前端/壳/构建 | 语言/框架/DB | 语言/构建/测试 | 引擎/API/编排 |
| 关键命令 | install / dev / build | download / run / build | add / test / build | compose up / build |
| 常增章节 | 多端标签 | 迁移 | 使用示例 | 端口与卷 |
