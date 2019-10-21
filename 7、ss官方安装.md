官方链接：https://github.com/shadowsocks/shadowsocks-libev

Ubuntu 16.10 or higher
````
sudo apt update
sudo apt install shadowsocks-libev
sudo apt autoremove shadowsocks-libev
````
````
# Edit the configuration file
sudo vim /etc/shadowsocks-libev/config.json
````
````
{
"server":"0.0.0.0",
    "server_port":10086,
    "local_address":"127.0.0.1",
    "local_port":8087,
    "password":"DRLDRLDRL",
    "timeout":300,
    "method":"chacha20-ietf-poly1305",
    "plugin":"obfs-server",
    "plugin_opts":"obfs=http;fast-open",
    "fast_open":true
}
````
````
# Start the service
sudo /etc/init.d/shadowsocks-libev start    # for sysvinit, or
sudo systemctl start shadowsocks-libev      # for systemd
````


如有必要则添加到开机启动项中



sudo systemctl enable shadowsocks-libev #开机启动
sudo systemctl disable
