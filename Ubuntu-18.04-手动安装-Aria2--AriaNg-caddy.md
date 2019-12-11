* [从零开始在Ubuntu上搭建 V2Ray h2 + tls + web 代理服务](https://canmipai.com/index.php/2018/06/28/v2ray_h2_web_tutorial/)
* [caddy官方脚本一键安装与使用](https://medium.com/@jestem/caddy%E5%AE%98%E6%96%B9%E8%84%9A%E6%9C%AC%E4%B8%80%E9%94%AE%E5%AE%89%E8%A3%85%E4%B8%8E%E4%BD%BF%E7%94%A8-1e6d25154804)
* [Ubuntu 18.04 手动安装 Aria2 并使用 AriaNg 进行下载管理](https://timelate.com/archives/install-aria2-and-ariang-on-ubuntu.html)
* [基于v2ray的websocket+tls+web实现安全网络代理](https://www.conum.cn/share/191.html)https://www.conum.cn/share/191.html
* caddy 安装与配置[caddy 安装与配置](https://tophat.top/posts/47d46cc9.html)

第一步：安装Aria2
第二步：安装ariaNG
第三步：安装caddy
第四步：安装V2ray


* 安装Aria2

安装依赖：
````
apt-get update && apt-get install build-essential -y
````
获取 Aria2 最新版本号，终端中执行如下命令自动获取版本：
````
aria2_new_ver=$(wget --no-check-certificate -qO- https://api.github.com/repos/q3aql/aria2-static-builds/releases | grep -o '"tag_name": ".*"' |head -n 1| sed 's/"//g;s/v//g' | sed 's/tag_name: //g') && echo -e "${aria2_new_ver}"
````
命令执行后返回版本号，例如 1.34.0 。如果返回值为空，说明自动获取版本号失败，需要手动获取最新版本号。点此访问 Github 的 Releases 页面查看版本号，例如 1.34.0 ，然后终端中执行如下命令对 aria2_new_ver 进行赋值：
````
aria2_new_ver="1.34.0"
````
安装 Aria2
终端中执行如下命令下载最新版预编译 Aria2 软件包：
````
wget -N --no-check-certificate "https://github.com/q3aql/aria2-static-builds/releases/download/v${aria2_new_ver}/aria2-${aria2_new_ver}-linux-gnu-64bit-build1.tar.bz2"
````
对 Aria2_Name 进行赋值：
````
Aria2_Name="aria2-${aria2_new_ver}-linux-gnu-64bit-build1"
````
解压缩软件包：
````
tar jxvf "${Aria2_Name}.tar.bz2" && rm -rf "${Aria2_Name}.tar.bz2" && mv "${Aria2_Name}" "aria2" && cd "aria2/"
````
安装 Aria2 ：
````
make install
chmod +x aria2c
````
创建 Aria2 工作目录：
````
mkdir /home/download  #下载文件存储目录
mkdir "/root/.aria2"  #配置文件存放目录
vim /root/.aria2/aria2.conf
````
配置文件要更改相应参数，下载目录、参数
````
## '#'开头为注释内容, 选项都有相应的注释说明, 根据需要修改 ##
## 被注释的选项填写的是默认值, 建议在需要修改时再取消注释  ##

## 文件保存相关 ##

# 文件的保存路径(可使用绝对路径或相对路径), 默认: 当前启动位置
dir=/home/download
# 启用磁盘缓存, 0为禁用缓存, 需1.16以上版本, 默认:16M
#disk-cache=32M
# 文件预分配方式, 能有效降低磁盘碎片, 默认:prealloc
# 预分配所需时间: none < falloc ? trunc < prealloc
# falloc和trunc则需要文件系统和内核支持
# NTFS建议使用falloc, EXT3/4建议trunc, MAC 下需要注释此项
# file-allocation=none
# 断点续传
continue=true

## 下载连接相关 ##

# 最大同时下载任务数, 运行时可修改, 默认:5
max-concurrent-downloads=100
# 同一服务器连接数, 添加时可指定, 默认:1
max-connection-per-server=5
# 最小文件分片大小, 添加时可指定, 取值范围1M -1024M, 默认:20M
# 假定size=10M, 文件为20MiB 则使用两个来源下载; 文件为15MiB 则使用一个来源下载
min-split-size=10M
# 单个任务最大线程数, 添加时可指定, 默认:5
split=20
# 整体下载速度限制, 运行时可修改, 默认:0
max-overall-download-limit=40M
# 单个任务下载速度限制, 默认:0
#max-download-limit=0
# 整体上传速度限制, 运行时可修改, 默认:0
max-overall-upload-limit=40M
# 单个任务上传速度限制, 默:0
#max-upload-limit=2M
# 禁用IPv6, 默认:false
disable-ipv6=false

## 进度保存相关 ##

# 从会话文件中读取下载任务
input-file=/root/.aria2/aria2.session
# 在Aria2退出时保存`错误/未完成`的下载任务到会话文件
save-session=/root/.aria2/aria2.session
# 定时保存会话, 0为退出时才保存, 需1.16.1以上版本, 默认:0
save-session-interval=60

## RPC相关设置 ##

# 启用RPC, 默认:false
enable-rpc=true
# 允许所有来源, 默认:false
rpc-allow-origin-all=true
# 允许非外部访问, 默认:false
rpc-listen-all=true
# 事件轮询方式, 取值:[epoll, kqueue, port, poll, select], 不同系统默认值不同
#event-poll=select
# RPC监听端口, 端口被占用时可以修改, 默认:6800
rpc-listen-port=6800
# 设置的RPC授权令牌, v1.18.4新增功能, 取代 --rpc-user 和 --rpc-passwd 选项
rpc-secret=timelate.com
# 设置的RPC访问用户名, 此选项新版已废弃, 建议改用 --rpc-secret 选项
#rpc-user=<USER>
# 设置的RPC访问密码, 此选项新版已废弃, 建议改用 --rpc-secret 选项
#rpc-passwd=<PASSWD>
# 是否启用 RPC 服务的 SSL/TLS 加密,
# 启用加密后 RPC 服务需要使用 https 或者 wss 协议连接
rpc-secure=false
# 在 RPC 服务中启用 SSL/TLS 加密时的证书文件(.pem/.crt)
#rpc-certificate=/etc/letsencrypt/live/example.com/fullchain.pem
# 在 RPC 服务中启用 SSL/TLS 加密时的私钥文件(.key)
#rpc-private-key=/etc/letsencrypt/live/example.com/privkey.pem

## BT/PT下载相关 ##

# 当下载的是一个种子(以.torrent结尾)时, 自动开始BT任务, 默认:true
follow-torrent=true
# BT监听端口, 当端口被屏蔽时使用, 默认:6881-6999
listen-port=51413
# 单个种子最大连接数, 默认:55
#bt-max-peers=55
# 打开DHT功能, PT需要禁用, 默认:true
enable-dht=true
# 打开IPv6 DHT功能, PT需要禁用
enable-dht6=true
# DHT网络监听端口, 默认:6881-6999
#dht-listen-port=6881-6999
# 本地节点查找, PT需要禁用, 默认:false
bt-enable-lpd=true
# 种子交换, PT需要禁用, 默认:true
enable-peer-exchange=true
# 每个种子限速, 对少种的PT很有用, 默认:50K
#bt-request-peer-speed-limit=50K
# 客户端伪装, PT需要
peer-agent=Transmission/2.92
peer-id-prefix=-TR2920-
# 当种子的分享率达到这个数时, 自动停止做种, 0为一直做种, 默认:1.0
seed-ratio=20.0
# 强制保存会话, 即使任务已经完成, 默认:false
# 较新的版本开启后会在任务完成后依然保留.aria2文件
force-save=true
# BT校验相关, 默认:true
bt-hash-check-seed=true
# 继续之前的BT任务时, 无需再次校验, 默认:false
bt-seed-unverified=true
# 保存磁力链接元数据为种子文件(.torrent文件), 默认:false
bt-save-metadata=false
````
下载 DHT 文件，提高 BT 下载速度：
````
wget --no-check-certificate -O "/root/.aria2/dht.dat" "https://raw.githubusercontent.com/xxoocn/doubi/master/other/Aria2/dht.dat"
````
创建 session 用于存放下载任务：
````
echo '' > /root/.aria2/aria2.session
````
添加 Aria2 服务
````
wget --no-check-certificate https://raw.githubusercontent.com/xxoocn/doubi/master/service/aria2_debian -O /etc/init.d/aria2 && chmod +x /etc/init.d/aria2 && update-rc.d -f aria2 defaults
/etc/init.d/aria2 start
````
命令执行后终端返回信息如下，提示 Aria2 启动成功。
````
Aria2 简单配置信息：

 地址   : 35.241.85.250
 端口   : 6800
 密码   : timelate.com
 目录   : /home/download

[信息] Aria2 启动成功 !
````
使用如下命令对 Aria2 进行管理：
````
/etc/init.d/aria2 start    #启动 Aria2
/etc/init.d/aria2 stop     #停止 Aria2
/etc/init.d/aria2 restart  #重启 Aria2
/etc/init.d/aria2 status   #查询 Aria2 状态
````
* 安装前端 AriaNg
创建网站目录
````
mkdir /var/www/AriaNg && cd /var/www/AriaNg
````
直接在https://ariang.mayswind.net/下载 daily build，
然后解压缩拷贝到目录下，更改文件名为：AriaNg


## 安装Caddy

官方脚本安装 [链接，下载安装链接生成页面](https://caddyserver.com/v1/download)
选择点击下面的就可以安装
````
curl https://getcaddy.com | bash -s personal
````
若需安装插件
````
curl https://getcaddy.com | bash -s personal http.git,dns
````
创建配置文件放到 /etc/caddy 目录
````
sudo mkdir /etc/caddy
sudo touch /etc/caddy/Caddyfile
sudo chown -R root:www-data /etc/caddy
#配置ssl证书目录
sudo mkdir /etc/ssl/caddy
sudo chown -R www-data:root /etc/ssl/caddy
sudo chmod 0770 /etc/ssl/caddy
````
配置网站目录
````
sudo mkdir /var/www
sudo chown www-data:www-data /var/www
````
下载服务配置文件
````
sudo curl -s  https://raw.githubusercontent.com/mholt/caddy/master/dist/init/linux-systemd/caddy.service  -o /etc/systemd/system/caddy.service
````
将caddy.service文件中以下三项配置选项的注释符删除
````
CapabilityBoundingSet=CAP_NET_BIND_SERVICE
AmbientCapabilities=CAP_NET_BIND_SERVICE
NoNewPrivileges=true
````
````
sudo systemctl daemon-reload
sudo systemctl enable caddy.service # 设置 caddy 服务自启动
sudo systemctl status caddy.service # 查看 caddy 状态
sudo systemctl start caddy
sudo systemctl restart caddy
sudo systemctl status caddy
````
启动前可能还需要运行
````
ulimit -n 8192
````

一个简单的websocket加静态网站配置
````
www.google.com
{
  log /var/log/caddy/access.log
  tls google@gmail.com
  proxy /caressr 127.0.0.1:10000 {
    websocket
    header_upstream -Origin
  }
  root /var/www/
}
````
给log路径赋权
````
sudo chown www-data:www-data /var/log/caddy
````
![https://github.com/crazynet999/vps-/blob/master/caddy%E8%AE%BE%E7%BD%AE.png](https://github.com/crazynet999/vps-/blob/master/caddy%E8%AE%BE%E7%BD%AE.png)

* * 配置全域名证书教程
1. 如果要用caddy自己申请，则安装caddy的时候需要安装相应的插件如tls.dns.cloudflare，在安装时选择
2. export没有成功，自己在caddy.service 文件（/etc/systemd/system/caddy.service）中设置 dns 服务商，添加#部分
````
Environment=CADDYPATH=/etc/ssl/caddy
Environment=CLOUDFLARE_EMAIL=xxx@xxx.xxx   # 添加CLOUDFLARE用户邮箱
Environment=CLOUDFLARE_API_KEY=xxx         # 添加CLOUDFLARE的Global API Key。My Profile > API Keys
````
3. 折腾过后建议用acme.sh 工具申请，然后指定证书方式

DNS API方式申请，简单
````
apt-get install socat  #安装依赖
curl https://get.acme.sh | sh  #安装,安装完之后关掉ssl窗口再打开才能启用

````
https://github.com/Neilpang/acme.sh/wiki/dnsapi
````
DNSPod.cn Option:
DNSPod.cn域API选项要求您首先登录帐户以获得DNSPod API密钥和ID。

export DP_Id="1234"
export DP_Key="sADDsdasdgdsf"
好的，让我们现在颁发证书：

acme.sh --issue --dns dns_dp -d example.com -d www.example.com
DP_Id和DP_Key将被保存~/.acme.sh/account.conf，需要时会被重用。

````
[Let's Encrypt 泛域名 SSL 证书——这个教程步骤对的](https://blog.iwyc.cn/ssl)
4. [Let's Encrypt 泛域名证书申请及配置](https://learnku.com/articles/13496/lets-encrypt-pan-domain-name-application-and-configuration)
5. [acme.sh说明](https://github.com/Neilpang/acme.sh/wiki/%E8%AF%B4%E6%98%8E)
6. [使用Caddy申请免费的Let’s Encrypt泛域名SSL证书](https://www.moerats.com/archives/900/)


https://github.com/Neilpang/acme.sh/wiki/%E8%AF%B4%E6%98%8E
提示：目前使用为全局，但是没有指定证书，是不是直接用以下，未知。
````
acme.sh  --installcert  -d  <domain>.com   \
        --key-file   /etc/ssl/caddy/acme/acme-v02.api.letsencrypt.org/sites/ttan.top/ttan.top.key \
        --fullchain-file /etc/ssl/caddy/acme/acme-v02.api.letsencrypt.org/sites/ttan.top/fullchain.cer \
        --reloadcmd  "service nginx force-reload"
````

删除：acme.sh 然后执行 acme.sh --uninstall
然后再删除 ~/.acme.sh/ 目录.