甲骨文VPS Ubuntu 20.04系统开放所有端口
````
sudo iptables -P INPUT ACCEPT
sudo iptables -P FORWARD ACCEPT
sudo iptables -P OUTPUT ACCEPT
sudo iptables -F
sudo apt-get purge netfilter-persistent
reboot
 sudo ufw disable #关闭防火墙
````

甲骨文 服务器 Oracle Cloud 开启 root 登录

````
sudo -i
vi /root/.ssh/authorized_keys
把ssh-rsa之前的内容都删除掉.


vi /etc/ssh/sshd_config
找到PermitRootLogin, 把前面的#去掉
更改为 PermitRootLogin yes
找到PasswordAuthentication
更改为 PasswordAuthentication yes
退出编辑
passwd 更改密码
reboot 重启vps
````