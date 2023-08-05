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
# 3. 折腾过后建议用acme.sh 工具申请，然后指定证书方式 官方教程：https://github.com/acmesh-official/acme.sh/wiki/%E8%AF%B4%E6%98%8E

DNS API方式申请，简单
````
apt-get install socat  #安装依赖
curl  https://get.acme.sh | sh -s email=my@example.com  #安装,安装完之后关掉ssl窗口再打开才能启用

````
https://github.com/Neilpang/acme.sh/wiki/dnsapi
````
export CF_Key="sdfsdfsdfljlbjkljlkjsdfoiwje"
export CF_Email="xxxx@sss.com"
好的，让我们现在颁发证书：

acme.sh --issue --dns dns_cf -d 3XXXXX.xyz -d *.3XXXXX.xyz
DP_Id和DP_Key将被保存~/.acme.sh/account.conf，需要时会被重用。

````
![显示成功证书](https://github.com/crazynet999/vps-/blob/master/zhengshu.jpg)
[Let's Encrypt 泛域名 SSL 证书——这个教程步骤对的](https://blog.iwyc.cn/ssl)
4. [Let's Encrypt 泛域名证书申请及配置](https://learnku.com/articles/13496/lets-encrypt-pan-domain-name-application-and-configuration)
5. [acme.sh说明](https://github.com/Neilpang/acme.sh/wiki/%E8%AF%B4%E6%98%8E)
6. [使用Caddy申请免费的Let’s Encrypt泛域名SSL证书](https://www.moerats.com/archives/900/)


https://github.com/Neilpang/acme.sh/wiki/%E8%AF%B4%E6%98%8E

用以下方式拷贝证书到相应目录，其中/etc/ssl/caddy目录要给予777权限
````
acme.sh  --install-cert  -d  2XXXXX.xyz   \
        --key-file   /etc/ssl/caddy/2XXXXX.xyz/2XXXXX.xyz.key \
        --fullchain-file /etc/ssl/caddy/2XXXXX.xyz/fullchain.cer \
        --reloadcmd  "service caddy force-reload"
````
````
acme.sh --install-cert -d 3XXXXX.xyz \
--key-file       /etc/caddy/key.pem  \
--fullchain-file /etc/caddy/cert.pem \
--reloadcmd     "service caddy force-reload" \
--reloadcmd     "service aria2 force-reload"
````
删除：acme.sh 然后执行 acme.sh --uninstall
然后再删除 ~/.acme.sh/ 目录.

[手动更新证书](https://www.log-ing.com/%E6%89%8B%E5%8A%A8%E6%9B%B4%E6%96%B0acme-sh%E4%BB%A5%E5%8F%8Alets-encrypt%E7%9A%84ssl%E8%AF%81%E4%B9%A6/)
````
#1.更新acme.sh
acme.sh --upgrade

#2.查看所有本地证书
acme.sh --showcsr 

#3.指定证书更新：
acme.sh --renew  -d 2XXXXX.xyz -d *.2XXXXX.xyz 
#或者自动更新所有需更新的证书（参考：https://www.firegod.cn/2018/07/acme_sh-request-cert/）
acme.sh --renew-all
````


````
如果你使用官方脚本下载的caddy:

curl https://getcaddy.com | bash -s personal
那么Caddy的二进制文件存放在目录/usr/local/bin/caddy中，如果是手动安装，可能在目录/usr/bin/caddy中。

删除方法是删除二进制文件并停止服务:

rm /usr/local/bin/caddy
systemctl disable caddy.service
记得手动kill进程，卸载即可完成。

还要删除etc下的caddy.serve
````

