# 无名问答

无需注册的匿名问答社区，运行于 Cloudflare Workers + D1。

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/Bob249png/git)

## 功能

- 匿名提问、回答和评论
- 热门、最新、等你回答
- 搜索与话题标签
- 赞同、反对、举报和发布者自删
- 发布频率限制
- 手机与电脑响应式适配
- D1 云数据库，所有访客共享数据
- 无演示帖子，首次上线为空白社区

## 一键部署

点击上方 **Deploy to Cloudflare**，登录 Cloudflare 并确认项目设置。构建过程会自动：

1. 解包 Workers 应用代码；
2. 创建并绑定 D1 数据库；
3. 部署 Worker 和静态网页；
4. 执行数据库迁移建表。

Cloudflare 页面中保留仓库预设的部署命令 `npm run deploy`，不要改成静态站点部署。

部署完成后，Cloudflare 会显示一个类似下面的公网地址：

```text
https://wuming-wenda.<你的-workers子域>.workers.dev
```

## 本地开发

仓库中的 `bundle.tgz.b64` 是完整应用部署包。解包后执行：

```bash
base64 -d bundle.tgz.b64 | tar xz
npm install
npm run dev
```

## 数据说明

提问、回答、评论、投票和举报均保存到 Cloudflare D1；删除密钥只保存在发布者浏览器中。清除浏览器数据后，可能无法继续删除此前发布的内容。
