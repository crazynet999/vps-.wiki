另一方案，一直在更新
https://github.com/P3TERX/aria2_perfect_config/blob/master/aria2.conf
https://github.com/P3TERX/aria2_perfect_config

aria2执行delete.sh和autoupload.sh命令
```
## 执行额外命令 ##

# 下载停止后执行的命令（下载停止包含下载错误和下载完成这两个状态，如果没有单独设置，则执行此项命令。）
# 删除文件及.aria2后缀名文件
on-download-stop=/root/delete.sh
# 下载错误后执行的命令（下载停止包含下载错误这个状态，如果没被设置或被注释，则执行下载停止后执行的命令。）
#on-download-error=
# 下载完成后执行的命令（下载停止包含下载完成这个状态，如果没被设置或被注释，则执行下载停止后执行的命令。）
# 删除.aria2后缀名文件sh文件是这个文件：delete.aria2.sh，这里我没用到
#on-download-complete=
# 调用 rclone 上传(move)到网盘
on-download-complete=/root/autoupload.sh
# 下载暂停后执行的命令
# 显示下载任务信息
#on-download-pause=
# 下载开始后执行的命令
#on-download-start=

## BT服务器 ##
bt-tracker=
```