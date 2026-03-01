# 飞书知识库风格应用 - 部署指南

本项目是一个纯前端应用，基于 HTML、CSS 和 JavaScript 开发，可以部署到任何支持静态网站托管的平台。以下是几种常见的部署方式：

## 1. GitHub Pages

GitHub Pages 是一个免费的静态网站托管服务，非常适合部署纯前端项目。

### 步骤：

1. **创建 GitHub 仓库**
   - 登录 GitHub，创建一个新的仓库
   - 仓库名称可以是 `feishu-knowledge-app` 或其他您喜欢的名称

2. **上传项目文件**
   ```bash
   # 进入项目目录
   cd /home/user/vibecoding/workspace/feishu-knowledge-app
   
   # 初始化 Git 仓库
   git init
   
   # 添加所有文件
   git add .
   
   # 提交更改
   git commit -m "Initial commit"
   
   # 添加远程仓库
   git remote add origin https://github.com/yourusername/feishu-knowledge-app.git
   
   # 推送到远程仓库
   git push -u origin master
   ```

3. **启用 GitHub Pages**
   - 在 GitHub 仓库页面，点击 "Settings"
   - 向下滚动到 "GitHub Pages" 部分
   - 在 "Source" 下拉菜单中选择 "master branch"
   - 点击 "Save"
   - 几分钟后，您的网站将在 `https://yourusername.github.io/feishu-knowledge-app/` 上可用

## 2. Netlify

Netlify 是一个现代化的静态网站托管平台，提供免费计划，支持自动部署和自定义域名。

### 步骤：

1. **创建 Netlify 账户**
   - 访问 [Netlify](https://www.netlify.com/) 并注册一个账户

2. **部署项目**
   - 登录后，点击 "New site from Git"
   - 选择 "GitHub" 并授权 Netlify 访问您的仓库
   - 选择您的 `feishu-knowledge-app` 仓库
   - 保持默认设置，点击 "Deploy site"
   - 部署完成后，您将获得一个随机生成的 Netlify 域名

3. **自定义域名（可选）**
   - 在项目设置中，您可以添加自定义域名

## 3. Vercel

Vercel 是另一个流行的静态网站托管平台，特别适合前端项目。

### 步骤：

1. **创建 Vercel 账户**
   - 访问 [Vercel](https://vercel.com/) 并注册一个账户

2. **部署项目**
   - 登录后，点击 "Import Project"
   - 选择 "Import Git Repository"
   - 输入您的 GitHub 仓库 URL 或从列表中选择
   - 点击 "Import"
   - 保持默认设置，点击 "Deploy"
   - 部署完成后，您将获得一个 Vercel 域名

## 4. 传统 Web 服务器

如果您有自己的 Web 服务器，可以通过 FTP 或其他方式上传文件。

### 步骤：

1. **准备项目文件**
   ```bash
   # 进入项目目录
   cd /home/user/vibecoding/workspace/feishu-knowledge-app
   
   # 创建项目压缩包
   zip -r feishu-knowledge-app.zip .
   ```

2. **上传到服务器**
   - 使用 FTP 客户端（如 FileZilla）连接到您的服务器
   - 将 `feishu-knowledge-app.zip` 上传到服务器
   - 解压文件到您的网站根目录或子目录

3. **配置 Web 服务器**
   - 确保您的 Web 服务器（Apache、Nginx 等）配置正确
   - 对于 Nginx，您可以使用类似以下的配置：
     ```nginx
     server {
         listen 80;
         server_name yourdomain.com;
         root /var/www/feishu-knowledge-app;
         index index.html;
         
         location / {
             try_files $uri $uri/ =404;
         }
     }
     ```

## 5. 使用 Docker 部署

如果您希望使用 Docker 容器化部署，可以按照以下步骤操作：

### 步骤：

1. **创建 Dockerfile**
   ```bash
   # 在项目目录中创建 Dockerfile
   touch /home/user/vibecoding/workspace/feishu-knowledge-app/Dockerfile
   ```

2. **编辑 Dockerfile**
   ```dockerfile
   # 使用 Nginx 作为基础镜像
   FROM nginx:alpine
   
   # 将项目文件复制到 Nginx 静态文件目录
   COPY . /usr/share/nginx/html
   
   # 暴露 80 端口
   EXPOSE 80
   ```

3. **构建 Docker 镜像**
   ```bash
   # 进入项目目录
   cd /home/user/vibecoding/workspace/feishu-knowledge-app
   
   # 构建镜像
   docker build -t feishu-knowledge-app .
   ```

4. **运行 Docker 容器**
   ```bash
   # 运行容器，将容器的 80 端口映射到主机的 8080 端口
   docker run -d -p 8080:80 --name feishu-knowledge-app feishu-knowledge-app
   ```

5. **访问应用**
   - 打开浏览器，访问 `http://localhost:8080`

## 注意事项

1. **路径问题**：如果您的应用部署在子目录中，可能需要调整 HTML 文件中的相对路径。

2. **API 调用**：如果您计划在未来添加后端 API，需要考虑跨域问题和 API 部署。

3. **性能优化**：
   - 考虑压缩 CSS 和 JavaScript 文件
   - 优化图片大小
   - 使用 CDN 加速静态资源

4. **SEO 优化**：
   - 确保页面有合适的标题和描述
   - 添加适当的 meta 标签
   - 创建 sitemap.xml

5. **监控和分析**：
   - 考虑添加 Google Analytics 或其他分析工具
   - 设置错误监控

选择哪种部署方式取决于您的具体需求、技术熟悉度和预算。对于纯前端项目，GitHub Pages、Netlify 或 Vercel 都是不错的选择，它们提供了简单、快速且免费的部署方案。