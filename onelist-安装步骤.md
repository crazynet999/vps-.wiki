https://github.com/MoeClub/OneList  新链接，用这个

oneindex
https://github.com/donwa/oneindex

### 1、安装 官方链接：


````
apt update
apt install python3-pip # 自行安装 python3
pip3 install tornado

````
通过链接 (右键新标签打开)进入官网取得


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

### Golang版的OneList   https://github.com/MoeClub/OneList/tree/master/WriteByGolang

注意要设定相应的环境变量 在官方网站右键打开链接取得code 要赋予OneList权限

仅需要OneList和index.html两个文件即可，目录在
OneList：OneList/WriteByGolang/amd64/linux/

index.html：OneList/WriteByGolang/

用：
````
wget https://github.com/MoeClub/OneList/raw/master/Rewrite/amd64/linux/OneList
wget https://raw.githubusercontent.com/MoeClub/OneList/master/Rewrite/index.html
````
````
OneList -a "url" -s "/onedrive01"
# 保证 config.json 和 index.html 同目录, 直接运行.
$ OneList
# 监听公网 5288 端口
nohup /root/OneList/OneList -bind 127.0.0.1 -port 5288 &   #要添加到开机启动
````
详细地址：[https://www.moerats.com/archives/906/](https://www.moerats.com/archives/906/)https://www.moerats.com/archives/906/