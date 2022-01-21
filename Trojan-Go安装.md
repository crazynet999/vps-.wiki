https://libertyleadingnetwork.blogspot.com/2020/12/trojan-go.html

https://qoant.com/2020/06/vps-with-trojan-go/

以0.10.6为例，网址在：https://github.com/p4gefau1t/trojan-go/releases
````
wget https://github.com/p4gefau1t/trojan-go/releases/download/v0.10.6/trojan-go-linux-amd64.zip
unzip -o trojan-go-linux-amd64.zip -d /usr/local/bin/trojan-go
rm trojan-go-linux-amd64.zip

mkdir -p /usr/local/etc/trojan-go
vi  /usr/local/etc/trojan-go/config.json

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