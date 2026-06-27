# AI 职业规划与人生道路建议

这是一个可直接部署的静态单页网站，入口文件为 `index.html`。

## 本地打开

1. 直接双击根目录的 `index.html`。
2. 或者用本地静态服务器打开：

```bash
python -m http.server 4173
```

然后访问 `http://127.0.0.1:4173/`。

## 部署到 Vercel

1. 把整个项目上传到 GitHub。
2. 在 Vercel 新建项目并导入这个仓库。
3. 项目根目录保持默认。
4. 本项目已包含 `vercel.json`，会按静态站点部署根目录的 `index.html`。

## 部署到 GitHub Pages

1. 把仓库推送到 GitHub。
2. 进入仓库 Settings -> Pages。
3. Source 选择 Deploy from a branch。
4. Branch 选择 `main`，目录选择 `/root`。
5. 保存后等待 GitHub Pages 地址生成。

## 部署后如何用手机访问

部署完成后，把生成的网址发到手机，在手机浏览器中打开即可。页面已适配 375px、390px、430px 等常见手机宽度。

## 功能说明

- 所有页面逻辑都在浏览器本地运行。
- 测评记录和报告保存在 `localStorage`。
- 刷新页面后仍可读取已生成的报告。
- 支持中文 / English 切换。
- 不依赖本地 F 盘路径，也不使用 `file:///` 绝对路径。
