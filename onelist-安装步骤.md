oneindex
https://github.com/donwa/oneindex

### 1、安装

### CenOS 7系统
````
#安装EPEL
rpm -Uvh https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
#安装Python3和Redis
yum install python36 redis git -y
#配置Python3软链接
ln -s /usr/bin/python3.6 /usr/bin/python3
#安装pip3
wget https://bootstrap.pypa.io/get-pip.py
python3 get-pip.py
#启动Redis
systemctl start redis
#设置Redis开机自启
systemctl enable redis
````
### Debian/Ubuntu系统：
````
apt update
apt install python3-pip git redis-server
````
````
git clone https://github.com/0oVicero0/OneList.git
cd OneList
pip3 install -r requirements.txt
# Get refresh_token --> Setup config
# The <refresh_token> in config.json does not need "<" and ">".
````
### 2、获取auth_token和refresh_token
方法1——直接获取
[点击获取](https://login.microsoftonline.com/common/oauth2/authorize?response_type=code&client_id=ea2b36f6-b8ad-40be-bc0f-e5e4a4a7d4fa&redirect_uri=https://api.moeclub.org/onedrive-login)

方法2
第一步：获得auth_token:[点击地址](https://login.microsoftonline.com/common/oauth2/authorize?response_type=code&client_id=ea2b36f6-b8ad-40be-bc0f-e5e4a4a7d4fa&redirect_uri=https://api.moeclub.org/onedrive-login)然后登录你的账号获取auth_token
第二步：refresh_token：
在SSH客户端使用命令
````
code="auth_token"
wget --no-check-certificate --post-data="client_id=ea2b36f6-b8ad-40be-bc0f-e5e4a4a7d4fa&client_secret=h27zG8pr8BNsLU0JbBh5AOznNS5Of5Y540l/koc7048=&grant_type=authorization_code&resource=https://api.office.com/discovery/&redirect_uri=http://localhost/onedrive-login&code=$code" 'https://login.microsoftonline.com/common/oauth2/token' -qO-
````
#### 复制refresh_token以上的字段


### 3、接下来在OneList目录新建config.json配置文件
nano config.json
````
{
  "token": "<refresh_token>", # The <refresh_token> in config.json does not need "<" and ">".
  "location_path": "/",
  "start_directory": "/",
  "threads": 3,
  "diff_seconds": 480,
  "refresh_seconds": 720,
  "metadata_cached_seconds": 768,
  "structure_cached_seconds": 840
}
````
再使用ctrl+x、y保存退出。

### 4、运行
gunicorn app:app -b 0.0.0.0:80 -D

依赖包
pip3 install -r /root/OneList/requirements.txt
和
gunicorn app:app -b 0.0.0.0:80 -D 这里要添加到开机启动

````
cd OneList && pip3 install -r requirements.txt && gunicorn app:app -b 0.0.0.0:80 -D 
````

如有没有启动，则gunicorn app:app -b 0.0.0.0:80运行看看情况

此时访问地址为127.0.0.1:8888，还需要使用域名反代才能访问，如果你要使用ip访问，将运行命令改成0.0.0.0:8888即可。

详细地址：[https://www.moerats.com/archives/906/](https://www.moerats.com/archives/906/)https://www.moerats.com/archives/906/