安装命令


````
sudo apt-get update
sudo apt-get install aria2
````

Aria2安装完还要创建Aria2的工作目录和相关文件：

````
sudo mkdir /etc/aria2    #新建文件夹 
sudo touch /etc/aria2/aria2.session    #新建 session 文件
sudo chmod 755 /etc/aria2/aria2.session    #设置 aria2.session 可写 
sudo touch /etc/aria2/aria2.conf    #创建配置文件

````

导入aria2.conf配置内容

前台运行aria2：
````
sudo aria2c --conf-path=/etc/aria2/aria2.conf
````

按ctrl+c停止运行命令
````
sudo aria2c --conf-path=/etc/aria2/aria2.conf -D    #后台运行命令

````

vim /etc/systemd/system/aria2c.service
````
[Unit]
Description= Aria2c Service
After=network.target
 
[Service]
Type=simple
User=root
ExecStart=/usr/bin/aria2c --conf-path=/etc/aria2/aria2.conf
 
[Install]
WantedBy=multi-user.target
````
添加内容
````
# 更新配置
systemctl daemon-reload
 
# 启动服务
systemctl start aria2c
 
# 设置开机启动
systemctl enable aria2c

````
````
``````
# 启动服务
systemctl start aria2c
 
# 停止服务
systemctl stop aria2c
 
# 重启服务
systemctl restart aria2c
 
# 查看状态
systemctl status aria2c
````````












