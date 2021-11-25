已经有新安装方式，
https://github.com/v2fly/fhs-install-v2ray

```
sudo apt-get update  
sudo apt-get install wget  
sudo apt-get install vim -y
apt-get update -y && apt-get install curl -y
bash <(curl -L https://raw.githubusercontent.com/v2fly/fhs-install-v2ray/master/install-release.sh)  

移除：

bash <(curl -L https://raw.githubusercontent.com/v2fly/fhs-install-v2ray/master/install-release.sh) --remove
```
````
修改 Log 权限
nobody:nogroup
$ id nobody

uid=65534(nobody) gid=65534(nogroup) groups=65534(nogroup)
# chown -R nobody:nogroup /var/log/v2ray/
nobody:nobody
$ id nobody

uid=65534(nobody) gid=65534(nobody) groups=65534(nobody)
# chown -R nobody:nobody /var/log/v2ray/
````

````
#sudo systemctl daemon-reload
#sudo systemctl enable v2ray
# systemctl start v2ray
# systemctl status v2ray
````
配置文件在：/usr/local/etc/v2ray
迁移
https://github.com/v2fly/fhs-install-v2ray/wiki/Migrate-from-the-old-script-to-this-zh-Hans-CN


以下是以前安装方式……已弃用

```
sudo apt-get update  
sudo apt-get install wget  
sudo apt-get install vim -y
apt-get update -y && apt-get install curl -y
bash <(curl -L -s https://install.direct/go.sh)  
```
说明：官方安装包V2Ray 提供了一个在 Linux 中的自动化安装脚本。这个脚本会自动检测有没有安装过 V2Ray，如果没有，则进行完整的安装和配置；如果之前安装过 V2Ray，则只更新 V2Ray 二进制程序而不更新配置
````
#sudo systemctl daemon-reload
#sudo systemctl enable v2ray
# systemctl start v2ray
# systemctl status v2ray
````

编辑 /etc/v2ray/config.json 文件来配置你需要的代理方式；
运行 service v2ray start 来启动 V2Ray 进程；
之后可以使用 service v2ray start|stop|status|reload|restart|force-reload 控制 V2Ray 的运行。

## config.json配置文件

```
{
    "log": {
        "access": "/var/log/v2ray/access.log",
        "error": "/var/log/v2ray/error.log",
        "loglevel": "warning"
    },
    "inbound": {
        "port": 10000,
        "protocol": "vmess",
        "settings": {
            "clients": [
                {
                    "id": "2149c213-b671-a770-1717-d6a4b5b6b825",
                    "level": 1,
                    "alterId": 28
                }
            ]
        },
        "streamSettings": {
            "network": "kcp",
            "kcpSettings": {
                "mtu": 1350,
                "tti": 20,
                "uplinkCapacity": 5,
                "downlinkCapacity": 100,
                "congestion": false,
                "readBufferSize": 1,
                "writeBufferSize": 1,
                "header": {
                    "type": "utp"
                }
            }
        }
    },
    "outbound": {
        "protocol": "freedom",
        "settings": {}
    },
    "inbounds": [
        {
            "port": 10086,
            "protocol": "shadowsocks",
            "settings": {
                "method": "chacha20-ietf-poly1305",
                "ota": true,
                "password": "XXXXXXXX"
            }
        }
    ],
    "sockopt": {
        "mark": 0,
        "tcpFastOpen": true,
        "tproxy": "off"
    },
    "outbounds": [
        {
            "protocol": "freedom",
            "settings": {}
        }
    ],
    "inboundDetour": [],
    "outboundDetour": [
        {
            "protocol": "blackhole",
            "settings": {},
            "tag": "blocked"
        }
    ],
    "routing": {
        "strategy": "rules",
        "settings": {
            "rules": [
                {
                    "type": "field",
                    "ip": [
                        "0.0.0.0/8",
                        "10.0.0.0/8",
                        "100.64.0.0/10",
                        "127.0.0.0/8",
                        "169.254.0.0/16",
                        "172.16.0.0/12",
                        "192.0.0.0/24",
                        "192.0.2.0/24",
                        "192.168.0.0/16",
                        "198.18.0.0/15",
                        "198.51.100.0/24",
                        "203.0.113.0/24",
                        "::1/128",
                        "fc00::/7",
                        "fe80::/10"
                    ],
                    "outboundTag": "blocked"
                }
            ]
        }
    }
}
```


https://toutyrater.github.io/prep/install.html（官方安装方法2脚本安装）



hoc上安装和卸载的帖子：

安装v2ray 
bash <(curl -L -s https://install.direct/go.sh)
cat /etc/v2ray/config.json
service v2ray start

卸载
停用并卸载服务（systemd）：
````
systemctl stop v2ray
systemctl disable v2ray
````
停用并卸载服务（sysv）：
````
service v2ray stop
update-rc.d -f v2ray remove
````
然后删除以下文件：
````
rm -rf /etc/v2ray/*
rm -rf /usr/bin/v2ray/* 
rm -rf /var/log/v2ray/* 
rm -rf /lib/systemd/system/v2ray.service 
rm -rf /etc/init.d/v2ray
````

## config.json配置文件（增加：tcpFastOpen，"policy"， "alterId": 64）

```
{
  "log": {
    "access": "/var/log/v2ray/access.log",
    "error": "/var/log/v2ray/error.log",
    "loglevel": "warning"
  },
  "inbound": {
    "port": 10000,
    "protocol": "vmess",
    "settings": {
      "clients": [
        {
          "id": "2149c213-b671-a770-1717-d6a4b5b6b825",
          "level": 1,
          "alterId": 64
        }
      ]
    },
    "streamSettings": {
      "network": "kcp",
      "kcpSettings": {
        "mtu": 1350,
        "tti": 20,
        "uplinkCapacity": 20,
        "downlinkCapacity": 1000,
        "congestion": false,
        "readBufferSize": 1,
        "writeBufferSize": 1,
        "header": {
          "type": "utp"
        }
      }
    }
  },
  "outbound": {
    "protocol": "freedom",
    "settings": {}
  },
  "inbounds": [
    {
      "port": 10086,
      "protocol": "shadowsocks",
      "settings": {
        "method": "chacha20-ietf-poly1305",
        "ota": true,
        "password": "DRLDRLDRL"
      }
    }
  ],
  "policy": {
    "levels": {
      "1": {
        "handshake": 4,
        "connIdle": 300,
        "uplinkOnly": 2,
        "downlinkOnly": 5,
        "statsUserUplink": false,
        "statsUserDownlink": false,
        "bufferSize": 10240
      }
    },
    "system": {
      "statsInboundUplink": false,
      "statsInboundDownlink": false
    }
  },
  "sockopt": {
    "mark": 0,
    "tcpFastOpen": true,
    "tproxy": "off"
  },
  "outbounds": [
    {
      "protocol": "freedom",
      "settings": {}
    }
  ],
  "inboundDetour": [],
  "outboundDetour": [
    {
      "protocol": "blackhole",
      "settings": {},
      "tag": "blocked"
    }
  ],
  "routing": {
    "strategy": "rules",
    "settings": {
      "rules": [
        {
          "type": "field",
          "ip": [
            "0.0.0.0/8",
            "10.0.0.0/8",
            "100.64.0.0/10",
            "127.0.0.0/8",
            "169.254.0.0/16",
            "172.16.0.0/12",
            "192.0.0.0/24",
            "192.0.2.0/24",
            "192.168.0.0/16",
            "198.18.0.0/15",
            "198.51.100.0/24",
            "203.0.113.0/24",
            "::1/128",
            "fc00::/7",
            "fe80::/10"
          ],
          "outboundTag": "blocked"
        }
      ]
    }
  }
}
```
