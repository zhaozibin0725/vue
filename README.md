# Vue Learning Starter

这是一个面向新手的 Vue 3 小项目。代码尽量保持简单，方便你理解 Vue 项目的基本结构、组件、数据绑定、事件、条件渲染和列表渲染。

## 目录结构

```text
.
├─ index.html              # 页面入口，Vue 会挂载到 #app
├─ package.json            # 项目依赖和启动命令
├─ vite.config.js          # Vite 配置，启用 Vue 插件
└─ src
   ├─ main.js              # Vue 应用入口
   ├─ App.vue              # 根组件
   ├─ style.css            # 全局样式
   └─ components
      ├─ CounterCard.vue   # 计数器示例：响应式状态和事件
      └─ TodoList.vue      # 待办示例：输入、列表、条件渲染
```

## 启动项目

先安装依赖：

```bash
npm install
```

再启动开发服务器：

```bash
npm run dev
```

浏览器打开终端里显示的本地地址即可。

## 建议学习顺序

1. 先看 `src/main.js`，理解 Vue 应用如何启动。
2. 再看 `src/App.vue`，理解一个 `.vue` 文件由 `script`、`template`、`style` 组成。
3. 然后看 `src/components/CounterCard.vue`，学习 `ref` 和点击事件。
4. 最后看 `src/components/TodoList.vue`，学习输入框、数组列表和条件渲染。

## 常用命令

```bash
npm run dev       # 开发调试
npm run build     # 打包生产文件
npm run preview   # 预览打包结果
```
