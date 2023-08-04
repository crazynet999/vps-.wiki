https://tophat.top/posts/98b102d8.html

官方网站：https://caddyserver.com/docs/download
````
sudo apt install -y debian-keyring debian-archive-keyring apt-transport-https
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' | sudo gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' | sudo tee /etc/apt/sources.list.d/caddy-stable.list
sudo apt update
sudo apt install caddy

caddy路径： /etc/caddy/Caddyfile
````
````
chown -R caddy:caddy /etc/caddy/   #给caddy用户目录的执行权限
touch /var/log/caddy/caddy.log     #新建caddy日志文件
chown -R caddy:caddy /var/log/caddy/caddy.log    #caddy日志文件执行权限
````


https://caddyserver.com/download
安装插件：
Cloudflare的DNS验证需要Caddy的验证插件，而源安装的版本是不带验证插件的，需要对caddy源文件进行替换，首先去官网下载预编译插件版本源文件，注意选择插件，运行平台后下载。


下载后上传至服务器，并移动源文件至/usr/bin/目录下。

````
Debian，Ubuntu，Raspbian

echo "deb [trusted=yes] https://apt.fury.io/caddy/ /" \
    | sudo tee -a /etc/apt/sources.list.d/caddy-fury.list
sudo apt update
sudo apt install caddy

查看 caddy 的版本信息，以验证是否安装成功
caddy version
````
https://tophat.top/posts/98b102d8.html


````
sudo systemctl daemon-reload
sudo systemctl enable caddy
sudo systemctl start caddy
sudo systemctl restart caddy
sudo systemctl status caddy
sudo systemctl stop caddy
````

Caddy 2生成的SSL证书默认路径

````
/var/lib/caddy/.local/share/caddy/certificates/acme-v02.api.letsencrypt.org-directory/example.com/example.com.crt
/var/lib/caddy/.local/share/caddy/certificates/acme-v02.api.letsencrypt.org-directory/example.com/example.com.key 
````

GO的安装：https://golang.org/doc/install#install
先下载：文中的链接（目前是1.15.3的版本）
然后解压：
````
tar -C /usr/local -xzf go1.15.3.linux-amd64.tar.gz
一般解压缩到（在该/usr/local目录下进行解压）：/usr/local
然后添加变量环境（或者在/etc/profile直接添加）
export PATH=$PATH:/usr/local/go/bin

检查go 版本：go version

如何在Caddy 2中使用DNS提供程序模块，模块地址：
https://caddy.community/t/how-to-use-dns-provider-modules-in-caddy-2/8148

````
````
编译安装caddy
xcaddy工具下载地址：https://github.com/caddyserver/xcaddy/releases
运行：
go get -u github.com/caddyserver/xcaddy/cmd/xcaddy
编译
xcaddy build --with github.com/caddy-dns/cloudflare
xcaddy build启动错误则添加到变量：export PATH=$PATH:/xaddy所在目录
运行完毕，会在你所在目录下生成一个caddy文件，如果是在根目录运行，则在/root/下
拷贝到/usr/bin/caddy下
mv caddy /usr/bin/caddy

到官方网站下载文件caddy.service,网址：https://github.com/caddyserver/dist/tree/master/init
拷贝到：/etc/systemd/system/目录下，
caddy.service要修改刚刚放的caddy和配置文件Caddyfile的路径，保持一致。

````
````
us.us0001.tk {
  root * /usr/share/caddy
  file_server
  tls crazynet999@gmail.com
  tls {
        protocols tls1.2 tls1.3
        ciphers TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384 TLS_ECDHE_ECDSA_WITH_CHACHA20_POLY1305_SHA256
        curves x25519
    }
    @v2ray_websocket {
        path /ray
        header Connection *Upgrade*
        header Connection *upgrade*
        header Upgrade websocket
    }
    reverse_proxy @v2ray_websocket 127.0.0.1:10000
}

````


````
500g.XXXXXX.xyz:443 {
    tls /etc/caddy/cert.pem /etc/caddy/key.pem
  reverse_proxy /ray 127.0.0.1:10000 {
        header_up -Origin
    }
}

download.XXXXXXX.xyz {
     root * /var/www/AriaNg/AriaNg
    file_server {
        index index.html
    }
}



````



Caddy2 编译安装 Cloudflare DNS自动申请证书教程:https://cutenico.best/posts/blogs/caddy2-compile-cloudflare-dns/
CLOUDFLARE_API_TOKEN(不是密匙):https://github.com/caddy-dns/cloudflare/issues/1
Caddy2教程：添加插件，配置webdav等:https://www.yumenaka.net/2020/09/01/caddy2_with_plugin/#-xcaddy
https://caddyserver.com/docs/caddyfile/directives/tls



