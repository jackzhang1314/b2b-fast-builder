# Cloudflare 运行与部署

用于 Cloudflare Workers Static Assets、Pages、D1、Resend、Turnstile、R2、Wrangler、域名和自动部署。Cloudflare 与 Resend 的命令、限制、权限和计费会变化；执行前检索当前官方文档，可用时按需调用 `$cloudflare`。没有该 Skill 时仍按本文和官方资料执行，不因缺少其他 Skill 阻塞，也不凭本文猜最新参数。

第一次配置客户账号、迁移 Nameserver、验证 Resend 发信域名或创建 API Key 时，先读 [账号与域名接入](account-and-domain-onboarding.md)。

完整上线任务必须按 [主动引导上线](guided-launch.md) 检查环境，缺少必要 CLI 时从官方来源自动补齐，不等用户提出安装要求。以下命令均以已确认项目本地 Wrangler 安装且目标账号已授权为前提。

## 1. 固定架构

```text
React 静态预生成 HTML/CSS/JS
        ↓
Cloudflare Workers Static Assets（新项目）
或 Cloudflare Pages（存量项目）

访客提交询盘
        ↓
/api/inquiry Worker 或 Pages Function
        ↓
Turnstile 与字段校验
        ↓
D1 先保存询盘
        ↓
Resend 发送通知
        ↓
D1 更新邮件状态
        ↓
前端跳转 /thank-you/
        ↓
触发一次广告转化事件
```

媒体是独立策略：

- `local`：图片进入静态构建产物。
- `r2`：图片进入 R2，静态 HTML 引用正式媒体 URL。

使用 R2 不会把页面变成动态页面，也不要求 CMS。

## 2. 认证边界

本地交互式环境优先让用户完成一次 Wrangler OAuth：

```bash
npx wrangler login --use-keyring
npx wrangler whoami
```

用户只负责浏览器登录和授权；Agent 不要求用户把 OAuth Token 粘贴进聊天。

先核对当前版本支持的参数。远程环境无法接收 localhost 回调时，支持则使用 `wrangler login --device`，引导客户在工具返回的官方页面确认。系统凭据存储不可用时不得悄悄改为明文并声称安全；选择平台 Secret/已授权连接器等安全方式。`whoami` 用于确认目标账号，不读取或输出 Token。

极速建站默认让客户把权威 DNS 交给自己的 Cloudflare 账号统一管理，但域名仍在原注册商持有和续费。切换前必须核对并迁移现有 DNS 记录；Wrangler 不作为通用 DNS 管理工具，DNS 自动化使用 Cloudflare API 或受控 IaC。

无浏览器的 CI/云端环境使用最小权限的 `CLOUDFLARE_API_TOKEN` 与 `CLOUDFLARE_ACCOUNT_ID`。Token 只进入 CI Secret 或安全环境，不写入提交的环境文件、Skill、日志或前端。

首次未启用 R2、D1 或其他需要账户确认的产品时，用户可能需要完成控制台开通或结算确认。Agent 不能凭空创建账号权限、接受付费条款或取得域名所有权。

## 3. `local` 媒体模式

适用：单站、常规产品图片、无需运行时上传。

流程：

```text
原始图片
→ 校验版权与来源
→ 去除不必要元数据
→ 裁切/压缩/生成 WebP 或 AVIF
→ 规范文件名与 alt
→ 放入 public/assets 或框架约定目录
→ build
→ 随已选 Cloudflare 适配器部署
```

要求：

- 单文件和总文件数必须低于当前选中 Cloudflare 适配器的计划限制。
- 首屏图与列表缩略图使用适合实际展示尺寸的版本。
- 文件名稳定、可读且避免碰撞。
- 不把原始超大摄影文件、视频或大型 PDF 塞进静态部署包。

## 4. `r2` 媒体模式

适用：同一品牌多站共享、大量图片、PDF/视频、大文件或媒体与构建包解耦。

推荐边界：

- 每个客户/品牌一个 Bucket，或有明确隔离规则的命名空间。
- 同一品牌的国家站和小语种站可共享该媒体库。
- 不同客户默认不共用 Bucket，避免权限、迁移和误删除互相影响。
- 生产读取使用客户控制的 `assets.example.com`，不使用 `r2.dev`。
- 对象 key 使用稳定业务路径和版本/hash，覆盖旧对象前考虑缓存与回滚。
- 代码保存对象 key 或正式公共 URL；不要把临时签名上传 URL 写入页面。

代表性自动化命令如下，执行前用当前 Wrangler `--help` 核对：

```bash
npx wrangler r2 bucket create "$R2_BUCKET_NAME"

npx wrangler r2 object put \
  "$R2_BUCKET_NAME/products/yf20/main.webp" \
  --file "./prepared/yf20-main.webp" \
  --content-type "image/webp" \
  --cache-control "public, max-age=31536000, immutable" \
  --remote
```

少量文件可用 Wrangler；批量同步使用经验证的 rclone 或 S3 兼容工具。R2 自定义域名可能需要 Cloudflare REST API、Terraform 或控制台；Agent 只有在用户授权目标账户和 Zone 后才能修改。

本方案没有 CMS，所以无需浏览器上传接口、presigned URL 和 R2 Binding。只有用户明确要求运行时上传时才设计这些能力，并重新评估是否应切换完整 `$b2b-builder`。

## 5. D1 询盘真源

最小表结构：

```sql
CREATE TABLE IF NOT EXISTS inquiries (
  id TEXT PRIMARY KEY,
  submission_key TEXT NOT NULL UNIQUE,
  created_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP,
  name TEXT NOT NULL,
  email TEXT NOT NULL,
  company TEXT,
  phone TEXT,
  country TEXT,
  message TEXT NOT NULL,
  source_url TEXT,
  utm_source TEXT,
  utm_medium TEXT,
  utm_campaign TEXT,
  inquiry_status TEXT NOT NULL DEFAULT 'new',
  email_status TEXT NOT NULL DEFAULT 'pending',
  resend_email_id TEXT,
  retry_count INTEGER NOT NULL DEFAULT 0,
  last_error TEXT,
  updated_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX IF NOT EXISTS idx_inquiries_created_at
ON inquiries(created_at DESC);

CREATE INDEX IF NOT EXISTS idx_inquiries_email_status
ON inquiries(email_status, retry_count);
```

实际字段根据合格询盘定义调整。不要保存没有业务必要的敏感信息；日志默认脱敏。

## 6. 询盘请求顺序

1. 检查 method、origin、content-type 与 body 大小。
2. 校验 Turnstile、honeypot、字段长度和邮箱格式。
3. 使用客户端本次提交生成的 `submission_key` 去重。
4. 生成询盘 ID，先插入 D1，`email_status=pending`。
5. 调用 Resend，使用询盘 ID 派生稳定 Idempotency-Key。
6. 成功记录 `sent` 与 Resend ID；失败记录 `failed`、错误和次数。
7. 只要 D1 已保存，API 返回成功状态、非 PII 的询盘 ID 和 `redirectTo=/thank-you/`；邮件失败进入补发，不把记录删除。
8. 使用 `fetch` 的表单收到成功响应后再执行浏览器跳转；原生表单 POST 可在服务端返回 `303`。校验或 D1 写入失败时不得跳转。

生产项目提供：

- 最近询盘查询。
- `failed`/长期 `pending` 查询。
- 有上限的补发命令或定时 Worker。
- 每日 D1 与邮件发送状态对账。

## 7. 感谢页与广告转化

`/thank-you/` 是独立静态页面，也是询盘转化的确认页：

- 只在 D1 已成功保存询盘后进入；不要在点击提交按钮时提前跳转。
- 页面明确告知“需求已收到”、预计响应方式与下一步，并提供返回产品或首页的入口。
- 设置 `noindex, follow`，不进入 sitemap、主导航或站内搜索结果。
- 表单成功后把唯一询盘 ID 暂存到同源 `sessionStorage`，感谢页读取后向 GTM、Google Ads 或分析工具发送一次事件，再清除已消费标记。
- 使用唯一询盘 ID 作为 `transaction_id` 或等价去重字段；不得把姓名、邮箱、电话、留言等 PII 放进 URL、dataLayer 或广告事件。
- 直接打开感谢页、刷新、后退再前进或重复回放同一询盘，不应再次计为新转化。
- 如果客户只配置“访问该 URL 即转化”的基础规则，也要说明它无法可靠排除手动访问和刷新；生产方案优先使用成功标记与唯一 ID 去重。

## 8. 部署适配器

先读取现有站点契约、Wrangler 配置及目标账号中的资源。生成新站使用 Workers Static Assets，有 Pages 项目或既有 `cloudflare-pages` 契约时继续使用原项目和 D1 绑定。

### A. Workers Static Assets（新项目默认）

使用[静态路由配置](static-seo-contract.md)，将 `main` 指向实际 Worker 入口、`assets.directory` 指向 `./dist`。为询盘处理器在 `d1_databases` 配置它实际读取的绑定名称和数据库 ID。只有客户项目尚无 D1 时才创建数据库，取得 ID 后写入配置并向目标库应用项目迁移。

在对应 Worker 环境保存 `RESEND_API_KEY` 和 `TURNSTILE_SECRET_KEY`。开发时用本地绑定测试，发布时运行项目的 `npm run deploy`，该命令须先通过 `quality` 再执行 `wrangler deploy`。使用 Workers Builds 时可将 Build command 设为 `npm run quality`，Deploy command 设为 `npx wrangler deploy`。[Workers Builds](https://developers.cloudflare.com/workers/ci-cd/builds/configuration/) · [Worker Secrets](https://developers.cloudflare.com/workers/configuration/secrets/)

### B. Pages（存量项目）

保留现有 Pages 项目名、`functions/` 和 `_routes.json`。Git 集成的 Build command 使用 `npm run quality`，输出目录为 `dist`。直接上传时，项目发布命令先通过同一检查，再运行 `wrangler pages deploy dist --project-name "$PAGES_PROJECT_NAME"`。复用客户当前的 D1 和 Pages 环境绑定。[Pages Functions 路由](https://developers.cloudflare.com/pages/functions/routing/) · [Pages 迁移说明](https://developers.cloudflare.com/workers/static-assets/migration-guides/migrate-from-pages/)

Resend Key、Turnstile Secret 写入目标 Worker 或 Pages 的加密 Secret；普通收件地址和已确认的非敏感设置可放 Wrangler 配置。部署前核对 preview 与 production 所需配置名称，实际使用的数据库、收件地址及 Secret 按环境隔离，禁止测试误发生产客户。修改 Secret/Binding 后重新部署，不能只看控制台已保存就认为旧部署生效。

Turnstile 由 Agent 在已授权账户创建/复用，核对正式主机名和测试主机名；公开 Site Key 可进前端，私有 Secret 只进目标 Worker 或 Pages Secret。不在正式网站使用测试密钥，未接通时不静默关闭反垃圾校验。

## 9. Agent 自动化边界

取得授权后，Agent 可以自动：

- 创建/复用 Worker 或 Pages、D1 和可选 R2。
- 执行 migration、上传媒体、写配置和 Secret。
- 构建、部署、查询 D1 和运行 smoke。
- 通过 API 配置已授权域名资源。

仍需用户完成或明确：

- 第一次 Cloudflare/Resend 登录和账户开通。
- 目标账户、域名、收件邮箱和付费范围。
- OAuth 授权或最小权限 Token。
- 最终域名切换与真实收件测试。

自动化脚本必须幂等：重复运行时先读取现状，复用正确资源；不得重复创建 Bucket、数据库、域名记录和 API Key。
