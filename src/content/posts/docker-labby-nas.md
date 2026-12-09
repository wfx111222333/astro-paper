---
title: "终于把Docker服务管明白了，一键部署开源仪表盘Labby集中管理_NAS存储_什么值得买"
pubDatetime: 2026-09-08T15:29:26+08:00
description: "2026-07-13 15:08:37 4点赞 21收藏 1评论 服务越来越多，Jellyfin、qBittorrent、AdGuard Home、Radarr 等应用散落在不同端口，每次使用都要翻找地址？本期分享一款开源免费的 Homelab 仪表盘：Labby。项目界面简洁，可以集中展示服务状态、书签、天气、日历以…"
tags:
  - "others"
---

<div class="page"><div>
                    
                    
                    

                    <div>
                        
                        <article>
                            

                            <p><span>
                                    
                                    <span>2026-07-13 15:08:37</span>
                                    <span>4点赞</span>
                                    <span>21收藏</span>
                                    <span>1评论</span>
                                </span></p>
                                                        <p>服务越来越多，Jellyfin、qBittorrent、AdGuard Home、Radarr 等应用散落在不同端口，每次使用都要翻找地址？</p><p>本期分享一款<a href="https://pinpai.smzdm.com/490485/" data-brandid="490485" data-mark="开源">开源</a>免费的 Homelab 仪表盘：Labby。</p><p>项目界面简洁，可以集中展示服务状态、书签、天气、日历以及 Docker 容器信息，还支持控制容器启停、暂停下载任务等操作。项目采用单容器运行，配置信息保存在 SQLite 数据库中，目前同时提供 <a href="https://pinpai.smzdm.com/1701/" data-brandid="1701" data-mark="AMD">AMD</a>64 和 ARM64 镜像，适合大多数支持Docker的NAS。</p><a href="https://post.smzdm.com/p/avg7n5q9/pic_2/"><img alt="终于把Docker服务管明白了，一键部署开源仪表盘Labby集中管理" src="/api/transfer/file/B0Qr3UYqkbtb.jpg" ></a><h2>Labby 能做什么</h2><p>项目名：<code>samuelloranger/labby</code>，GitHub直接搜索即可。</p><p>Labby 可以把 NAS 上常用的服务集中到一个仪表盘中，目前支持：</p><blockquote><ul><li><p>• Docker 容器状态查看与启停</p></li><li><p>• qBittorrent、Transmission、SABnzbd 下载状态</p></li><li><p>• Jellyfin、Emby、Plex 媒体服务</p></li><li><p>• AdGuard Home、Beszel、Radarr、Sonarr、Rawkoon</p></li><li><p>• 天气、日历、测速、书签</p></li><li><p>• Re<a href="https://pinpai.smzdm.com/102135/" data-brandid="102135" data-mark="dd">dd</a>it、Hacker News 信息组件</p></li></ul></blockquote><p>它不仅用于展示数据，还支持直接启动或停止容器、暂停或继续下载任务，以及开启或关闭 AdGuard 防护。</p><p>Labby 会由服务端定时获取各项服务状态，并通过 SSE 实时推送页面变化，不需要浏览器反复轮询。服务地址、API Key 和其他配置信息统一保存在 SQLite 数据库中。</p><h2>部署流程</h2><p>我们以<a href="https://pinpai.smzdm.com/3063/" data-brandid="3063" data-mark="威联通">威联通</a>NAS为例，通过 Docker Compose 的方式进行部署。</p><p>部署代码如下：</p><p><code>services:
  labby:
    image: ghcr.io/samuelloranger/labby:latest
    container_name: labby
    user: "0:0"
    ports:
      - "8425:8080"
    volumes:
      - /share/Container/labby/config:/app/config
      - /var/run/docker.sock:/var/run/docker.sock
    restart: unless-stopped</code></p><p>打开威联通的 Container Station，创建新的应用程序。</p><a href="https://post.smzdm.com/p/avg7n5q9/pic_3/"><img alt="终于把Docker服务管明白了，一键部署开源仪表盘Labby集中管理" src="/api/transfer/file/k3I36mJLqfSN.jpg" ></a><h2>使用一览</h2><p>部署完毕后，浏览器输入<code>NAS_IP:8425</code>即可，界面如下。因为该项目本身并没有做访问认证，因此如果你要映射出去最好手动加一个。</p><a href="https://post.smzdm.com/p/avg7n5q9/pic_4/"><img alt="终于把Docker服务管明白了，一键部署开源仪表盘Labby集中管理" src="/api/transfer/file/8VqjbPYa6NCl.jpg" ></a><p>如上图，我们初次进入，Labby 里的 Docker 服务地址还没配置。需要我们点击右上角的数据库图标，进入 Manage Services。</p><p>找到 Docker，点击编辑。另外你能看到很多其他功能服务，有需要可以自行添加。</p><a href="https://post.smzdm.com/p/avg7n5q9/pic_5/"><img alt="终于把Docker服务管明白了，一键部署开源仪表盘Labby集中管理" src="/api/transfer/file/jUrfraX1JrzR.jpg" ></a><p>Read host 填写<code>/var/run/docker.sock</code>，Write host 填写/<code>var/run/docker.sock</code>，Show 我建议选择<code>all</code>，保存即可。</p><a href="https://post.smzdm.com/p/avg7n5q9/pic_6/"><img alt="终于把Docker服务管明白了，一键部署开源仪表盘Labby集中管理" src="/api/transfer/file/6A91TrE2P58f.jpg" ></a><p>回到首页刷新页面，点击<code>View containers</code>。</p><a href="https://post.smzdm.com/p/avg7n5q9/pic_7/"><img alt="终于把Docker服务管明白了，一键部署开源仪表盘Labby集中管理" src="/api/transfer/file/IyDVUax4VYL7.jpg" ></a><p>所有的容器都会列出，右侧三个功能按钮分别为运行日志、停止/启动、重启。</p><a href="https://post.smzdm.com/p/avg7n5q9/pic_8/"><img alt="终于把Docker服务管明白了，一键部署开源仪表盘Labby集中管理" src="/api/transfer/file/KL1G1KdEmt8W.jpg" ></a><p>Manage Services 左侧的 Core Monitor（都支持自己命名），是网站状态总监控列表，可添加你的不同服务。绿色代表连通运行正常，红色反之。</p><p>基本上都是如下填写。一个监控地址，一个点击跳转地址，再就是登录认证返回值。如果你想要加入其他服务，作者也内置提供了多个图标站点，常见的基本都有。</p><a href="https://post.smzdm.com/p/avg7n5q9/pic_9/"><img alt="终于把Docker服务管明白了，一键部署开源仪表盘Labby集中管理" src="/api/transfer/file/eKMXBD3UHDEV.jpg" ></a><p>接着点击下面的 Add Integration ，依然使用QB为例子。</p><a href="https://post.smzdm.com/p/avg7n5q9/pic_10/"><img alt="终于把Docker服务管明白了，一键部署开源仪表盘Labby集中管理" src="/api/transfer/file/0Dc5U5iLZ2jJ.jpg" ></a><p>这里是单独的应用配置，填写之后才能在本地址实现读取下载任务，也不能暂停/恢复任务等管理功能。</p><a href="https://post.smzdm.com/p/avg7n5q9/pic_11/"><img alt="终于把Docker服务管明白了，一键部署开源仪表盘Labby集中管理" src="/api/transfer/file/ZVHxH5qgacHX.jpg" ></a><p>回到首页，也是能够看到QB中的各种任务了，能够控制各个任务的简单启停。</p><a href="https://post.smzdm.com/p/avg7n5q9/pic_12/"><img alt="终于把Docker服务管明白了，一键部署开源仪表盘Labby集中管理" src="/api/transfer/file/hdcAXcBs9w2i.jpg" ></a><p>那关于最中间的 Laucher 这个模块，可以理解为一个常用监控合辑，比<a href="https://pinpai.smzdm.com/290532/" data-brandid="290532" data-mark="如影">如影</a>音一条龙的 Jellyfin、Emby、qBittorrent 等服务可做成一组快捷入口。</p><a href="https://post.smzdm.com/p/avg7n5q9/pic_13/"><img alt="终于把Docker服务管明白了，一键部署开源仪表盘Labby集中管理" src="/api/transfer/file/35TKu8km4NcU.jpg" ></a><p>最后关于 Labby 的配置备份与恢复功能，用于迁移或重装，不是备份 Docker 容器本身。需要注意的是获得的<code>.json</code>文件，服务地址、用户名、API Key 等凭据，都是明文保存的，因此不要随意公开，可如下图手动上传到NAS。一般 NAS 的 config 目录中只能看到<code>labby.db</code>，删除并重新创建容器时，只要不删除这个目录，原有配置通常仍会保留。</p><a href="https://post.smzdm.com/p/avg7n5q9/pic_14/"><img alt="终于把Docker服务管明白了，一键部署开源仪表盘Labby集中管理" src="/api/transfer/file/tLWHaQjbleRD.jpg" ></a><p>、</p><p>再用作者项目页面的图做个收尾，大概都配置好了后，比较美观和直观。</p><a href="https://post.smzdm.com/p/avg7n5q9/pic_15/"><img alt="终于把Docker服务管明白了，一键部署开源仪表盘Labby集中管理" src="/api/transfer/file/B0Qr3UYqkbtb.jpg" ></a><h2>最后</h2><p>这类仪表板工具还是比较多的，如果你比较中意这个可以部署体验。</p><p>感谢观看，本文完。</p><div data-v-3ddeeb33><div><p><img data-src="https://a.zdmimg.com/202607/13/6a548c71d93d5747.jpg_a200.jpg" src="api/attachments/kaXgWMqSaMrs/image/6a548c71d93d5747.jpg_a200.jpg" ></p></div><div><p>威联通（QNAP）Qu805企业级家庭存储N35516G内存八盘位网络存储NAS私有云AI相册手机备份文件数据备份服务器</p></div></div>
                            
                            
                            
                            
                            
                            
                            
                            
                            
                            
                            
                            
                            
                            
                            
                            

                            
                            
                            
                            
                            
                            
                            
                            
                            
                            <p><img src="/api/transfer/file/E0w8keQHf2A5.png" alt="" ></p>

                        </article>


                                                

                        
                        

                        
                        





                        
                                                
                        

                        
                        
                        
                            
                                                            
                                                                    
                                                            
                        
                        

                        
                        


    








                    </div>

                    
                    <div data-v-app><p><img src="/api/transfer/file/BIqMnxjTURRa.jpg" alt="" ></p><div><p>威联通 TS-832PXU-4G 四核CPU 八盘位 NAS网络存储</p></div></div>
                    

                    <div data-article-id="0" data-exposure="0" data-channel-id="0" data-article-type="普通" data-content-type="else" data-srot-type="0" data-position="0" data-tab-name="0" data-module="相关文章推荐" data-parent-article-id="avg7n5q9" data-parent-channel-id="11">
        <h4>相关文章推荐</h4>
        
    </div>

                </div></div>