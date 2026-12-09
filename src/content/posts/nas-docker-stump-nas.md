---
title: "NAS 搭建私人书库｜Docker 部署 Stump 阅读工具_NAS存储_什么值得买"
pubDatetime: 2026-09-08T15:26:07+08:00
description: "2026-09-01 10:48:02 0点赞 7收藏 1评论 免责声明：本文仅为 Docker 开源程序部署的技术学习记录，Stump 仅为本地电子书收纳、阅读管理工具，无书籍搜索、资源下载、网络抓取功能在我的书房里摆满了各种各样的图书，作为爱看书的人，不仅喜欢看书，还喜欢买书收藏者。有个问题，书长时间放着会有小书虫…"
tags:
  - "others"
---

<div class="page"><article>
                            

                            <p><span>
                                    
                                    <span>2026-09-01 10:48:02</span>
                                    <span>0点赞</span>
                                    <span>7收藏</span>
                                    <span>1评论</span>
                                </span></p>
                                                        <p><span>免责声明：本文仅为 Docker <a href="https://pinpai.smzdm.com/490485/" data-brandid="490485" data-mark="开源">开源</a>程序部署的技术学习记录，Stump 仅为本地<a href="https://www.smzdm.com/ju/spv7x42/">电子书</a>收纳、阅读管理工具，无书籍搜索、资源下载、网络抓取功能</span></p><p><span>在我的书房里摆满了各种各样的图书，作为爱看书的人，不仅喜欢看书，还喜欢买书收藏者。有个问题，书长时间放着会有小书虫，媳妇特别反感。于是慢慢开始用我的<a href="https://www.smzdm.com/ju/sp3qr1k/">NAS</a>来折腾电子书库。</span></p><p><span>今天为大家分享一个电子书项目：Stump</span></p><p><span>它是一款免费的开源的电子书工具，支持 EPUB、PDF、CBZ/ZIP 和 CBR/R<a href="https://pinpai.smzdm.com/34212/" data-brandid="34212" data-mark="AR">AR</a> 格式。</span></p><p><span>一、 体验Stump 阅读工具</span></p><p><span>输入账密，然后进行登录。</span></p><a href="https://post.smzdm.com/p/anvx8gd0/pic_2/"><img alt="NAS 搭建私人书库｜Docker 部署 Stump 阅读工具" src="/api/transfer/file/ZwZtVXwcr0wD.jpg" ></a><p><span>进入页面首先进行汉化，选择中文简体。</span></p><a href="https://post.smzdm.com/p/anvx8gd0/pic_3/"><img alt="NAS 搭建私人书库｜Docker 部署 Stump 阅读工具" src="/api/transfer/file/GVftR4d6yvQr.jpg" ></a><p><span>项目进去后，里面啥都没有，需要放一些自己合规的电子书才能展示出来。</span></p><a href="https://post.smzdm.com/p/anvx8gd0/pic_4/"><img alt="NAS 搭建私人书库｜Docker 部署 Stump 阅读工具" src="/api/transfer/file/r9VcbKl3JpOd.jpg" ></a><p><span>设置书库的目录。</span></p><a href="https://post.smzdm.com/p/anvx8gd0/pic_5/"><img alt="NAS 搭建私人书库｜Docker 部署 Stump 阅读工具" src="/api/transfer/file/dAhfSH8YHJUT.jpg" ></a><p><span>创建自己的书库。可以选择系列和图书。</span></p><a href="https://post.smzdm.com/p/anvx8gd0/pic_6/"><img alt="NAS 搭建私人书库｜Docker 部署 Stump 阅读工具" src="/api/transfer/file/q4RmrEOGQPgc.jpg" ></a><p><span>接着点击继续审查。</span></p><a href="https://post.smzdm.com/p/anvx8gd0/pic_7/"><img alt="NAS 搭建私人书库｜Docker 部署 Stump 阅读工具" src="/api/transfer/file/8W7WgBQUCz9x.jpg" ></a><p><span>最后创建库。</span></p><a href="https://post.smzdm.com/p/anvx8gd0/pic_8/"><img alt="NAS 搭建私人书库｜Docker 部署 Stump 阅读工具" src="/api/transfer/file/HOgJUNPl0C4R.jpg" ></a><p><span>放了自己喜欢的几本书，下面是书库呈现的样子。</span></p><a href="https://post.smzdm.com/p/anvx8gd0/pic_9/"><img alt="NAS 搭建私人书库｜Docker 部署 Stump 阅读工具" src="/api/transfer/file/V1TKaNvkGtnh.jpg" ></a><p><span>二、NAS部署</span></p><p><span>打开<a href="https://pinpai.smzdm.com/3063/" data-brandid="3063" data-mark="威联通">威联通</a>NAS的ContainetStation，将下方的代码进行复制粘贴。</span></p><a href="https://post.smzdm.com/p/anvx8gd0/pic_10/"><img alt="NAS 搭建私人书库｜Docker 部署 Stump 阅读工具" src="/api/transfer/file/rTSIe5sP6aOQ.jpg" ></a><p><span>services:</span></p><p><span>stump:</span></p><p><span>image: </span>docker.1ms.run/aaronleopold/stump:0.1.5</p><p><span>container_name: stump</span></p><p><span>restart: unless-stopped</span></p><p><span>ports:</span></p><p><span>- "10801:10801"</span></p><p><span>environment:</span></p><p><span>PUID: "1000"</span></p><p><span>PGID: "1000"</span></p><p><span>volumes:</span></p><p><span>- /share/Container/stump/config:/config</span></p><p><span>- /share/Container/stump/books:/data</span></p><a href="https://post.smzdm.com/p/anvx8gd0/pic_11/"><img alt="NAS 搭建私人书库｜Docker 部署 Stump 阅读工具" src="/api/transfer/file/euYF4FuZ0qPS.jpg" ></a><p><span>然后将自己喜欢的书房子下面的目录中。</span></p><a href="https://post.smzdm.com/p/anvx8gd0/pic_12/"><img alt="NAS 搭建私人书库｜Docker 部署 Stump 阅读工具" src="/api/transfer/file/7z4VhVaNktZz.jpg" ></a>
                            
                            
                            
                            
                            
                            
                            
                            
                            
                            
                            
                            
                            
                            
                            
                            

                            
                            
                            
                            
                            
                            
                            
                            
                            
                            <p><img src="/api/transfer/file/aci2oO7aLj01.png" alt="" ></p>

                        </article></div>