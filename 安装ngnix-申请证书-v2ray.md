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




