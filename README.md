# 墨廊 — 画作展示网站

极简留白风格的在线画作展示网站，基于 Vue 3 + Vite + Tailwind CSS 构建，遵守 [UI Skills](https://github.com/ibelick/ui-skills) baseline-ui 规范。

## 在线预览

部署完成后访问：`https://weilv5.github.io/art-gallery/`

## 替换图片

将 `src/data/artworks.js` 中的 `url` 字段替换为你的图片路径：

```js
// 方式一：本地图片（放入 src/assets/）
url: new URL('./assets/my-painting.jpg', import.meta.url).href

// 方式二：外部图片
url: 'https://your-cdn.com/painting.jpg'
```

## 本地开发

```bash
npm install
npm run dev
```

## 构建部署

推送到 `main` 分支后，GitHub Actions 自动构建并部署到 GitHub Pages。

## 项目结构

```
src/
├── App.vue              # 主页面
├── main.js              # 入口
├── style.css            # 全局样式 + Tailwind
├── components/
│   ├── HeaderNav.vue    # 顶部导航
│   └── ArtworkCard.vue  # 画作卡片（悬浮展示简介）
└── data/
    └── artworks.js       # 画作数据（在此替换图片）
```
