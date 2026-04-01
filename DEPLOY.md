# Cloudflare Pages 部署指南

## 部署步骤

### 1. 推送到 GitHub

首先需要将代码推送到 GitHub 仓库：

```bash
# 初始化 git（如果还没有）
git init

# 添加所有文件
git add .

# 提交
git commit -m "Initial commit"

# 创建 GitHub 仓库后，添加远程地址
git remote add origin https://github.com/你的用户名/仓库名.git

# 推送
git push -u origin main
```

### 2. 连接 GitHub 到 Cloudflare Pages

1. 登录 [Cloudflare Dashboard](https://dash.cloudflare.com)
2. 点击左侧菜单 **Pages**
3. 点击 **Connect to Git**
4. 可能会跳转到 GitHub 授权页面：
   - 点击 "Authorize Cloudflare"
   - 如果要求安装 Cloudflare App，点击 "Install"
5. 选择你刚才推送的仓库
6. 配置设置：
   - **Project name**: 气球射手（或其他名字）
   - **Production branch**: `main`
   - **Build command**: (留空)
   - **Build output directory**: (留空)
7. 点击 **Save and Deploy**

### 3. 部署完成

- 等待 1-2 分钟部署完成
- Cloudflare 会提供 一个 `*.pages.dev` 的免费域名
- 可在 "Custom domains" 添加自己的域名

---

## 文件说明

- `index.html` - 游戏主页面
- `style.css` - 样式表
- `word-bank.js` - 词库文件
- `_headers` - Cloudflare Pages HTTP 头配置
