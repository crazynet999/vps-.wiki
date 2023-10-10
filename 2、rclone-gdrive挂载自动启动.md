
```
sudo apt-get update  
sudo apt-get install wget  
sudo apt-get install vim
apt-get update -y && apt-get install curl -y
```


### 安装aria2，我这里选择一键安装，网址：https://www.xiaoz.me/archives/11250   项目地址：https://github.com/helloxz/ccaa

#如果是Debian or Ubuntu用户
```
apt-get install -y wget unzip curl
```
#下面的命令通用，直接复制
```
wget https://github.com/helloxz/ccaa/archive/master.zip && unzip master.zip
cd ccaa-master && chmod +x *.sh && ./ccaa.sh
```

#启动
```
#查看ccaa状态
ccaa status
#启动ccaa
ccaa start
#停止ccaa
ccaa stop
#重启ccaa
ccaa restart
```

CCAA所有配置文件位于/etc/ccaa/
#Aria2配置文件
```
/etc/ccaa/aria2.conf
```
#离线下载目录
```
aria2.conf : Aria2配置文件
aria2.log : Aria2日志文件（排查Aria2错误需要）
aria2.session : Aria2 session文件
AriaNg : AriaNg WEB目录
caddy.conf : Caddy配置文件（记录了用户名、密码等信息）
caddy.log : Caddy日志文件（排查Caddy错误需要）
ccaa.db : Caddy数据库
upbt.sh : BT Tracker更新脚本
```
CCAA帮助文档 https://www.xiaoz.me/doc/doc-ccaa

# 安装rclone
官方安装：
```
curl https://rclone.org/install.sh | sudo bash

```

配置：

```
rclone config
```
（不细说）
新建本地文件夹，路径自己定

```
mkdir -p /data/GoogleDrive
```
挂载为磁盘

```
rclone mount gdrive:rclonegdrive /data/GoogleDrive --allow-other --allow-non-empty --vfs-cache-mode writes &

rclone mount gdrive: /data/GoogleDrive --copy-links --no-gzip-encoding --no-check-certificate --allow-other --allow-non-empty --umask 000 --daemon #多了copy-links拷贝链接
```
其中：gdrive是rclone config配置的名称；rclonegdrive是网络硬盘上的文件夹名称；/data/GoogleDrive本地文件夹

（错误提示：Fatal error: failed to mount FUSE fs: fusermount: exec: "fusermount": executable file not found in $PATH
则需要安装：fuse：
```
apt-get install fuse
```


挂载完成后看看效果
```
df -h
```

rclone 配置文件存储位置~/.config/rclone/rclone.conf，可以保存里面的内容，在新电脑上直接用这个配置文件即可


## 设置开机自动挂载谷歌云
```
vim /etc/init.d/rcloned
```
复制以下内容并粘贴，保存后退出：

```
#!/bin/bash
PATH=/bin:/sbin:/usr/bin:/usr/sbin:/usr/local/bin:/usr/local/sbin:~/bin
export PATH
NAME_BIN="rclone"
### BEGIN INIT INFO
# Provides:          rclone
# Required-Start:    $all
# Required-Stop:     $all
# Default-Start:     2 3 4 5
# Default-Stop:      0 1 6
# Short-Description: Start rclone at boot time
# Description:       Enable rclone by daemon.
### END INIT INFO

NAME="gdrive" # rclone name 名，这里需与自己设置的 remote_name 相一致，本示例填写 gdrive
REMOTE='rclonegdrive' #远程文件夹路径，本示例填写 rclonegdrive
LOCAL='/data/GoogleDrive' #挂载地址，本示例填写 /data/GoogleDrive

Green_font_prefix="\033[32m" && Red_font_prefix="\033[31m" && Green_background_prefix="\033[42;37m" && Red_background_prefix="\033[41;37m" && Font_color_suffix="\033[0m"
Info="${Green_font_prefix}[信息]${Font_color_suffix}"
Error="${Red_font_prefix}[错误]${Font_color_suffix}"
RETVAL=0

check_running(){
    PID="$(ps -C $NAME_BIN -o pid= |head -n1 |grep -o '[0-9]\{1,\}')"
    if [[ ! -z ${PID} ]]; then
        return 0
    else
        return 1
    fi
}
do_start(){
    check_running
    if [[ $? -eq 0 ]]; then
        echo -e "${Info} $NAME_BIN (PID ${PID}) 正在运行..." && exit 0
    else
        fusermount -zuq $LOCAL >/dev/null 2>&1
        mkdir -p $LOCAL
        sudo /usr/bin/rclone mount $NAME:$REMOTE $LOCAL --copy-links --no-gzip-encoding --no-check-certificate --allow-other --allow-non-empty --umask 000 >/dev/null 2>&1 &
        sleep 2s
        check_running
        if [[ $? -eq 0 ]]; then
            echo -e "${Info} $NAME_BIN 启动成功 !"
        else
            echo -e "${Error} $NAME_BIN 启动失败 !"
        fi
    fi
}
do_stop(){
    check_running
    if [[ $? -eq 0 ]]; then
        kill -9 ${PID}
        RETVAL=$?
        if [[ $RETVAL -eq 0 ]]; then
            echo -e "${Info} $NAME_BIN 停止成功 !"
        else
            echo -e "${Error} $NAME_BIN 停止失败 !"
        fi
    else
        echo -e "${Info} $NAME_BIN 未运行"
        RETVAL=1
    fi
    fusermount -zuq $LOCAL >/dev/null 2>&1
}
do_status(){
    check_running
    if [[ $? -eq 0 ]]; then
        echo -e "${Info} $NAME_BIN (PID $(echo ${PID})) 正在运行..."
    else
        echo -e "${Info} $NAME_BIN 未运行 !"
        RETVAL=1
    fi
}
do_restart(){
    do_stop
    do_start
}
case "$1" in
    start|stop|restart|status)
    do_$1
    ;;
    *)
    echo "使用方法: $0 { start | stop | restart | status }"
    RETVAL=1
    ;;
esac
exit $RETVAL
```
授予执行权限：
```
chmod +x /etc/init.d/rcloned
```
初始化服务：
```
update-rc.d -f rcloned defaults
```
使用如下命令启动、停止、重启、查看挂载服务：
```
/etc/init.d/rcloned start
/etc/init.d/rcloned stop
/etc/init.d/rcloned restart
/etc/init.d/rcloned status

```

# ubuntu-20 设置开机启动脚本 
首先将rc-local.service文件复制到system目录下
````
cp /usr/lib/systemd/system/rc-local.service /etc/systemd/system/

大家不用奇怪，ubuntu20.04中/etc/目录下是没有rc.local文件的，需要我们手动建立一个
touch /etc/rc.local
chmod 755 /etc/rc.local
echo '''#!/bin/bash''' >> /etc/rc.local


设置开机启动rc-local

systemctl start rc-local
systemctl enable rc-local
init 6

systemctl status rc-local     #查看服务已经正常开启了

在rc.local中添加你开机需要自动执行的脚本

````




# ubuntu-18.04 设置开机启动脚本 
（网址：https://www.cnblogs.com/it-tsz/p/9852301.html）

#建立rc-local.service文件
```
sudo vi /etc/systemd/system/rc-local.service
```
#将下列内容复制进rc-local.service文件
```
[Unit]
Description=/etc/rc.local Compatibility
ConditionPathExists=/etc/rc.local
 
[Service]
Type=forking
ExecStart=/etc/rc.local start
TimeoutSec=0
StandardOutput=tty
RemainAfterExit=yes
SysVStartPriority=99
 
[Install]
WantedBy=multi-user.target
```

#创建文件rc.local　

```
sudo vi /etc/rc.local
```
#将下列内容复制进rc.local文件
```
#!/bin/sh -e
#
# rc.local
#
# This script is executed at the end of each multiuser runlevel.
# Make sure that the script will "exit 0" on success or any other
# value on error.
#
# In order to enable or disable this script just change the execution
# bits.
#
# By default this script does nothing.
echo "看到这行字，说明添加自启动脚本成功。" > /usr/local/test.log
/etc/init.d/rcloned start
sleep 60s
sudo ccaa start
sleep 30s
sudo ccaa stop
sleep 5s
sudo ccaa restart
exit 0
```
#给rc.local加上权限
```
sudo chmod +x /etc/rc.local

```
#启用服务
```
sudo systemctl enable rc-local
```

#启动服务并检查状态
```
sudo systemctl start rc-local.service
sudo systemctl status rc-local.service
```

#重启并检查test.log文件
```
cat /usr/local/test.log
```

如果能看到内容，说明设置成功，你就可以通过编辑rc.local文件来设置启动脚本了

## 将aria2和rclone开机挂载添加到开机启动中
```
vim /etc/rc.local
```

在exit 0 上面添加：
```
/etc/init.d/rcloned start
sleep 60s
sudo ccaa start
sleep 30s
sudo ccaa stop
sleep 5s
sudo ccaa restart

```
备注：sleep 30s是延迟30秒启动


## 修改aria2.conf配置文件，在最末尾加上,另一个方案在：https://coding.net/u/crazynet/p/surge3_fallback_guanfang/wiki/10

```
on-download-complete=/root/autoupload.sh

bt-tracker=udp://tracker.leechers-paradise.org:6969/announce,udp://tracker.coppersurfer.tk:6969/announce,udp://9.rarbg.to:2710/announce,udp://p4p.arenabg.com:1337/announce,http://p4p.arenabg.com:1337/announce,udp://tracker.internetwarriors.net:1337/announce,http://tracker.internetwarriors.net:1337/announce,udp://tracker.skyts.net:6969/announce,udp://tracker.safe.moe:6969/announce,udp://tracker.piratepublic.com:1337/announce,udp://tracker.opentrackr.org:1337/announce,http://tracker.opentrackr.org:1337/announce,udp://wambo.club:1337/announce,udp://trackerxyz.tk:1337/announce,udp://tracker4.itzmx.com:2710/announce,udp://tracker2.christianbro.pw:6969/announce,udp://tracker1.wasabii.com.tw:6969/announce,udp://tracker.zer0day.to:1337/announce,udp://public.popcorn-tracker.org:6969/announce,udp://peerfect.org:6969/announce

```
备注：可以用winscp连接修改

## 建立：autoupload.sh文件 （另一个方案在：https://coding.net/u/crazynet/p/surge3_fallback_guanfang/wiki/11）
```
vim /root/autoupload.sh
```
将一下内容复制：

```
#!/bin/bash
path=$3 #取原始路径，我的环境下如果是单文件则为/data/demo.png,如果是文件夹则该值为文件夹内某个文件比如/data/a/b/c/d.jpg
downloadpath='/data/aria2/download'
if [ $2 -eq 0 ]
        then
                exit 0
fi
while true; do  #提取下载文件根路径，如把/data/a/b/c/d.jpg变成/data/a
filepath=$path
path=${path%/*}; 
if [ "$path" = "$downloadpath" ] && [ $2 -eq 1 ]  #如果下载的是单个文件
    then
    rclone move "$filepath" gdrive:/gg      
    exit 0
elif [ "$path" = "$downloadpath" ]   #文件夹
    then
    rclone move "$filepath"/ gdrive:/gg/"${filepath##*/}"/
    exit 0
fi
done

```
说明：/data/aria2/download路径依照自己修改； gdrive:/gg依照rclone配置名称、网盘上的目录修改。

自动上传用这个可以限定大小、删除多余文件
https://coding.net/u/crazynet/p/surge3_fallback_guanfang/wiki/14

## 记得赋予autoupload.sh权限。
```
chmod +x autoupload.sh
```
或者用winscp直接赋予权限

本文参考资料：
https://timelate.com/archives/install-rclone-on-ubuntu.html
https://www.you12580.us/ariang-rclone-%E5%AE%9E%E7%8E%B0-google-drive-%E7%A6%BB%E7%BA%BF%E4%B8%8B%E8%BD%BD.html
https://www.cnblogs.com/it-tsz/p/9852301.html
https://github.com/helloxz/aria2

其他有待研究：
https://www.moerats.com/archives/482/
https://baymin.space/2017/11/28/21.html







这里有一个自动挂载的，没用过 
https://wijtb.nctu.me/archives/153/
開機自動掛載腳本
新建一個rclone.service文件：
vim /usr/lib/systemd/system/rclone.service
```
[ Unit ] 
Description = rclone

    
[ Service ] 
User = root
 ExecStart = /usr/ bin / rclone mount GD_NAME: /gdrive --allow-other --allow-non-empty --vfs-cache-mode writes
 Restart = on - abort
 
    
[ Install ] 
WantedBy = multi - user . target
```

變更權限：

chmod 660 /usr/lib/systemd/system/rclone.service
重載daemon，讓新的服務文件生效：

systemctl daemon - reload
用systemctl來啟動rclone：

systemctl start rclone
設置開機啟動：

systemctl enable rclone
查看狀態：

systemctl status rclone