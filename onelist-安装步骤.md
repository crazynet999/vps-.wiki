https://github.com/MoeClub/OneList  新链接，用这个

oneindex
https://github.com/donwa/oneindex

### 1、安装 官方链接：


````
apt update
apt install python3-pip # 自行安装 python3
pip3 install tornado

````
通过链接 (右键新标签打开)
https://login.microsoftonline.com/common/oauth2/v2.0/authorize?client_id=ea2b36f6-b8ad-40be-bc0f-e5e4a4a7d4fa&response_type=code&redirect_uri=http://localhost/onedrive-login&response_mode=query&scope=offline_access%20User.Read%20Files.ReadWrite.All

````
git clone https://github.com/MoeClub/OneList.git
cd OneList
# 运行
python3 OneList.py
#输入得到的code
python3 app.py
# 默认监听 127.0.0.1:5288 , 可在 app.py 中自行更改.
````

这里要添加到开机启动

````
nohup python3 /root/OneList/app.py &

````

详细地址：[https://www.moerats.com/archives/906/](https://www.moerats.com/archives/906/)https://www.moerats.com/archives/906/