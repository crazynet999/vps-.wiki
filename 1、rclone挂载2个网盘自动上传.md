### 这里挂载2个GD
一个是：gdalbany 上传目录是 rcleonegdrive 
一个是：gdaaedu 上传目录是 rclonemovie
### 基本工作：
````
sudo apt-get update  
sudo apt-get install wget  
sudo apt-get install vim
apt-get update -y && apt-get install curl -y
````
### 步骤：
* 第一步：安装aria2，配置aria2.conf文件
* 第二步：安装rclone
* 第三步：挂载网盘
* 第四步：设置挂载自动启动、添加开机启动
* 第五步：建立自动上传文件


### 第一步： 安装aria2，配置aria2.conf文件
安装aria2，我这里选择一键安装，网址：https://www.xiaoz.me/archives/11250   项目地址：https://github.com/helloxz/ccaa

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
ccaa status #查看ccaa状态
ccaa start #启动ccaa
ccaa stop #停止ccaa
ccaa restart #重启ccaa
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

### 第二步：安装rclone

* 官方安装：
````
curl https://rclone.org/install.sh | sudo bash
````
* 配置：
````
rclone config
````
````
mkdir -p /data/GoogleDrive  #新建本地文件夹，路径自己定

````

可以在~/.config/rclone/rclone.conf中直接添加配置

* 挂载命令
````
rclone mount gdberkeley:rclonegdrive /data/GoogleDrive --allow-other --allow-non-empty --vfs-cache-mode writes &
rclone mount gducr:rclonegdrive /data/GoogleDrive --allow-other --allow-non-empty --vfs-cache-mode writes &
````
````
df -h #挂载完成后看看效果，如果错误提示：Fatal error: failed to mount FUSE fs: fusermount: exec: "fusermount": executable file not found in $PATH，则需要安装：fuse：
apt-get install fuse
apt-get install fuse3
````

### 第三步：挂载网盘

* 设置开机自动挂载谷歌云
````
vim /etc/init.d/rcloned
````
````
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

NAME="gdberkeley" # rclone name 名，这里需与自己设置的 remote_name 相一致，本示例填写 gdrive
REMOTE='rclonegdrive' #远程文件夹路径，本示例填写 test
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
````
授予执行权限：
`````
chmod +x /etc/init.d/rcloned
`````
初始化服务：
`````
update-rc.d -f rcloned defaults
`````
使用如下命令启动、停止、重启、查看挂载服务：
`````
/etc/init.d/rcloned start
/etc/init.d/rcloned stop
/etc/init.d/rcloned restart
/etc/init.d/rcloned status
`````
### 第四步：设置挂载自动启动、添加开机启动
* ubuntu-18.04 设置开机启动脚本（网址：https://www.cnblogs.com/it-tsz/p/9852301.html）
建立rc-local.service文件
````
sudo vi /etc/systemd/system/rc-local.service
````
将下列内容复制进rc-local.service文件
````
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
````
创建文件rc.local　
````
sudo vi /etc/rc.local
````

* 在启动文件rc.local中添加第二个网盘挂载命令：rclone mount gdaaedu:rclonemovie /data/GoogleDrive --allow-other --allow-non-empty --vfs-cache-mode writes &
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
rclone mount gdaaedu:rclonemovie /data/GoogleDrive --allow-other --allow-non-empty --vfs-cache-mode writes &
sleep 60s
sudo ccaa start
sleep 30s
sudo ccaa stop
sleep 5s
sudo ccaa restart
exit 0
```
给rc.local加上权限
```
sudo chmod +x /etc/rc.local
```
启用服务
```
sudo systemctl enable rc-local
```
启动服务并检查状态
```
sudo systemctl start rc-local.service
sudo systemctl status rc-local.service
```
重启并检查test.log文件
```
cat /usr/local/test.log
```
如果能看到内容，说明设置成功，你就可以通过编辑rc.local文件来设置启动脚本了


### 第五步：建立自动上传文件
一个网盘COPY，一个网盘MOVE
autoupload.sh自动上传文件
/root/autoupload.sh

```
#!/bin/bash
path=$3 #取原始路径，我的环境下如果是单文件则为/data/demo.png,如果是文件夹则该值为文件夹内某个文件比如/data/a/b/c/d.jpg
downloadpath='/data/aria2/download'
MinSize='10k'	 #限制最低上传大小，默认10k，BT下载时可防止上传其他无用文件。会删除文件，谨慎设置。
MaxSize='750G'	 #限制最高文件大小，默认15G，OneDrive上传限制。
if [ $2 -eq 0 ]
        then
                exit 0
fi
while true; do  #提取下载文件根路径，如把/data/a/b/c/d.jpg变成/data/a
filepath=$path
path=${path%/*}; 
if [ "$path" = "$downloadpath" ] && [ $2 -eq 1 ]  #如果下载的是单个文件
    then
    rclone copy "$filepath" gdalbany:/rclonegdrive --min-size $MinSize --max-size $MaxSize 
    rclone move "$filepath" gdaaedu:/rclonemovie --min-size $MinSize --max-size $MaxSize #好像单个文件这个文件大小的条件无效
    rm -vf "$filepath".aria2	#删除残留的.aria.2文件
    exit 0
elif [ "$path" = "$downloadpath" ]   #文件夹
    then
    rclone copy "$filepath"/ gdalbany:/rclonegdrive/"${filepath##*/}"/ --min-size $MinSize --max-size $MaxSize
    rclone move "$filepath"/ gdaaedu:/rclonemovie/"${filepath##*/}"/ --min-size $MinSize --max-size $MaxSize --delete-empty-src-dirs
    rclone delete -v "$path" --max-size $MinSize	#删除多余的文件
    rclone rmdirs -v "$downloadpath" --leave-root	#删除空目录，--delete-empty-src-dirs 参数已实现，加上无所谓。
    rm -vf "$path".aria2	#删除残留的.aria2文件
    exit 0
fi
done


```
* chmod +x autoupload.sh 记得赋予autoupload.sh权限

&&
执行顺序：只有第一条命令成功执行，才会执行第二条命令 
作用：命令先后存在逻辑关系，必须有一定的执行顺序的情况


```
rclone copy "$filepath" gdalbany:/rclonegdrive --min-size $MinSize --max-size $MaxSize && rclone move "$filepath" gdaaedu:/rclonemovie --min-size $MinSize --max-size $MaxSize

rclone copy "$filepath"/ gdalbany:/rclonegdrive/"${filepath##*/}"/ --min-size $MinSize --max-size $MaxSize &&  rclone move "$filepath"/ gdaaedu:/rclonemovie/"${filepath##*/}"/ --min-size $MinSize --max-size $MaxSize --delete-empty-src-dirs
```
