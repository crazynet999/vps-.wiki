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

方法2. 使用脚本自动编译deb安装，适用于Debian (>=8) / Ubuntu 14.04 (Trusty) / 16.04 (Xenial) / 16.10 / Higher

（会自动编译安装所有依赖包，并同时安装simpleobfs plugin）
````
mkdir ./build-area
cd build-area
wget https://github.com/shadowsocks/shadowsocks-libev/raw/master/scripts/build_deb.sh
chmod +x build_deb.sh
./build_deb.sh all
````

方法3. 手动编译安装（Ubuntu 16.04 / Debian 8及以上），在你需要从最新master源码编译时候可以使用这种方式。

先通过git下载源码：
````
git clone https://github.com/shadowsocks/shadowsocks-libev.git
cd shadowsocks-libev
git submodule update --init --recursive
````
安装必须的包：
````
sudo apt-get install --no-install-recommends autoconf automake \
    debhelper pkg-config asciidoc xmlto libpcre3-dev apg pwgen rng-tools \
    libev-dev libc-ares-dev dh-autoreconf libsodium-dev libmbedtls-dev
````
配置文件为：/etc/shadowsocks-libev/config.json，格式说明：
````
{
	"server":"example.com or X.X.X.X",
	"mode":"tcp_and_udp",
	"server_port":443,
	"password":"password",
	"method":"aes-128-gcm",
	"fast_open":true,
	"timeout":60
}

````
````
server：主机域名或者IP地址，尽量填IP

server_port：服务器监听端口

password：密码

method：加密方式 所有支持的加密方式请参照官方文档。这里本人推荐只使用支持AEAD的加密方式，包括以下五种： aes-128-gcm/aes-192-gcm/aes-256-gcm/chacha20-ietf-poly1305/xchacha20-ietf-poly1305
````
````

2
3
4
5
6
# Start
sudo systemctl start shadowsocks-libev.service
# Stop
sudo systemctl stop shadowsocks-libev.service
# Restart
sudo systemctl restart shadowsocks-libev.service
````
https://cokebar.info/archives/767