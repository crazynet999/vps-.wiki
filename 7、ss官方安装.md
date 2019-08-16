系统：Ubuntu 14.04 and 16.04
要求：libsodium至少1.0.8，但建议：1.0.12 以上 
安装地址：https://github.com/shadowsocks/shadowsocks-libev#linux
（到网站，一行一行的敲）

安装完成后：For Ubuntu 14.04 and 16.04 users, please install from PPA:
````
sudo apt-get install software-properties-common -y
sudo add-apt-repository ppa:max-c-lv/shadowsocks-libev -y
sudo apt-get update
sudo apt install shadowsocks-libev
````
配置文件：
sudo vim /etc/shadowsocks-libev/config.json
````
#server   服务端监听的地址，服务端可填写 0.0.0.0，不然上不去
{
"server":"0.0.0.0", 
"server_port":10086,
"local_address": "127.0.0.1",
"local_port":8087,
"password":"XXXXXXXX",
"timeout":120,
"method":"chacha20-ietf-poly1305",
"fast_open": true
}
````

````
# Start the service
sudo /etc/init.d/shadowsocks-libev start    # for sysvinit, or
sudo systemctl start shadowsocks-libev      # for systemd
````

设置开机自动启动
````
vim /etc/rc.local
````
在 exit 0 这行上边 添加 
````
sudo /etc/init.d/shadowsocks-libev start" 
````