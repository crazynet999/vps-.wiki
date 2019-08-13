oneindex
https://github.com/donwa/oneindex

## 安装依赖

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
### 获取auth_token和refresh_token
第一步：获得auth_token:[点击地址](https://login.microsoftonline.com/common/oauth2/authorize?response_type=code&client_id=ea2b36f6-b8ad-40be-bc0f-e5e4a4a7d4fa&redirect_uri=https://api.moeclub.org/onedrive-login)然后登录你的账号获取auth_token
第二步：refresh_token：
在SSH客户端使用命令
````
code="auth_token"
wget --no-check-certificate --post-data="client_id=ea2b36f6-b8ad-40be-bc0f-e5e4a4a7d4fa&client_secret=h27zG8pr8BNsLU0JbBh5AOznNS5Of5Y540l/koc7048=&grant_type=authorization_code&resource=https://api.office.com/discovery/&redirect_uri=http://localhost/onedrive-login&code=$code" 'https://login.microsoftonline.com/common/oauth2/token' -qO-
````
