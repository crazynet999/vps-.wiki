https://tophat.top/posts/98b102d8.html

官方网站：https://caddyserver.com/docs/download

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

