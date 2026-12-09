---
title: "家的记忆"
pubDatetime: 2026-09-18T09:17:48+08:00
description: "NAS部署： 镜像构建在项目根目录 D:\\dm\\home0913\\envimg 下执行：1. 构建 + 导出：docker build -f Dockerfile.env -t home-memory-env:latest . docker save home-memory-env:latest -o home-mem…"
tags:
  - "others"
---

<h2><strong>NAS部署：</strong></h2><p>&nbsp;</p><h3><strong>镜像构建</strong></h3><p>在项目根目录 <code spellcheck="false">D:\dm\home0913</code>\envimg 下执行：</p><p>1. 构建 + 导出：</p><pre><code class="language-text-x-trilium-auto">docker build -f Dockerfile.env -t home-memory-env:latest .
docker save home-memory-env:latest -o home-memory-env.tar
</code></pre><p>2. 复制到飞牛后：</p><pre><code class="language-text-x-trilium-auto">docker load -i home-memory-env.tar
</code></pre><p>compose 里 <code spellcheck="false">image: home-memory-env:latest</code>，代码用 volumes 挂载（<code spellcheck="false">./backend:/app/backend</code>、<code spellcheck="false">./frontend_dist:/app/frontend_dist</code>）。以后改代码不用碰镜像，重启容器即生效。</p><p>&nbsp;</p><h2><code spellcheck="false">backend</code> —— 直接复制，不用生成</h2><p>就是<strong>你本机一直在开发的源码文件夹</strong>：</p><pre><code class="language-text-x-trilium-auto">D:\dm\home0913\backend
</code></pre><p>这是后端源码（FastAPI + SQLite 逻辑），不是任何工具生成的。把它<strong>整个文件夹</strong>复制到 NAS 即可，复制过去的文件夹名就叫 <code spellcheck="false">backend</code>。</p><h2><code spellcheck="false">frontend_dist</code> —— 需要"生成"一次</h2><p>它是<strong>前端源码构建后的产物</strong>。前端源码在：</p><pre><code class="language-text-x-trilium-auto">D:\dm\home0913\frontend
</code></pre><p>源码不能直接给后端用，要执行一次构建命令（在 <code spellcheck="false">frontend</code> 目录里）：</p><pre><code class="language-text-x-trilium-auto">npm run build
</code></pre><p>构建结果会自动生成在：</p><pre><code class="language-text-x-trilium-auto">D:\dm\home0913\frontend\dist
</code></pre><p>把 <code spellcheck="false"><strong>dist</strong></code><strong> 文件夹</strong>复制到 NAS 后<strong>改名为 </strong><code spellcheck="false"><strong>frontend_dist</strong></code>（名字随意，只要和 compose 挂载路径对应）。</p><blockquote><p>当前 <code spellcheck="false">frontend\dist</code> 已经是最新构建（刚 build 过），你直接复制即可。</p></blockquote><h2>NAS 上最终的目录结构</h2><pre><code class="language-text-x-trilium-auto">/vol1/1000/docker/home-memory/
├── docker-compose.yml     ← 挂载版 compose（image: home-memory-env）
├── backend/               ← 从 D:\dm\home0913\backend 复制
└── frontend_dist/         ← 从 D:\dm\home0913\frontend\dist 复制并改名
</code></pre><p>compose 里的挂载写法对应为：</p><pre><code class="language-text-x-trilium-auto">volumes:
  - ./backend:/app/backend
  - ./frontend_dist:/app/frontend_dist
  - ./data:/app/data
</code></pre><p><strong>传输方式</strong>：飞牛 NAS 开了 SMB 的话，Windows 文件管理器地址栏输入 <code spellcheck="false">\\NAS的IP\</code> 直接粘贴最快；或用飞牛网页文件管理上传。</p><p>&nbsp;</p><p>&nbsp;</p>