# 无名问答

无需注册的匿名问答社区，运行于 Cloudflare Workers + D1。

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/Bob249png/git)

## 功能

- 匿名提问、回答、评论
- 热门、最新、等你回答
- 搜索与话题标签
- 赞同、反对、举报、自删
- 算术安全校验与发布频率限制
- 内容待审与管理后台
- 手机和电脑响应式适配
- D1 云数据库，所有访客共享数据

## 一键部署

点击上方 **Deploy to Cloudflare**，登录 Cloudflare 后确认创建项目。Cloudflare 会从本仓库构建 Worker，并按照 `wrangler.jsonc` 自动创建和绑定 D1 数据库。

也可以在 Cloudflare 控制台选择 **Workers & Pages → Create application → Import a repository**，选择本仓库，部署命令保持：

```bash
npx wrangler deploy
```

部署后访问：

- 社区：Worker 的 `workers.dev` 地址
- 后台：`workers.dev` 地址后加 `/admin`

管理员口令请妥善保存，不要提交到公开仓库。

## 本地开发

```bash
npm install
npm run dev
```

## 数据说明

首次请求时会自动建表；项目不包含演示帖子，网站从空白数据开始。
