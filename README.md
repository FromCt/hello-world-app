# Hello World App

基于 **React + TypeScript** 的现代前端脚手架，集成 **Ant Design 6**，使用 **Vite 8** 构建。

## 技术栈

| 层 | 技术 |
|-------|-----------|
| 框架 | React 19 |
| 语言 | TypeScript 6 |
| 构建工具 | Vite 8 |
| UI 库 | Ant Design 6 |
| 代码检查 | ESLint 9 + typescript-eslint |

## 快速开始

```bash
# 安装依赖
npm install

# 启动开发服务器（热更新）
npm run dev

# 构建生产版本
npm run build

# 预览生产构建
npm run preview
```

## 部署 — GitHub Pages 静态网站

本工程通过 **GitHub Pages** 托管静态网站，采用手动部署方式，**不依赖 GitHub Actions**，因此不受账单锁定影响。

### 一次性设置

1. 进入仓库 **Settings → Pages**
2. **Source** → `Deploy from a branch`
3. **Branch** → `gh-pages` → `/ (root)`
4. 点击 **Save**

等待约 1 分钟后，网站即可访问：
```
https://fromct.github.io/hello-world-app/
```

### 发布新版本

```bash
# 1. 构建生产版本
npm run build

# 2. 将 dist/ 推送到 gh-pages 分支
npm run deploy
```

> `npm run deploy` 使用 [gh-pages](https://github.com/tschaub/gh-pages) 将 `dist/` 目录推送到 `gh-pages` 分支。该过程**不经过 GitHub Actions**，即使 Actions 被锁定也能正常发布。

### 自定义部署路径

如果网站托管在不同子路径下，可以在构建时指定 base：

```bash
npm run build -- --base '/your-repo-name/'
```

`vite.config.ts` 默认使用 `base: "./"`（相对路径），可适配任意子路径部署。

## 项目结构

```
hello-world-app/
├── src/
│   ├── App.tsx          # 根组件 — Hello World 页面
│   ├── main.tsx         # 入口文件
│   ├── App.css
│   └── index.css
├── dist/                # 生产构建输出目录
├── index.html
├── vite.config.ts       # Vite 配置
├── tsconfig.json        # TypeScript 项目引用
└── package.json
```

## 可用命令

| 命令 | 说明 |
|---------|------|
| `npm run dev` | 启动开发服务器（热更新） |
| `npm run build` | 构建生产版本（输出到 `dist/`） |
| `npm run preview` | 本地预览生产构建 |
| `npm run deploy` | 推送 `dist/` 到 `gh-pages` 分支，发布 GitHub Pages |
| `npm run lint` | 运行 ESLint 代码检查 |

## 特性

- ⚡ **Vite 8** — 极速开发体验与热更新
- 🦞 React 19 — 启用 Strict Mode
- 🎨 Ant Design 6 — 企业级 UI 组件库
- 🔷 TypeScript 6 — 完整的类型安全
- 📦 GitHub Pages — 静态网站托管，不依赖 CI

## License

MIT
