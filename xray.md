### 安装xray
官方网站：https://github.com/XTLS/Xray-install


通过 SNI 回落功能实现伪装与按域名分流 链接[https://xtls.github.io/document/level-1/fallbacks-with-sni.html#%E5%BA%94%E7%94%A8%E6%83%85%E6%99%AF](https://xtls.github.io/document/level-1/fallbacks-with-sni.html#%E5%BA%94%E7%94%A8%E6%83%85%E6%99%AF)


实现以下目标
````
VLESS over TCP with XTLS（数倍性能，首选方式）
VLESS over TCP with TLS
VLESS over WS with TLS
VMess over TCP with TLS
VMess over WS with TLS
Trojan over TCP with TLS
````

````
bash -c "$(curl -L https://github.com/XTLS/Xray-install/raw/main/install-release.sh)" @ install -u root          #官方安装
bash -c "$(curl -L https://github.com/XTLS/Xray-install/raw/main/install-release.sh)" @ install-geodata  #Update geoip.dat and geosite.dat only

bash -c "$(curl -L https://github.com/XTLS/Xray-install/raw/main/install-release.sh)" @ remove            #卸载
cat /proc/sys/kernel/random/uuid # 粘贴到VPS运行即可生成 UUID
````

安装完毕以后，在VPS目录 /usr/local/etc/xray 找到 config,json 文件，贴入下面的配置文件

````
{
    "log": {
        "loglevel": "warning"
    },
    "inbounds": [
        {
            "port": 443,
            "protocol": "vless",
            "settings": {
                "clients": [
                    {
                        "id": "9XXXXXX", // 填写你的 UUID
                        "flow": "xtls-rprx-direct",
                        "level": 0,
                        "email": "crazynet999@gmail.com"
                    }
                ],
                "decryption": "none",
                "fallbacks": [
                    {
                        "dest": 1310, // 默认回落到 Xray 的 Trojan 协议
                        "xver": 1
                    },
                    {
                        "path": "/websocket", // 必须换成自定义的 PATH
                        "dest": 1234,
                        "xver": 1
                    },
                    {
                        "path": "/vmesstcp", // 必须换成自定义的 PATH
                        "dest": 2345,
                        "xver": 1
                    },
                    {
                        "path": "/vmessws", // 必须换成自定义的 PATH
                        "dest": 3456,
                        "xver": 1
                    }
                ]
            },
            "streamSettings": {
                "network": "tcp",
                "security": "xtls",
                "xtlsSettings": {
                    "alpn": [
                        "http/1.1"
                    ],
                    "certificates": [
                        {
                            "certificateFile": "/etc/ssl/fullchain.pem",               // 换成你的证书，绝对路径
                            "keyFile": "/etc/ssl/key.pem"     // 换成你的私钥，绝对路径
                        }
                    ]
                }
            }
        },
        {
            "port": 1310,
            "listen": "127.0.0.1",
            "protocol": "trojan",
            "settings": {
                "clients": [
                    {
                        "password": "XXXXXX", // 填写你的密码
                        "level": 0,
                        "email": "crazynet999@gmail.com"
                    }
                ],
                "fallbacks": [
                    {
                        "dest": 80 // 或者回落到其它也防探测的代理
                    }
                ]
            },
            "streamSettings": {
                "network": "tcp",
                "security": "none",
                "tcpSettings": {
                    "acceptProxyProtocol": true
                }
            }
        },
        {
            "port": 1234,
            "listen": "127.0.0.1",
            "protocol": "vless",
            "settings": {
                "clients": [
                    {
                        "id": "XXXXXX-XXXX-XXXX-XXXXX-XXXXXXXXXXX", // 填写你的 UUID
                        "level": 0,
                        "email": "crazynet999@gmail.com"
                    }
                ],
                "decryption": "none"
            },
            "streamSettings": {
                "network": "ws",
                "security": "none",
                "wsSettings": {
                    "acceptProxyProtocol": true, // 提醒：若你用 Nginx/Caddy 等反代 WS，需要删掉这行
                    "path": "/websocket" // 必须换成自定义的 PATH，需要和分流的一致
                }
            }
        },
        {
            "port": 2345,
            "listen": "127.0.0.1",
            "protocol": "vmess",
            "settings": {
                "clients": [
                    {
                        "id": "XXXXXX-XXXX-XXXX-XXXXX-XXXXXXXXXXX", // 填写你的 UUID
                        "level": 0,
                        "email": "crazynet999@gmail.com"
                    }
                ]
            },
            "streamSettings": {
                "network": "tcp",
                "security": "none",
                "tcpSettings": {
                    "acceptProxyProtocol": true,
                    "header": {
                        "type": "http",
                        "request": {
                            "path": [
                                "/vmesstcp" // 必须换成自定义的 PATH，需要和分流的一致
                            ]
                        }
                    }
                }
            }
        },
        {
            "port": 3456,
            "listen": "127.0.0.1",
            "protocol": "vmess",
            "settings": {
                "clients": [
                    {
                        "id": "XXXXXX-XXXX-XXXX-XXXXX-XXXXXXXXXXX", // 填写你的 UUID
                        "level": 0,
                        "email": "crazynet999@gmail.com"
                    }
                ]
            },
            "streamSettings": {
                "network": "ws",
                "security": "none",
                "wsSettings": {
                    "acceptProxyProtocol": true, // 提醒：若你用 Nginx/Caddy 等反代 WS，需要删掉这行
                    "path": "/vmessws" // 必须换成自定义的 PATH，需要和分流的一致
                }
            }
        }
    ],
    "outbounds": [
        {
            "protocol": "freedom"
        }
    ]
}

````
````
# 测试 Xray 配置文件是否可用
xray -test -config /usr/local/etc/xray/config.json
# 开机启用 Xray
systemctl enable xray
# 开启 Xray
systemctl start xray
# 停止 Xary
systemctl stop xray
# 重启 Xray
systemctl restart xray
# 查看 Xray 服务状态
systemctl status xray | cat
````

[回落 (fallbacks) 功能简析（官方）](https://xtls.github.io/Xray-docs-next/document/level-1/fallbacks-lv1.html#_1-%E5%9B%9E%E9%A1%BE%E3%80%8A%E5%B0%8F%E5%B0%8F%E7%99%BD%E7%99%BD%E8%AF%9D%E6%96%87%E3%80%8B%E4%B8%AD%E7%9A%84%E5%9B%9E%E8%90%BD)

这里是由xray做前端，监听443端口，判断流量，然后分给xray和80端口

### 安装nunix

官方说默认监听80端口，不需要在进行配置都可以使用了 修改了/etc/nginx/sites-enabled（详见500G的配置）


````
apt install curl tar nginx -y

配置目录文件:/etc/nginx/nginx.conf
````
````
user  root;
worker_processes  1;
#error_log  /etc/nginx/error.log warn;
#pid    /var/run/nginx.pid;
events {
    worker_connections  1024;
}
http {
    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;
    log_format  main  '\$remote_addr - \$remote_user [\$time_local] "\$request" '
                      '\$status \$body_bytes_sent "\$http_referer" '
                      '"\$http_user_agent" "\$http_x_forwarded_for"';
    #access_log  /etc/nginx/access.log  main;
    sendfile        on;
    #tcp_nopush     on;
    keepalive_timeout  120;
    client_max_body_size 20m;
    #gzip  on;
server {
    listen 127.0.0.1:80;
    server_name  us2.us0002.ml;
    root /usr/share/nginx/html;
    index index.php index.html index.htm;
}

server {
    listen       0.0.0.0:80;
    server_name  us2.us0002.ml;
    return 301 https://us2.us0002.ml$request_uri;
}
}
````
````
systemctl enable nginx #开机启动
systemctl restart nginx #重启
systemctl status nginx  #查看状态
systemctl start nginx

````




### acme.sh 配置自动续签 SSL 证书

安装
````
apt-get install socat  #安装依赖
curl https://get.acme.sh | sh -s email=crazynet999@gmail.com
acme.sh --register-account -m crazynet999@gmail.com
acme.sh --upgrade --auto-upgrade  #开启自动更新
````
````
export CF_Key="sdfsdfsdfljlbjkljlkjsdfoiwje"
export CF_Email="xxxx@sss.com"
好的，让我们现在颁发证书：

acme.sh  --set-default-ca  --server letsencrypt  #将Let’s Encrypt CA设为默认SSL证书签发商 [官网](https://github.com/acmesh-official/acme.sh/wiki/Server)

acme.sh --issue --dns dns_cf -d 3XXXXX.xyz -d *.3XXXXX.xyz #通过DNS方式颁发证书
DP_Id和DP_Key将被保存~/.acme.sh/account.conf，需要时会被重用。

````
````
拷贝证书到目录
# nginx 例子这里采用官方提供的版本
acme.sh --install-cert -d example.com \
--key-file       /etc/ssl/key.pem  \
--fullchain-file /etc/ssl/fullchain.pem \
--reloadcmd     "service nginx force-reload" \
--reloadcmd     "systemctl restart xray" \
--reloadcmd     "systemctl restart aria2"


acme.sh --install-cert -d example.com --fullchain-file /etc/ssl/xray/cert.pem --key-file /etc/ssl/xray/privkey.key --reloadcmd "chown nobody:nogroup -R /etc/ssl/xray && systemctl restart xray" # 安装证书到指定目录并设定自动续签生效指令

acme.sh --install-cert -d *.us0002.ml --key-file /usr/local/etc/xray/private.key --fullchain-file /usr/local/etc/xray/cert.crt --reloadcmd "systemctl restart nginx" --reloadcmd "systemctl restart xray"

chmod -R 777 /etc/ssl

````

### 免费域名可用freessl.cn部署证书

操作方法一：登陆网站》生成自动部署代码》然后到vps申请证书》拷贝证书

操作方法二：需要手动更新
````
###cloudflareAPI方式cf、TK、ML等免费域名不能申请SSL证书，需要通过：
运行
acme.sh --issue -d *.us0002.ml --dns --yes-I-know-dns-manual-mode-enough-go-ahead-please
然后根据提示在cloudflare添加TXT记录
再运行
acme.sh --renew -d *.us0002.ml --dns --yes-I-know-dns-manual-mode-enough-go-ahead-please

强制更新命令：
acme.sh --force --renew -d *.us0002.ml --dns --yes-I-know-dns-manual-mode-enough-go-ahead-please

````
### 自动拷贝
````
acme.sh 会每 60 天检查一次证书并自动更新临期证书。但据我所知是它并不会自动将新证书安装给 xray-core，所以我们需要新增一个系统的自动周期任务来完成这一步。

# 建立一个脚本文件（xray-cert-renew.sh）
vi /usr/local/etc/xray/xray-cert-renew.sh

# 把以下文件拷贝进去

#!/bin/bash

/root/.acme.sh/acme.sh --install-cert -d *.us0002.ml --key-file /usr/local/etc/xray/private.key --fullchain-file /usr/local/etc/xray/cert.crt

echo "Xray Certificates Renewed"
--reloadcmd "systemctl restart nginx" --reloadcmd "systemctl restart xray"
echo "Xray Certificates Renewed"

chmod -R 755 /usr/local/etc/xray
echo "Read Permission Granted for Private Key"

sudo systemctl restart xray
echo "Xray Restarted"

sudo systemctl nginx xray
echo "nginx Restarted"

````
````
# 给这个文件增加【可执行】权限
chmod +x ~/xray/xray-cert-renew.sh

# 运行 crontab -e，添加一个自动任务【每月自动运行一次xray-cert-renew.sh】
crontab -e

# 添加
# 1:00am, 1st day each month, run `xray-cert-renew.sh`
0 1 1 * *   bash /usr/local/etc/xray/xray-cert-renew.sh


````


[使用 acme.sh 配置自动续签 SSL 证书](https://u.sb/acme-sh-ssl/)

### 一些不错的指导 [网址](https://github.com/XTLS/Xray-core/issues/164)

[acme.sh 官方中文指南](https://github.com/acmesh-official/acme.sh/wiki/%E8%AF%B4%E6%98%8E)
````
为啥不需要占用80/443端口？
因为端口验证的方式属于HTTP-01 challenge，通过生成一个指定的特殊路径下的文件，让Let�s Encrypt 的服务器能够访问到来证明这个域名是属于你的，而DNS Challenge是通过向域名添加指定的txt解析来做验证，验证域名的所有权（所以这种方式还能够获得通配符域名）。同时验证通过后'acme.sh'会自动删除掉添加的解析，对DNS信息没有污染~

How to？
[acme.sh 官方中文指南](https://github.com/acmesh-official/acme.sh/wiki/%E8%AF%B4%E6%98%8E)
2.1 安装 acme.sh

curl  https://get.acme.sh | sh
alias acme.sh=~/.acme.sh/acme.sh # Ubuntu 20.04 下大概率需要手动创建别名
2.2 配置 acme.sh DNS参数并申请签发域名证书
以DNSPOD为例，其他DNS详见[acme.sh 适配的DNS解析服务商](https://github.com/acmesh-official/acme.sh/wiki/dnsapi)

# 域名参数
export DP_Id="1234"
export DP_Key="sADDsdasdgdsf"

#签发证书
acme.sh --issue --dns dns_dp -d your.name
2.3 安装证书
签发的证书在~/.acme.sh/your.name下，还需要安装至自定义的目录（别直接加载~/.acme.sh/your.name && 别手动复制，不然后续无法自动更新或报错了就别哭

# nginx 例子这里采用官方提供的版本
acme.sh --install-cert -d example.com \
--key-file       /path/to/keyfile/in/nginx/key.pem  \
--fullchain-file /path/to/fullchain/nginx/cert.pem \
--reloadcmd     "service nginx force-reload" \
--reloadcmd     "service restart xray"


2.4 Xray config
config.json里面记得用绝对路径~

"streamSettings": {
     ...
     "xtlsSettings": {
       ...
       "certificates": [
         {
           "certificateFile": "/etc/ssl/acme/your.name/fullchain.pem",
           "keyFile": "/etc/ssl/acme/your.name/key.pem"
         }
       ]
     }
   }
2.5 Finish & enjoy
````



### 下载伪装网站及部署

````
rm -rf /usr/share/nginx/html/*
cd /usr/share/nginx/html/
wget https://github.com/V2RaySSR/Trojan/raw/master/web.zip
unzip web.zip
systemctl restart nginx
````

### unbunt nginx 卸载重装

````
1.删除nginx，-purge包括配置文件

sudo apt-get --purge remove nginx

2.移除全部不使用的软件包

sudo apt-get autoremove

3.罗列出与nginx相关的软件并删除

dpkg --get-selections|grep nginx

sudo apt-get --purge remove nginx

sudo apt-get --purge remove nginx-common

sudo apt-get --purge remove nginx-core

4.查看nginx正在运行的进程，如果有就kill掉

ps -ef |grep nginx

sudo kill -9 XXX

5.全局查找与nginx相关的文件

sudo  find  /  -name  nginx*

sudo rm -rf file

6.删除列出的所有文件

sudo rm -rf file

7.重装nginx

sudo apt-get update

sudo apt-get install nginx

8 nginx的其他内容

测试nginx配置是否正确

sudo nginx -t
————————————————

原文链接：https://blog.csdn.net/a1007720052/article/details/82255179

````





