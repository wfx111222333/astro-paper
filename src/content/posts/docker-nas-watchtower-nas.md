---
title: "Docker更新太麻烦？NAS部署Watchtower，实现全自动无感升级_NAS存储_什么值得买"
pubDatetime: 2026-09-08T15:28:51+08:00
description: "2026-07-19 21:46:24 2点赞 7收藏 3评论 大家好，我是飘雷。很多喜欢折腾NAS的兄弟，都会在设备上跑上各种各样的Docker容器。比如咱们之前教程里分享过的影视服务器、下载软件、各类辅助工具等等。但是随着容器越装越多，有个让人头疼的问题就来了，怎么给这些Docker容器更新升级？在部署的Docke…"
tags:
  - "others"
---

<div class="page"><article>
                            

                            <p><span>
                                    
                                    <span>2026-07-19 21:46:24</span>
                                    <span>2点赞</span>
                                    <span>7收藏</span>
                                    <span>3评论</span>
                                </span></p>
                                                        <p>大家好，我是飘雷。</p><p>很多喜欢折腾NAS的兄弟，都会在设备上跑上各种各样的Docker容器。比如咱们之前教程里分享过的影视<a href="https://www.smzdm.com/fenlei/fuwuqi/">服务器</a>、下载软件、各类辅助工具等等。</p><p>但是随着容器越装越多，有个让人头疼的问题就来了，怎么给这些Docker容器更新升级？</p><p>在部署的Docker容器较少时，咱们可以采用手动更新，只是步骤往往比较繁琐，得去镜像站拉取最新镜像，然后停止当前容器，删除旧容器后用相同的参数重新部署新容器。</p><p>可以想象，如果有十几个甚至几十个容器，隔三差五这么搞一次更新的话，就属实有点太麻烦了</p><p>那么，有没有什么办法能让我们一劳永逸，让NAS自动帮我们在后台默默升级这些Docker容器呢？</p><p>有的兄弟，有的。</p><p>今天咱们就来分享一款在Github上斩获24.7k收藏的免费<a href="https://pinpai.smzdm.com/490485/" data-brandid="490485" data-mark="开源">开源</a>神器Watchtower，只要把它部署起来，NAS就拥有了自动升级Docker容器的超能力。</p><p>https://github.com/containrrr/watchtower</p><a href="https://post.smzdm.com/p/agg88026/pic_2/"><img alt="Docker更新太麻烦？NAS部署Watchtower，实现全自动无感升级" src="/api/transfer/file/ksFlrkO9YPMo.jpg" ></a><h2 id="cl_0">一、Watchtower是什么？</h2><a href="https://post.smzdm.com/p/agg88026/pic_3/"><img alt="Docker更新太麻烦？NAS部署Watchtower，实现全自动无感升级" src="/api/transfer/file/ZK6KgTKMu2mU.jpg" ></a><p>Watchtower翻译成中文就是瞭望塔，它的本质其实是一个极其轻量级的Docker容器，在运行后，会像一个尽职尽责的哨兵一样，监控着你NAS上运行的其他Docker容器。</p><p>它会定时去DockerHub之类的镜像仓库拉取比对镜像的版本信息，一旦发现某个容器有了新版本的镜像，就会自动拉取新镜像，关闭旧容器，然后使用你最初部署时的完全相同的参数启动新容器，全程无需人工干预。</p><p>Watchtower在监控的自由度也相当高，咱们可以让它监控所有容器，也可以通过黑白名单或直接指定名称的方式，精准控制更新范围，绝不误伤核心数据容器。</p><p>对于喜欢折腾各种Docker的朋友来说，这绝对是一个能让你事半功倍的效率神器。今天咱们就手把手教大家，在NAS上把它跑起来。</p><h2 id="cl_1">二、NAS部署Watchtower流程</h2><p>接下来我们来看看如何在NAS上通过Docker Compose的方式部署Watchtower，这里用到的设备依然是<a href="https://pinpai.smzdm.com/3063/" data-brandid="3063" data-mark="威联通">威联通</a>最新的8盘位旗舰型号Qu805，N355处理器性能强劲，搭配可替换的16GB<a href="https://www.smzdm.com/fenlei/neicun/">内存</a>，跑再多Docker也没压力。</p><div data-v-3ddeeb33><div><p><img data-src="https://a.zdmimg.com/202607/18/6a5b1ce27f7aa611.png_a200.jpg" src="api/attachments/lyn8gXAgqu3F/image/6a5b1ce27f7aa611.png_a200.jpg" ></p></div><div><p>威联通（QNAP）Qu805企业级家用多盘位16G内存网络存储NAS私有云智能备份服务器适用iPhone17 Qu805（N150）-16G内存</p></div></div><a href="https://post.smzdm.com/p/agg88026/pic_4/"><img alt="Docker更新太麻烦？NAS部署Watchtower，实现全自动无感升级" src="/api/transfer/file/b0so3unaW0wZ.jpg" ></a><p>这里使用Docker Compose的方式来部署最为方便，一键复制粘贴代码即可，参数修改清晰可见，非常轻松。</p><p>打开威联通 Container Station，点击左侧的「应用程序」，然后点击右侧黑色「创建」按钮，输入以下代码：</p><p><code>services:
  watchtower:
    image: containrrr/watchtower:latest
    container_name: watchtower
    restart: always
    environment:
      # 设置时区为上海
      - TZ=Asia/Shanghai
      # 每天凌晨4点自动检查并更新
      - WATCHTOWER_SCHEDULE=0 0 4 * * * 
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock</code></p><p>这里需要注意，必须映射/var/run/docker.sock，它赋予了Watchtower与NAS底层Docker守护进程通信的权限，加入这行Watchtower才能接管和控制其他容器，千万别删别改。</p><a href="https://post.smzdm.com/p/agg88026/pic_5/"><img alt="Docker更新太麻烦？NAS部署Watchtower，实现全自动无感升级" src="/api/transfer/file/AzG6Og4z23pK.jpg" ></a><p>点击「创建」后，耐心等待NAS拉取镜像并部署完成。在Container Station中看到状态显示正在运行即可。</p><a href="https://post.smzdm.com/p/agg88026/pic_6/"><img alt="Docker更新太麻烦？NAS部署Watchtower，实现全自动无感升级" src="/api/transfer/file/cAqyydiTktdT.jpg" ></a><h2 id="cl_2">三、Watchtower的使用和配置</h2><p>Watchtower的部署过程非常简单，但它没有提供部署后的设置功能，所以有特殊需求的话，咱们需要通过在部署时添加相应命令才能实现。</p><p>为了让Watchtower更符合咱们个人的使用习惯，建议大家掌握以下几个核心的配置技巧，这也是官方文档中极为推荐的做法。</p><h3>1. 修改自动检查更新的频率与时区</h3><p>在上面的Docker Compose代码中，我们使用了 WATCHTOWER_SCHEDULE=0 0 4 * * *，代表每天凌晨4点整执行检查。</p><p>这里有两个细节需要特别注意。</p><p>首先，Watchtower使用的是6位的Cron表达式（比 Linux 常见的 5位 多了最前面的秒），第一位必须填代表秒数的数字。</p><p>举例来说，如果我们想改成每周日凌晨3点更新，可以修改为：0 0 3 * * 0。</p><p>另外，时区变量（TZ）极其重要，如果咱们在环境变量中不配置TZ=Asia/Shanghai，Watchtower就会默认使用UTC时间。</p><p>因为北京时间比UTC快8小时，在不手动指定时区的情况下，在原始代码中设定的凌晨4点，实际触发时间会变成咱们当地的中午12点。</p><p>所以一定要加上时区环境变量，才能保证它按咱们设定的本地时间准确干活。</p><p>不放心的话，可以在部署完成后去Container Station看一眼容器日志，如果出现了预期的时间和+0800 CST，就代表时区和定时任务都完美生效了。</p><a href="https://post.smzdm.com/p/agg88026/pic_7/"><img alt="Docker更新太麻烦？NAS部署Watchtower，实现全自动无感升级" src="/api/transfer/file/TcnxseBxHmpG.jpg" ></a><h3>2. 灵活选择监控Docker容器的范围</h3><p>默认情况下，Watchtower会监控并更新NAS上所有的容器，但在实际使用时大家都知道，并非所有的Docker都适合无脑自动更新。</p><p>比如Nextcloud、MySQL等数据库类容器，跨版本大更新如果不提前备份，有可能会导致数据崩溃。</p><p>为了安全，Watchtower官方给出了三种精准控制的方法：</p><p><strong>（1)直接指定容器名称</strong></p><p>如果我们只想更新极个别的几个容器，可以直接在DockerCompose里通过command参数来指定容器名字，只需要在咱们刚才的代码最下面加上一行即可，多个容器名中间用空格隔开。</p><p>比如，如果我们只想更新名为nginx和redis的容器：</p><p><code>volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    # 在这里直接写上你要监控的容器名，空格隔开
    command: nginx redis</code></p><p>加上这一行后，Watchtower就会完全无视其他的应用，变成nginx和redis的专属升级保姆。</p><p><strong>（2）黑名单模式（排除法）</strong></p><p>如果我们大部分Docker容器都想自动更新，只有少数几个不想动。只需要在部署那个不想被更新的Docker容器时，给它加上这行 labels 标签：</p><p><code>labels:
  - "com.centurylinklabs.watchtower.enable=false"</code></p><p>Watchtower监控时看到这个标签，就会直接忽略它。</p><p><strong>（3）白名单模式（指定法）</strong></p><p>如果我们希望统一通过标签来管理更新权限，可以在Watchtower的环境变量中加入一行：</p><p><code>- WATCHTOWER_LABEL_ENABLE=true</code></p><p>此时Watchtower默认不会更新任何容器。</p><p>然后，只需要在想被更新的容器上加上下面的白名单标签，Watchtower就会只针对有这条标签的容器进行更新：</p><p><code>labels:
  - "com.centurylinklabs.watchtower.enable=true"</code></p><p>这种机制容错率更高，也更适合NAS老手来使用。</p><h3>3. 更新后自动移除旧镜像</h3><p>Docker的运行机制是这样的，拉取新版本镜像后，旧版本镜像并不会自动删除，而是会变成名为  的悬空镜像（Dangling images）。</p><p>随着咱们容器不断更新，如果不加干预，这些废弃的旧镜像可能会大量挤占NAS的<a href="https://www.smzdm.com/fenlei/yingpan/">硬盘</a>空间。</p><p>为了解决这个痛点，我们只需要在Watchtower中加入环境变量：</p><p><code>- WATCHTOWER_CLEANUP=true</code></p><p>开启这个选项后，一旦 Watchtower成功拉取新镜像并重启了容器，它就会顺手把遗留下来的旧版本镜像彻底删除，释放NAS上的硬盘空间。</p><h3>4. 一次性手动运行模式</h3><p>如果有兄弟不想让它常驻后台，只想在需要的时候更新一下，我们可以在代码的环境变量部分把WATCHTOWER_SCHEDULE 删掉，加上变量：</p><p><code>- WATCHTOWER_RUN_ONCE=true</code></p><p>同时删除自动重启命令：</p><p><code>restart: always</code></p><p>此时Watchtower在部署后会运行一次，完成检查与更新任务后会自动退出，丝毫不占用NAS的日常内存，非常干净利落。</p><p>下一次想要手动更新时，只需要在Container Station选中它，再次启动即可。</p><h2 id="cl_3">总结</h2><p>总体来说，Watchtower这个项目完美地解决了NAS玩家后期维护Docker容器的痛点，它就像一个默默无闻的后台大管家，替咱们完成最耗时、最繁琐的版本追踪和重启工作，并且凭借灵活的配置项，咱们也可以把它调教得极其顺手。</p><p>如果你也被繁琐的手动更新折磨过，强烈建议花个3分钟把它部署在NAS里试试。</p><p>以上就是本期的全部内容了，如果大家在部署过程中遇到什么问题，欢迎在评论区留言交流。也欢迎给飘雷来个点赞、收藏加关注三连击，我们下期再见！</p>
                            
                            
                            
                            
                            
                            
                            
                            
                            
                            
                            
                            
                            
                            
                            
                            

                            
                            
                            
                            
                            
                            
                            
                            
                            
                            <p><img src="/api/transfer/file/MexB6OAiHbqU.png" alt="" ></p>

                        </article></div>