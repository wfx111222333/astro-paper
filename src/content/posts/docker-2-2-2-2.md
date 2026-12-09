---
title: "导航docker笔记"
pubDatetime: 2026-11-04T10:31:31+08:00
description: "Docker部署命令 图标获取网站：https://icon.horse/icon/kodcloud.com 浏览器清缓存：localStorage.removeItem('cloudnav_holidays_cache') 后端开发命令：npx wrangler dev --port 8787 后端开发：npx wr…"
tags:
  - "others"
---

### Docker部署命令

```text-x-trilium-auto
services:
  d-cloudnav:
    image: d-cloudnav-cloudnav:latest   # 使用你已经导出/load好的镜像，不再源码构建
    ports:
      - "5580:80"
    volumes:
      - /vol1/1000/docker/cloudnav/data:/app/backend/data
    environment:
      # 访问密码
      PASSWORD: asdf123
      # 和风天气 API
      HEFENG_KEY: "dc4551aa750848a4b3d27fc187ffaa92"
      QWEATHER_HOST: ${QWEATHER_HOST:-devapi.qweather.com}
      # 默认定位：重庆 101040100
      HEFENG_DEFAULT_LOCATION: ${HEFENG_DEFAULT_LOCATION:-101040100}
    restart: unless-stopped
```

图标获取网站：https://icon.horse/icon/kodcloud.com

浏览器清缓存：`localStorage.removeItem('cloudnav_holidays_cache')`

后端开发命令：`npx wrangler dev --port 8787`

后端开发：`npx wrangler dev` 

远程部署：`wrangler deploy`

前端构建： `npm run build`

前端运行：`npm run dev`

docker构建部署：`docker compose up -d --build`