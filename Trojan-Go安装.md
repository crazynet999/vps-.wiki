https://libertyleadingnetwork.blogspot.com/2020/12/trojan-go.html

https://qoant.com/2020/06/vps-with-trojan-go/

以0.10.6为例，网址在：https://github.com/p4gefau1t/trojan-go/releases
````
wget https://github.com/p4gefau1t/trojan-go/releases/download/v0.10.6/trojan-go-linux-amd64.zip
unzip -o trojan-go-linux-amd64.zip -d /usr/local/bin/trojan-go
rm trojan-go-linux-amd64.zip

mkdir -p /usr/local/etc/trojan-go
vi  /usr/local/etc/trojan-go/config.json  #编辑启动文件

````

````
{
    "run_type": "server",
    "local_addr": "0.0.0.0",
    "local_port": 8443,
    "remote_addr": "127.0.0.1",
    "remote_port": 80,
    "log_level": 2,
    "password": [
        "DRLDRLDRL"
    ],
    "ssl": {
        "cert": "/var/lib/caddy/.local/share/caddy/certificates/acme-v02.api.letsencrypt.org-directory/us2.usk2ray2.ml/us2.usk2ray2.ml.crt",
        "key": "/var/lib/caddy/.local/share/caddy/certificates/acme-v02.api.letsencrypt.org-directory/us2.usk2ray2.ml/us2.usk2ray2.ml.key",
        "sni": "us2.usk2ray2.ml"
    },
    "websocket": {
    "enabled": true,
    "path": "/trojan",
    "host": "us2.usk2ray2.ml"
    }，
    "router":{
        "enabled": true,
        "block": [
            "geoip:private"
        ]
    }
}

````

````
vi /etc/systemd/system/trojan-go.service #设置开启启动文件

````
````
[Unit]
Description=Trojan-Go - An unidentifiable mechanism that helps you bypass GFW
Documentation=https://p4gefau1t.github.io/trojan-go/
After=network.target nss-lookup.target

[Service]
CapabilityBoundingSet=CAP_NET_ADMIN CAP_NET_BIND_SERVICE
AmbientCapabilities=CAP_NET_ADMIN CAP_NET_BIND_SERVICE
NoNewPrivileges=true
ExecStart=/usr/local/bin/trojan-go/trojan-go -config /usr/local/etc/trojan-go/config.json
Restart=on-failure
RestartSec=10s
LimitNOFILE=infinity

[Install]
WantedBy=multi-user.target


````
````
systemctl enable trojan-go
systemctl start trojan-go
systemctl restart trojan-go
systemctl status trojan-go
````

caddy配置
````
us2.us0002.ml {
  root * /usr/share/caddy
  file_server
  tls {
        protocols tls1.2 tls1.3
        ciphers TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384 TLS_ECDHE_ECDSA_WITH_CHACHA20_POLY1305_SHA256
        curves x25519
    }
}


````
