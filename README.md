# 公考备考系统 - 小程序前端（uni-app）

## 项目说明

这是公考备考系统的微信小程序前端代码仓库，基于 uni-app 开发。

## 技术栈

- **框架：** uni-app
- **语言：** Vue.js 3 + TypeScript
- **UI 组件库：** uView UI / uni-ui
- **状态管理：** Pinia
- **网络请求：** uni.request 封装

## 快速开始

### 环境要求

- Node.js >= 16
- HBuilderX（推荐）或 VS Code
- 微信开发者工具

### 安装依赖

```bash
npm install
```

### 开发模式

```bash
# 微信小程序
npm run dev:mp-weixin

# H5
npm run dev:h5

# App（iOS/Android）
npm run dev:app
```

### 构建发布

```bash
# 微信小程序
npm run build:mp-weixin

# H5
npm run build:h5

# App
npm run build:app
```

## 目录结构

```
├── pages/              # 页面
│   ├── index/         # 首页
│   ├── practice/      # 练习
│   │   ├── list.vue   # 题目列表
│   │   └── detail.vue # 题目详情
│   ├── wrong/         # 错题本
│   ├── statistics/    # 统计
│   └── user/          # 个人中心
├── components/         # 组件
│   ├── question-card/ # 题目卡片
│   ├── answer-card/   # 答案卡片
│   └── loading/       # 加载组件
├── static/            # 静态资源
├── utils/             # 工具函数
│   ├── request.js     # 请求封装
│   ├── storage.js     # 存储封装
│   └── config.js      # 配置文件
├── store/             # 状态管理
│   ├── user.js        # 用户状态
│   └── practice.js    # 练习状态
├── styles/            # 全局样式
├── App.vue            # 应用配置
├── main.js            # 入口文件
├── manifest.json      # 应用配置
└── pages.json         # 页面配置
```

## API 配置

修改 `utils/config.js`：

```javascript
export const config = {
  // 开发环境
  baseURL: 'http://localhost:8080/api/v1',
  
  // 生产环境
  // baseURL: 'http://122.51.210.141:8080/api/v1',
  
  timeout: 10000
}
```

## 功能规划

- [ ] 用户登录/注册（手机号 + 密码）
- [ ] 题目练习（单选/多选/判断）
- [ ] 专项练习（按模块/知识点）
- [ ] 错题本（自动记录错题）
- [ ] 练习记录/统计
- [ ] 收藏题目
- [ ] 个人中心
- [ ] VIP 会员

## 开发规范

1. 使用 TypeScript 编写代码
2. 组件采用 Composition API
3. 遵循 Vue 3 最佳实践
4. 使用 ESLint + Prettier 格式化代码

## 相关仓库

- 后端 API：https://github.com/rickywbl/exam-backend.git
- 管理后台：https://github.com/rickywbl/exam-manager.git
- App 前端：https://github.com/rickywbl/exam-app.git

## 待开发

当前项目尚未开始开发，等待后续实现。
