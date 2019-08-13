#### 在本地Windows电脑上下载rclone，下载地址：https://rclone.org/downloads/ 。然后解压出来，进入cmd，输入以下命令：
````
rclone authorize "onedrive"
````
之后会弹出窗口认证，然后复制token
````
Paste the following into your remote machine --->
{"access_token":"xxxx"}  #请复制{xx}整个内容(包括花括号)，后面需要用到
<---End paste
````
然后配置rclone
````
rclone config
````
配置到下面地方
result> {"access_token":""}  #输入之前在客户端授权的内容
完成配置

建立文件
````
mkdir -p /data/GoogleDrive
````
挂载命令
````
rclone mount onedrive:rcloneod /data/GoogleDrive --allow-other --allow-non-empty --vfs-cache-mode writes &
````

