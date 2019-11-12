* 2Ray 进阶配置 WebSocket+TLS+Nginx https://www.ecsoe.com/archives/38.html
* 启用 https 简单免费的 Let's Encrypt SSL证书配置 HTTPS https://segmentfault.com/a/1190000012343679
* v2ray +tls + websocket + nginx 配置与使用  [https://www.xpath.org/blog/001531048571577582cfa0ea2804e5f9cb224de052a4975000](https://www.xpath.org/blog/001531048571577582cfa0ea2804e5f9cb224de052a4975000/)
* Let's Encrypt 使用教程，免费的SSL证书，让你的网站拥抱 [https://diamondfsd.com/lets-encrytp-hand-https](https://diamondfsd.com/lets-encrytp-hand-https/)

## 安装nginx,[链接（如何在Ubuntu 18.04上安装Nginx）](https://www.howtoing.com/how-to-install-nginx-on-ubuntu-18-04)
````
sudo apt update
sudo apt install nginx
````
之后调整防火墙（链接里面有方法）
nginx配置文件：
````
sudo vim /etc/nginx/sites-available/default
````

启动
````
sudo systemctl status nginx
sudo systemctl start nginx
http://your_server_ip
````

# # 申请证书 https://certbot.eff.org 参考网址[链接](https://segmentfault.com/a/1190000012343679)
我这里是到以上网站去，按照网站提供的官方方法
````
sudo apt-get update
sudo apt-get install software-properties-common
sudo add-apt-repository universe
sudo add-apt-repository ppa:certbot/certbot
sudo apt-get update

sudo apt-get install certbot python-certbot-nginx

sudo certbot certonly --nginx  #仅安装证书
sudo certbot certonly --nginx -d pr.ttan.wang #指定安装证书，可以增加不同证书

# 证书自动更新
crontab -e
#添加：
10 1 * */2 * certbot renew --pre-hook "systemctl stop nginx" --post-hook "systemctl start nginx"

这个 cron 计划，意思是 每隔两个月的凌晨 1:10 执行更新操作。
--pre-hook 这个参数表示执行更新操作之前要做的事情，因为我用的 --standalone 模式的证书，所以需要停止 nginx 服务，解除端口占用。
--post-hook 这个参数表示执行更新操作完成后要做的事情，这里就恢复 nginx 服务的启用。
````


##新建一个Nginx站点配置文件：引用网址[链接](https://www.ecsoe.com/archives/38.html)
````
vi /etc/nginx/conf.d/v2ray.conf
````
写入：
````
server {
    listen       443 ssl;
    server_name  us2.ttan.gq;

    ssl_certificate    /etc/letsencrypt/live/us2.ttan.gq/fullchain.pem;
    ssl_certificate_key    /etc/letsencrypt/live/us2.ttan.gq/privkey.pem;
    ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
    ssl_ciphers ECDHE-RSA-AES128-GCM-SHA256:HIGH:!aNULL:!MD5:!RC4:!DHE;
    ssl_prefer_server_ciphers on;
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 10m;
    error_page 497  https://$host$request_uri;

location /ray {
    proxy_pass       http://127.0.0.1:10000;
    proxy_redirect             off;
    proxy_http_version         1.1;
    proxy_set_header Upgrade   $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_set_header Host      $http_host;
    }
}
````

客户端、服务器、nginx三个文件的路径要一致





