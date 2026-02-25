# amis-mes-ui

服装链生产管理系统前端项目

## 项目简介

amis-mes-ui 是一个基于 Vue.js 开发的服装链生产管理系统前端项目，提供了完整的生产流程管理、库存管理、订单管理等功能。

## 技术栈

- Vue 2.6.12
- Element UI
- Vue Router
- Vuex
- Axios

## 快速开始

### 环境要求

- Node.js >= 8.9
- npm >= 6.0

### 安装依赖

```bash
# 安装依赖
npm install --legacy-peer-deps

# 启动开发服务器
npm run dev

# 构建生产环境
npm run build

# 代码风格检查
npm run lint
```

### 运行项目

```bash
# 开发环境
npm run dev

# 生产环境构建
npm run build
```

## 项目结构

```
amis-mes-ui/
├── public/           # 静态资源
├── src/              # 源代码
│   ├── api/          # API 接口
│   ├── assets/       # 静态资源
│   ├── components/   # 组件
│   ├── config/       # 配置
│   ├── directive/    # 指令
│   ├── layout/       # 布局
│   ├── plugins/      # 插件
│   ├── router/       # 路由
│   ├── store/        # 状态管理
│   ├── utils/        # 工具函数
│   ├── views/        # 视图
│   ├── App.vue       # 根组件
│   └── main.js       # 入口文件
├── vue.config.js     # Vue 配置
├── package.json      # 项目配置
└── README.md         # 项目说明
```

## 功能模块

- **系统管理**：用户管理、角色管理、菜单管理、部门管理
- **生产管理**：生产计划、生产订单、生产执行、生产报表
- **库存管理**：物料管理、库存查询、出入库管理
- **订单管理**：销售订单、采购订单、订单跟踪
- **质量管理**：质量检测、质量报表
- **设备管理**：设备信息、设备维护、设备状态

## 开发指南

### 代码风格

项目使用 ESLint 进行代码风格检查，遵循 Vue 官方推荐的代码风格。

### 提交规范

提交代码时请遵循以下规范：

- `feat`：新增功能
- `fix`：修复 bug
- `docs`：文档更新
- `style`：代码风格调整
- `refactor`：代码重构
- `test`：测试代码
- `chore`：构建脚本、依赖更新等

## 部署说明

1. 构建生产环境：`npm run build`
2. 将 `dist` 目录下的文件部署到 web 服务器
3. 配置 web 服务器，确保静态资源正确加载

## 许可证

MIT
