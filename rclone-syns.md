## 挂载命令：

````
rclone mount gdalbany:rclonegdrive /data/GoogleDrive --allow-other --allow-non-empty --vfs-cache-mode writes &
rclone mount gdberkeley:rclonegdrive /data/GoogleDrive --allow-other --allow-non-empty --vfs-cache-mode writes &
rclone mount gdaaedu:rclonegdrive /data/GoogleDrive --allow-other --allow-non-empty --vfs-cache-mode writes &
rclone mount gducr:rclonegdrive /data/GoogleDrive --allow-other --allow-non-empty --vfs-cache-mode writes &
rclone mount gdnmu:rclonegdrive /data/GoogleDrive --allow-other --allow-non-empty --vfs-cache-mode writes &
rclone mount gdtemple:rclonegdrive /data/GoogleDrive --allow-other --allow-non-empty --vfs-cache-mode writes &
````

##同步命令

````
rclone sync --drive-chunk-size=64M --cache-chunk-total-size 2G --transfers=2 --stats=10s -v gdalbany: gdberkeley: --bwlimit=8M & 
rclone sync --drive-chunk-size=64M --cache-chunk-total-size 2G --transfers=2 --stats=10s -v gdberkeley: gducr: --bwlimit=8M & 
rclone sync --drive-chunk-size=64M --cache-chunk-total-size 2G --transfers=2 --stats=10s -v gducr: gdnmu: --bwlimit=8M & 
rclone sync --drive-chunk-size=64M --cache-chunk-total-size 2G --transfers=2 --stats=10s -v gdnmu: gdtemple:/beifen --bwlimit=8M & 
````

查看进程命令
````
 ps -ef
````