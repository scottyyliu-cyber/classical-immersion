# 古典音乐沉浸歌单 · 部署说明

这是一个纯静态 HTML 站点（单文件，无依赖，无后端）。以下是最推荐的部署方案。

---

## 🎯 推荐方案：Cloudflare Pages

**为什么选它：**
- 完全免费，无流量限制
- 全球 CDN，在香港/亚洲访问速度快
- 自动 HTTPS 证书
- 绑定自定义域名简单
- 不需要服务器

---

## 📋 Claude Code 执行步骤

### 步骤 1：准备文件
```bash
# 进入项目目录（index.html 已在同级）
cd /path/to/this/folder

# 初始化 git 仓库
git init
git add index.html README.md
git commit -m "初始化：古典音乐沉浸歌单"
```

### 步骤 2：上传到 GitHub
```bash
# 在 GitHub 创建新仓库（私有或公开都可以），然后：
git remote add origin https://github.com/<你的用户名>/classical-immersion.git
git branch -M main
git push -u origin main
```

### 步骤 3：连接到 Cloudflare Pages

**手动部分（Claude Code 无法自动）：**
1. 登录 https://dash.cloudflare.com
2. 左侧菜单 → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**
3. 授权 GitHub，选择刚创建的 `classical-immersion` 仓库
4. 构建设置：
   - **Framework preset**: None
   - **Build command**: （留空）
   - **Build output directory**: `/`
5. 点击 **Save and Deploy**，等30秒后自动生成 `xxx.pages.dev` 的临时域名

### 步骤 4：绑定你的自定义域名

假设你的域名是 `example.com`，想用子域名 `music.example.com`：

1. 在 Cloudflare Pages 项目里 → **Custom domains** → **Set up a custom domain**
2. 输入 `music.example.com`
3. 如果你的域名 DNS 已经托管在 Cloudflare：会自动添加 CNAME 记录，一两分钟生效
4. 如果域名不在 Cloudflare：去你的 DNS 服务商（如阿里云/GoDaddy/Namecheap）添加一条 CNAME 记录：
   ```
   类型: CNAME
   主机: music
   指向: <你的项目>.pages.dev
   TTL: 自动
   ```

**完成后访问 `https://music.example.com` 就能看到歌单了。**

---

## 🔄 后续更新流程

如果我（Claude）以后给你新歌单或更新内容，你只需：

```bash
# 替换 index.html 为新版本
cp ~/Downloads/classical-immersion.html ./index.html

git add index.html
git commit -m "更新歌单：添加 XXX 作曲家"
git push
```

**Cloudflare Pages 会自动检测到 git push 并在 30 秒内重新部署**，无需任何额外操作。

---

## 🌏 替代方案

### 方案 B：Vercel（操作极简）
1. 访问 https://vercel.com，用 GitHub 登录
2. Import 你的 `classical-immersion` 仓库
3. 全部设置保持默认，点 Deploy
4. 在 Project Settings → Domains 添加你的域名

### 方案 C：直接 drag-and-drop（无需 git）
Cloudflare Pages 支持不用 git：
1. https://dash.cloudflare.com → Workers & Pages → Create → Pages → **Upload assets**
2. 把 `index.html` 拖进去
3. 取个项目名 → Deploy

**缺点：**以后更新要重新拖文件；没有版本历史。

### 方案 D：自己的 VPS（如果你已有服务器）
```bash
# 假设你有一台运行 Nginx 的服务器
scp index.html user@your-server.com:/var/www/music/

# Nginx 配置片段
server {
    listen 443 ssl;
    server_name music.example.com;
    root /var/www/music;
    index index.html;
    ssl_certificate /path/to/cert.pem;
    ssl_certificate_key /path/to/key.pem;
}
```

---

## 🔒 可选：访问控制

如果你不希望公开访问（比如只想自己和家人用），在 Cloudflare Pages 里：
- **Settings → Access policy → Enable Cloudflare Access**
- 可以设置只有特定邮箱 / Google 账号 / 你的公司 email domain 才能访问
- 免费计划每月 50 个活跃用户额度，个人使用完全足够

---

## 📦 文件清单

```
classical-site/
├── index.html       # 主文件（56KB）
└── README.md        # 本文件
```

就这么简单。没有 node_modules、没有构建步骤、没有环境变量。
