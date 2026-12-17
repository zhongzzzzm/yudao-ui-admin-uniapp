> 所属主文档：[README.md](README.md) ｜ 分卷 2/2 ｜ 类型：分卷附件

## 🔧 快速开始

### 环境要求

- Node.js >= 20
- pnpm（仓库锁定 `pnpm@10.10.0`，`preinstall` 强制只允许 pnpm）
- 微信小程序调试需安装微信开发者工具；打包 App 需 HBuilderX 或云打包

### 安装与启动

```bash
# 安装依赖
pnpm install

# H5 开发（默认端口 9800）
pnpm dev:h5

# 微信小程序开发（构建后自动拉起微信开发者工具）
pnpm dev:mp-weixin

# App 开发
pnpm dev:app
```

`start.sh` 是对上面的封装，会先停掉占用端口的旧实例再启动：

```bash
./start.sh                 # H5 + development
./start.sh h5 test         # H5 + test
./start.sh mp-weixin       # 微信小程序
./start.sh app-android     # Android App
```

> dev 服务可按需由 agent 后台启动用于页面核对，验证后自行停止；人工开发时在终端自行启动 / 重启。改动完成后以 `pnpm lint`、`pnpm type-check` 通过为交付标准。

H5 默认直连 `VITE_SERVER_BASEURL`（`http://localhost:48080/admin-api`，对应本地后端）。需要走 Vite 代理时，把 `env/.env` 里的 `VITE_APP_PROXY_ENABLE` 置为 `true`，请求会转发到 `VITE_SERVER_BASEURL`。

### 构建

```bash
pnpm build:h5          # H5 构建 → dist/build/h5
pnpm build:h5:prod     # H5 + production 环境
pnpm build:mp-weixin   # 微信小程序构建 → dist/build/mp-weixin
pnpm build:app         # App 构建
./build-h5-prod.sh     # 生产构建 + 打包 zip（已有产物时加 --skip-build）
```

`build-h5-prod.sh` 会执行 `pnpm build:h5:prod` 并把 `dist/build/h5` 压成 `~/Downloads/ganfanren-h5.zip`（可用 `--dest=` 指定输出目录或 zip 路径），压缩包内为 `index.html + assets + static`，解压即可部署。

### 微信小程序上传

```bash
pnpm upload:mp-weixin --dry-run                  # 预检，不真正上传
pnpm upload:mp-weixin --version=1.0.1 --desc="修复登录问题"
WECHAT_UPLOAD_PRIVATE_KEY_PATH=/path/private.key pnpm upload:mp-weixin
```

### 代码检查

```bash
pnpm lint        # ESLint（带缓存）
pnpm lint:fix    # 自动修复
pnpm type-check  # vue-tsc 类型检查
```


## ⚙️ 环境配置

环境文件在 `env/` 下，按 mode 叠加：`env/.env` → `.env.development` / `.env.test` / `.env.production`。变量必须以 `VITE_` 开头才能被前端读取。

| 变量 | 说明 |
| --- | --- |
| `VITE_SERVER_BASEURL` | 后端请求地址，默认 `http://localhost:48080/admin-api` |
| `VITE_UPLOAD_BASEURL` | 上传地址 |
| `VITE_STATIC_BASEURL` | 静态资源地址 |
| `VITE_APP_PORT` | H5 开发端口，默认 `9800` |
| `VITE_APP_PROXY_ENABLE` / `VITE_APP_PROXY_PREFIX` | H5 是否走 Vite 代理及代理前缀（`/admin-api`），默认关闭、直连后端 |
| `VITE_AUTH_MODE` | `single` / `double`，默认双 token |
| `VITE_APP_TENANT_ENABLE` | 租户开关（请求携带 `tenant-id`） |
| `VITE_APP_API_ENCRYPT_*` | 接口加解密开关、请求头与 AES key |
| `VITE_UNI_APPID` / `VITE_WX_APPID` | uni-app appid 与微信小程序 appid |
| `VITE_SERVER_BASEURL__WEIXIN_*` | 微信小程序按 `envVersion`（develop / trial / release）使用的专用地址，未配置时回退 `VITE_SERVER_BASEURL` |


## 📌 开发约定

- **不要手改生成文件**：`src/pages.json`、`src/manifest.json` 由插件生成，改 `pages.config.ts` / `manifest.config.ts`；tabbar 改 `src/tabbar/config.ts`。
- **新增分包必须注册**：`vite.config.ts` 的 UniPages `subPackages` 与 `src/pages-*`、`src/api/<域>` 保持一致，当前为 core / system / infra / rpt / tax / fin / bpm / fl。
- **组件按 easycom 前缀放置**（无需 import）：`fg-*` → `src/components/fg-*`，`yd-*` → `src/components/ganfanren-ui/yd-*`，`wd-*` 为 wot-ui，`z-paging` 为分页组件。
- **HTTP 统一走 `@/http/http`**，分页类型来自 `@/http/types`；`src/http/interceptor.ts` 为上游维护代码，避免大改。
- **工作台菜单改 `src/pages/index/menu.json`**，权限标识与后端菜单保持一致。
- **多端兼容**：新页面必须能在 H5、微信小程序与 App 运行，平台差异用 `#ifdef`。
- **上游合并**：不整段 merge / cherry-pick unibest，按 `docs/merge/` 月度计划手动抽取低风险项；tabbar 相关提交一律不合入。
- 注释与 UI 文案用中文；API interface 字段逐个写中文注释；提交信息遵循 conventional commits（husky + commitlint）。


## 📚 相关文档

| 文档 | 内容 |
| --- | --- |
| [`AGENTS.md`](./AGENTS.md) | 移动端分包、HTTP、上游合并等协作约定 |
| [`docs/base/`](./docs/base/) | unibest 上游文档：请求封装、环境变量、i18n、样式、图标等 |
| [`docs/merge/`](./docs/merge/) | 与 unibest 上游的月度合并计划 |
| 仓库根 `ganfanren-docs/README.md` | 全仓文档门户（10-系统知识 / 20-方法与工具 / 30-记录 / 90-规范与模板） |


## 📄 开源协议

本项目基于 [unibest](https://github.com/feige996/unibest)（MIT）二次开发，遵循 [MIT License](./LICENSE)。
