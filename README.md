# 宏捷云科技（深圳）有限公司 官网

纯静态网站（HTML + CSS），无需构建，可直接部署到 Vercel。

## 页面
- `/` 首页 · `/about` 关于我们 · `/services` 服务与产品 · `/video` 公司视频 · `/contact` 联系我们

## 部署到 Vercel
1. 在 Vercel 中 “Add New → Project”，导入本 GitHub 仓库。
2. Framework Preset 选 “Other”，Build Command 与 Output Directory 留空。
3. 部署完成后，在 Project → Settings → Domains 添加购买的域名。
4. 绑定域名后，建议补充 `sitemap.xml` 并在 `robots.txt` 中加入 `Sitemap:` 行，然后提交到百度站长平台。

## 修改内容
- 文字直接编辑对应的 `.html` 文件；样式在 `assets/css/style.css`。
- 图片在 `assets/img/`；根目录的原始图片保留作素材。
