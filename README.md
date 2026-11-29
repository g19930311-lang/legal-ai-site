# 法智助手 · 演示网站（Legal AI）

面向投资人的单页产品演示站，纯静态（HTML/CSS/JS，零构建）。

## 本地预览
直接双击 `index.html`，或用任意静态服务器：
```powershell
# 例：Python 内置服务器（可选）
python -m http.server 8080 -d .
```

## 目录
```
index.html        单页站点（入口）
assets/           图片素材（律师头像、产品界面截图）
.nojekyll         关闭 Jekyll，按原样发布
```

## 部署到 GitHub Pages（长期开发）
1. 将本仓库推送到 GitHub 的一个**公开**仓库（public）。
2. 仓库 Settings → Pages → Build and deployment：
   - Source: **Deploy from a branch**
   - Branch: **main** / 目录: **/ (root)** → Save
3. 约 1 分钟后访问：`https://<用户名>.github.io/<仓库名>/`

> 每次 push 到 `main` 都会自动重新发布，适合长期迭代。

## 更新内容
- 替换 `assets/app.png`（产品界面截图）即可更新展示图。
- 文案与版式集中在 `index.html` 内部的 `<style>` 与各 `<section>`。