# 采用云编译：

esir软件仓库：[https://github.com/esirplayground/AutoBuild-OpenWrt](https://github.com/esirplayground/AutoBuild-OpenWrt)

P3TERX软件仓库：[https://github.com/P3TERX/Actions-OpenWrt](https://github.com/P3TERX/Actions-OpenWrt)

OpenWrt MenuConfig设置和LuCI选项说明：[https://mtom.ml/827.html](https://mtom.ml/827.html)









# 本地编译


帖子：
https://github.com/coolsnowwolf/lede
https://www.right.com.cn/forum/thread-4073227-1-2.html
https://www.right.com.cn/forum/thread-4070537-1-1.html
https://www.right.com.cn/forum/thread-344825-1-1.html
 

````
sudo apt-get update

sudo apt-get -y install build-essential asciidoc binutils bzip2 gawk gettext git libncurses5-dev libz-dev patch python3 python2.7 unzip zlib1g-dev lib32gcc1 libc6-dev-i386 subversion flex uglifyjs git-core gcc-multilib p7zip p7zip-full msmtp libssl-dev texinfo libglib2.0-dev xmlto qemu-utils upx libelf-dev autoconf automake libtool autopoint device-tree-compiler g++-multilib antlr3 gperf wget curl swig rsync

git clone https://github.com/coolsnowwolf/lede
cd lede

feeds.conf.default 修改这个，添加源，位置位于：
C:\Users\用户名\AppData\Local\Packages\CanonicalGroupLimited.Ubuntu18.04onWindows_一堆字母数字\LocalState\rootfs\home\用户名\lede
添加
src-git helloworld https://github.com/fw876/helloworld
src-git kenzo https://github.com/kenzok8/openwrt-packages
src-git small https://github.com/kenzok8/small

./scripts/feeds update -a
./scripts/feeds install -a
make menuconfig

根据需求选择插件
编译丰富插件时，建议修改下面两项默认大小，留足插件空间。（ x86/64 ）！！！
Target Images ---> (16) Kernel partition size (in MB)                        #默认是 (16) 建议修改 (256)
Target Images ---> (160) Root filesystem partition size (in MB)         #默认是 (160) 建议修改 (512)

make -j8 download V=s #下载dl库

（
以下这个是一个帖子说的：
下载结束检查文件完整性
列出下载不完整的文件，根据大佬的经验，小于1k的文件基本属于不完整
find dl -size -1024c -exec ls -l {} \;  

如果存在这样的文件可以使用下面命令 删除小于1K的文件    
find dl -size -1024c -exec rm -f {} \;

然后执行下面命令重新下载检查所有文件完整      
make download                                     

没问题了就可以开始正式编译固件了
-j1意思是使用单线程编译，新手推荐单线程编译
make -j1 V=s  
）


make -j1 V=s          #-j1 后面是线程数。第一次编译推荐用单线程）即可开始编译你要的固件了

编译完成后输出路径：bin/targets
````

二次编译

````
如果需要更改配置：

cd lede
git pull
./scripts/feeds update -a && ./scripts/feeds install -a
# make clean      #清除旧的编译产物，在源码有大规模更新或者内核更新后执行
# make dirclean    #清除旧的编译产物，更换架构必须执行
rm -rf ./tmp && rm -rf .config
make menuconfig
make -j8 download
make -j$(($(nproc) + 1)) V=s


如果不需要更改配置：

cd lede
git pull
./scripts/feeds update -a && ./scripts/feeds install -a
make defconfig
make -j8 download
make -j$(($(nproc) + 1)) V=s

````
备注：帖子里面说如果运行错误，则运行：source /etc/environment


openWRT修改IP
vi etc/config/network



广东电信（202.96.128.86、202.96.128.166、202.96.134.133、202.96.128.68）
【第一】国内外知名的公共DNS服务器（排列不分先后）：

腾讯公共DNS（119.29.29.29、182.254.116.116）

阿里公共DNS（223.5.5.5、223.6.6.6）

百度公共DNS（180.76.76.76）

360安全DNS（123.125.81.6）

Google（8.8.8.8、8.8.4.4）

114DNS（114.114.114.114、114.114.115.115）

OpenDNS（208.67.222.222、208.67.220.220）

CNNIC-DNS（1.2.4.8、202.98.0.68）