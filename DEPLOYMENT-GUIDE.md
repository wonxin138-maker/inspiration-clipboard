# 部署指南 - Railway 云部署

## 快速部署步骤

### 1️⃣ 准备代码
```bash
cd d:\360Downloads\Software\inspiration-clipboard
git init
git add .
git commit -m "Initial commit"
```

### 2️⃣ 连接到 Railway
- 访问 https://railway.app （注册账号）
- 点击 "New Project"
- 选择 "Deploy from GitHub" 或 "Deploy from Git"
- 如果选择 Git，需要初始化 git 仓库并推送到 GitHub

### 3️⃣ 配置环境变量
在 Railway 的项目设置中，添加以下环境变量：
```
DASHSCOPE_API_KEY=sk-xxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 4️⃣ 自动部署
Railway 会自动：
- 检测 package.json
- 安装依赖 (`npm install`)
- 启动应用 (`npm start`)
- 分配一个公开 URL（比如 `https://example.railway.app`）

### 5️⃣ 测试应用
在浏览器访问分配的 URL，就能看到应用了！

---

## 本地测试

### 启动后端
```bash
cd d:\360Downloads\Software\inspiration-clipboard
npm install
node server.js
```

### 访问应用
- 本机：http://localhost:3001
- 局域网其他设备：http://你的IP:3001（比如 http://192.168.1.100:3001）

---

## 常见问题

**Q: 怎么知道我的IP地址？**
```bash
ipconfig
# 找到 IPv4 Address（通常是 192.168.x.x 或 10.0.x.x）
```

**Q: Railway 需要钱吗？**
免费账户每月有 5 美元额度，足够小规模使用

**Q: 怎么样朋友无论在哪都能用？**
只需把 Railway 分配的公开 URL 分享给他们就行！

**Q: API KEY 会泄露吗？**
不会，Railway 的环境变量是私密的，不会暴露在代码中

---

## 部署后的 URL

部署成功后，你会得到一个类似这样的 URL：
```
https://inspiration-clipboard-production.up.railway.app
```

分享这个 URL 给朋友，他们就能使用应用了！

---

## 回滚到本地开发

如果需要回到本地开发，不需要改任何代码：
- 本机访问 http://localhost:3001
- getBackendUrl() 会自动检测并使用 localhost:3001
