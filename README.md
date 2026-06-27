# MYSHOP v3.0

> 全栈电商平台 — Node.js 实现，支持用户注册登录、商品浏览、购物车管理

---

## 🚀 快速启动

### 环境要求
- [Node.js](https://nodejs.org/) (v14 或更高)

### 安装 & 运行

```bash
# 1. 进入项目目录
cd MYSHOP_v3.0

# 2. 启动服务器
node server.js

# 3. 打开浏览器访问
# http://localhost:8080
```

---

## 📁 项目结构

```
MYSHOP_v3.0/
├── server.js            # Node.js 后端服务 (端口 8080)
├── web/                 # 前端页面
│   ├── index.html       # 首页
│   ├── login.html       # 登录页
│   ├── Register.html    # 注册页
│   ├── mobile.html      # 手机数码详情页
│   ├── fashion.html     # 潮流服饰详情页
│   ├── sports.html      # 户外运动详情页
│   ├── shopping cart.html  # 购物车页
│   └── static/image/    # 商品图片资源
│       ├── mobile/
│       ├── fashion/
│       └── sports/
└── data/                # JSON 数据存储 (自动生成)
```

---

## ✨ 功能特性

- 🔐 用户注册 & 登录（Session 管理）
- 🛒 购物车 CRUD（数据库持久化，非临时数组）
- 📱 多品类页面：手机数码 / 潮流服饰 / 户外运动
- 🎯 同一套购物车逻辑，所有页面通用
- 🖼️ 图片资源本地托管

---

## 🛠️ 技术栈

| 层级 | 技术 |
|------|------|
| 后端 | Node.js (原生 http 模块) |
| 数据 | JSON 文件存储 |
| 前端 | 原生 HTML/CSS/JS |
| 认证 | Cookie + Session Token |

---

## 📝 注意事项

- 数据存储在 `data/` 目录的 JSON 文件中
- 默认端口 `8080`，如需修改请编辑 `server.js`
- 首次运行会自动创建 `data/` 目录及初始商品数据