# Codefolio - 编程作品展示与管理网页

一个基于 Vue 3、Vite 和 Element Plus 构建的编程作品展示与管理前端项目。项目提供现代化控制台界面，用于管理个人编程作品、技术标签、访问统计、GitHub 仓库导入和作品预览。

## 功能特性

- 现代化作品管理控制台
- 作品统计概览：作品总数、在线作品、GitHub Stars、访问量
- 作品列表管理：搜索、状态筛选、技术栈筛选、精选筛选
- 新建作品、查看详情、编辑入口、删除作品
- 按指定 GitHub 用户名拉取公开仓库并导入为作品草稿
- 技术标签统计页
- 访问统计页
- 系统展示设置页
- 作品站预览抽屉
- 响应式布局适配

## 技术栈

- Vue 3
- Vite
- Element Plus
- Element Plus Icons
- CSS3

## 本地运行

安装依赖：

```bash
npm install
```

启动开发服务器：

```bash
npm run dev
```

默认访问地址：

```text
http://127.0.0.1:5173/
```

如果 5173 端口被占用，Vite 会自动切换到其他端口。

## 构建生产版本

```bash
npm run build
```

构建产物会输出到 `dist/` 目录。

## 预览生产构建

```bash
npm run preview
```

## GitHub 导入说明

在页面中点击 `导入 GitHub`，输入指定 GitHub 用户名后，系统会通过 GitHub 公共 API 拉取该用户的公开仓库：

```text
https://api.github.com/users/{username}/repos
```

勾选仓库后可将其导入为本地作品草稿。当前版本为前端本地状态管理，刷新页面后数据不会持久化。

## 项目结构

```text
.
├── index.html
├── package.json
├── package-lock.json
├── vite.config.js
└── src
    ├── App.vue
    ├── main.js
    └── styles.css
```

## 后续可扩展方向

- 接入后端 API，实现作品数据持久化
- 接入 GitHub OAuth，支持导入私有仓库
- 增加作品封面上传与图片裁剪
- 增加作品排序拖拽
- 增加公开作品站静态页面生成
- 增加深色主题切换
