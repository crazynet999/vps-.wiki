在创建实例的“启动脚本”中输入以下指令

````
echo root:iZt4n6j9cwd5tkdjxnrhk7Z |sudo chpasswd root
sudo sed -i 's/^.*PermitRootLogin.*/PermitRootLogin yes/g' /etc/ssh/sshd_config;
sudo sed -i 's/^.*PasswordAuthentication.*/PasswordAuthentication yes/g' /etc/ssh/sshd_config;
sudo reboot

````
替换 password 为你自己的密码即可。成功创建实例以后就可以使用 root 和密码直接登录 SSH 了

创建：EC2或者lightsail

一定要保存好你的pem文件！一定要保存好你的pem文件！一定要保存好你的pem文件！

密匙登录：
 _一、用puttygen生成私钥_ 
打开puttgen，选择：RSA ，选择：save privatekey ，打开putty，在SSH下面的：auth 选择刚才的PPK文件（可以打勾allow agent forwarding，下次自动导入），在session 中 host name 输入

EC2实例下的 共有DNS IPV4 通常格式为： ec2-18-162-134-86.ap-east-1.compute.amazonaws.com，

登录的用户名为：
对于 Amazon Linux，用户名为 ec2-user。
对于 RHEL 5，用户名为 root 或 ec2-user。
对于 Ubuntu，用户名为 ubuntu。
对于 SUSE Linux，用户名为 root 或 ec2-user。

登陆后，再用sudo 换为管理员账户。

`二、设置直接密码登录：`
1、
````
sudo apt-get update  
sudo apt-get install wget  
sudo apt-get install vim

sudo passwd root设置root的密码

sudo -s 来测试是否可以进入root用户
````
2.切换到root用户

su

3.设置取消密钥登录和默认使用root登录。

vi /etc/ssh/sshd_config

````
# Authentication:
LoginGraceTime 120
PermitRootLogin without-password
StrictModes yes
````

将PermitRootLogin without–password

修改为PermitRootLogin yes
 **（注意：此处PermitRootLogin yes 如果前面有#，则要把#去掉，以激活命令，不然无法登录）**

再找到PasswordAuthentication行，并将后面的“no”改为“yes”。

:wq
保存一下，重启SSH服务，重新连接SSH即可。

/etc/init.d/ssh restart

关闭ubuntu的防火墙
ufw disable

开启防火墙
ufw enable

卸载iptables
apt-get remove iptables

关闭ubuntu中的防火墙的其余命令
iptables -P INPUT ACCEPT
iptables -P FORWARD ACCEPT
iptables -P OUTPUT ACCEPT
iptables -F

 Linux , ubuntu , 防

**三、WinSCP SFTP登陆**https://blog.csdn.net/csf111/article/details/54172075

1）连接
![图片](https://github.com/crazynet999/vps-/blob/master/dce18cc0-6729-11e9-bd34-c3c301cb572f.jpg)
![图片2](https://github.com/crazynet999/vps-/blob/master/e264fce0-6729-11e9-bd34-c3c301cb572f.jpg)
