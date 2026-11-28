<div align="center">

# 藤 · huaxin

**一棵挂在网上的日本紫藤 —— lyrnox.com 的纯静态视觉小站源码**

![HTML](https://img.shields.io/badge/HTML-E34F26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Canvas 2D](https://img.shields.io/badge/Canvas%202D-000000)
![Web Audio](https://img.shields.io/badge/Web%20Audio-FF6B00)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare%20Workers-F38020?logo=cloudflare&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)

</div>

## 简介

「藤（huaxin）」是 lyrnox.com 的一个**纯静态视觉小站**：一棵程序化绘制的日本紫藤，挂在网页里随风轻摇、落花、飞鸟、有人驻足。

它没有框架、没有构建步骤、没有任何外部请求——CSS/JS 全部内联，图像素材以 base64 内嵌，整站就是 `site/` 目录下的一组静态文件，直接部署在 **Cloudflare Workers** 的静态资源模式（服务名 `home`）上。

## ✨ 功能特性

- **程序化紫藤**：Canvas 2D 实时绘制藤棚式伞形树冠；每次进入以真随机种子生成不同的构图与垂花串数量（约 52–68 串）。
- **动态花串**：垂挂的花串带钟摆式摆动，并随整体微风轻微摇曳。
- **风与风声**：阵风驱动枝叶与花串摆动，叠加 Web Audio 实时合成的风声。
- **飞鸟与鸟鸣**：画面中有飞鸟掠过，远处传来合成的鸟鸣。
- **落花与叶动**：花瓣飘落，并配以叶动的环境声。
- **树下行人**：画面中有驻足、张望的行人。
- **触摸交互**：手指可拨开枝叶，划动可拨乱枝头并打落花瓣。
- **可复现构图**：在 URL 追加 `?seed=123` 可固定随机种子，复现同一画面。
- **无障碍与自适应**：尊重 `prefers-reduced-motion`（减弱动效时只渲染静态一帧），并按设备像素比与竖屏/横屏自动适配画布。
- **零外部依赖**：页面不请求任何外部资源，CSP 因此可以收得很紧。

## 🧱 技术栈 / 架构

- **页面与渲染**：原生 HTML + CSS + JavaScript（无框架），Canvas 2D 图形渲染。
- **音频**：Web Audio API 实时合成环境音（风、叶动、鸟鸣），无需音频文件。
- **素材**：4 张 WebP 图像（树、垂花串、行人 ×2）以 base64 内嵌于 `index.html`。
- **部署**：Cloudflare Workers 静态资源模式（通过 `wrangler` 上传 `site/`，无需自写 Worker 代码）。
- **CI/CD**：GitHub Actions，push 到 `main` 自动执行 `wrangler deploy`。
- **运行时工具**：Node.js + npm，仅用于安装与运行 `wrangler`；站点本身**无构建步骤**。

## 🚀 快速开始 / 构建

站点无构建产物，改页面直接改 `site/` 里的文件即可；下面的命令仅用于本地预览与部署。

本地预览：

```bash
# 纯静态预览（无需安装依赖）—— http://localhost:8080
npm run preview
# 等价于：python3 -m http.server 8080 --directory site

# 或用 wrangler 本地预览，404 / 安全响应头等行为与线上一致
npm install
npm run dev
```

部署：

```bash
# 方式一：推送 main 自动上线（推荐）
# 先在 GitHub 仓库 Settings → Secrets and variables → Actions 中添加：
#   CLOUDFLARE_API_TOKEN  —— Cloudflare API Token（模板选 “Edit Cloudflare Workers”）
#   CLOUDFLARE_ACCOUNT_ID —— Cloudflare 账号 ID
git push origin main

# 方式二：命令行手动部署
npm install
npx wrangler login     # 首次
npm run deploy
```

> 静态资源每个文件都带 ETag 且默认 `must-revalidate`，部署完成后浏览器与边缘节点会自动校验，无需手动清缓存。

## 📂 目录结构

```
huaxin/
├─ site/                         # 网站本体，部署时原样上传
│  ├─ index.html                 # 首页（样式、脚本、图像素材全内嵌）
│  ├─ 404.html                   # 404 页面
│  ├─ favicon.svg
│  ├─ robots.txt
│  └─ _headers                   # 全站安全响应头（CSP 等）
├─ wrangler.toml                 # Cloudflare Workers 部署配置
├─ package.json                  # 预览 / 部署脚本
└─ .github/workflows/deploy.yml  # 推送 main 自动部署
```

## 📄 许可 / 致谢

- 本仓库目前**未包含独立的 LICENSE 文件**；项目为 lyrnox.com（lyrnox · 藤）的个人视觉站点源码。
- 站点的设计、图形与实现归作者所有；如需商用或二次分发，请与作者联系确认授权。
- 部署依赖 [Cloudflare Workers](https://workers.cloudflare.com/) 与 [Wrangler](https://developers.cloudflare.com/workers/wrangler/)。
