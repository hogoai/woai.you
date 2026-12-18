# woai.you

我爱你 · 了解自己，也了解你爱的人。一组中文测试的静态网站，托管在 GitHub Pages。

| 路径 | 内容 |
|---|---|
| `/` | 首页，测试列表 |
| `/sixiang/` | 思想人格测试（10 维 60 题，16 种人格） |

## 部署

推送到 `main` 分支后，`.github/workflows/deploy.yml` 会自动发布到 GitHub Pages。
自定义域名 `woai.you` 在仓库 Settings → Pages 里设置。

## 修改测试

思想人格测试是单个文件 `sixiang/index.html`，题库、人格类型和人物库都是文件里的数据数组。
顶部的 `CONFIG` 里：

- `SITE_URL`：分享海报二维码指向的网址
- `STRIPE_LINK`：留空 = 完整报告免费；填入付款链接即开启付费
