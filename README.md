# 我的博客网站

这是一个使用 SvelteKit 构建的个人博客网站，具有现代化的设计和功能。

## 功能特性

- **响应式设计**：适配各种设备屏幕尺寸
- **暗黑模式**：支持主题切换，保护用户眼睛
- **Svelte 5**：使用最新的 Svelte 版本构建
- **Tailwind CSS**：使用 Tailwind CSS 进行样式设计
- **视图过渡动画**：页面切换时的平滑动画效果

## 页面介绍

1. **首页**：网站的入口页面
2. **关于**：关于网站和作者的信息
3. **博客**：博客文章页面，展示文章内容和示例

## 技术栈

- [SvelteKit](https://svelte.dev/docs/kit) - 前端框架
- [Svelte 5](https://svelte.dev/) - 前端组件框架
- [Tailwind CSS](https://tailwindcss.com/) - CSS 框架
- [Vite](https://vitejs.dev/) - 构建工具

## 开发

### 安装依赖

```bash
npm install
```

### 启动开发服务器

```bash
npm run dev

# 或者在新浏览器标签中打开
npm run dev -- --open
```

### 构建生产版本

```bash
npm run build
```

### 预览生产版本

```bash
npm run preview
```

## 项目结构

```
src/
├── lib/
│   ├── components/     # 可复用组件
│   └── assets/         # 静态资源
├── routes/             # 页面路由
│   ├── about/          # 关于页面
│   └── blog/           # 博客页面
├── app.css             # 全局样式
└── app.html            # 应用入口 HTML
```

## 部署

要部署应用，您可能需要为您的目标环境安装一个[适配器](https://svelte.dev/docs/kit/adapters)。
