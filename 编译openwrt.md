# 采用云编译：

esir软件仓库：[https://github.com/esirplayground/AutoBuild-OpenWrt](https://github.com/esirplayground/AutoBuild-OpenWrt)

P3TERX软件仓库：[https://github.com/P3TERX/Actions-OpenWrt](https://github.com/P3TERX/Actions-OpenWrt)

OpenWrt MenuConfig设置和LuCI选项说明：[https://mtom.ml/827.html](https://mtom.ml/827.html)

## 一、eSir云编译教程：[https://www.right.com.cn/forum/forum.php?mod=viewthread&tid=4071048](https://www.right.com.cn/forum/forum.php?mod=viewthread&tid=4071048)

步骤：fork https://github.com/esirplayground/AutoBuild-OpenWrt     》》》》》编辑：X86_64.config添加自定义配置》》》编辑Build_OP_x86_64.yml，添加源》》》编译
````
cd lede
./scripts/diffconfig.sh > diffconfig   #导出.config定制内容
X86_64.config           #将diffconfig的内容复制到这个文件

修改：.github/workflows/Build_OP_x86_64.yml文件，增加源：
    #https://github.com/kenzok8/openwrt_Build/blob/master/.github/workflows/Lean.yml看到的
    - name: 自定义安装源
      working-directory: ./openwrt
      run: |
        git clone https://github.com/xiaorouji/openwrt-passwall.git package/passwall
        git clone https://github.com/kenzok8/openwrt-packages.git package/openwrt-packages



    - name: 源1
      working-directory: ./openwrt
      run: |
        git clone https://github.com/kenzok8/small.git package/small
    - name: 源2
      working-directory: ./openwrt
      run: |
        git clone https://github.com/kenzok8/openwrt-packages.git package/openwrt-packages
````




## 二、P3TERX云编译教程：[官方地址https://p3terx.com/archives/build-openwrt-with-github-actions.html](https://p3terx.com/archives/build-openwrt-with-github-actions.html)

自编译OpenWrt 属于自己的固件：[很好的教程](https://min.news/zh-cn/technique/086e3b23b2dec5990e1733e390c92840.html?__cf_chl_jschl_tk__=b3e59a47a3c8c459bdf8b457fdc1b803ac60678e-1624495690-0-Ada95qyyzrK96BLShKVkgdfx8Qo5L73g3FrYCphplpHIJKqgO8DPvS7YnkklsgUDGLQDUMHBuTUvewNgFxfSYH6heJTTpx-f83IZAwhASkTTK70hk2sSZehLUGeVNpsKh-a8E6e2ltvrY7sWajRZmXOMz5EwZlpsmjO13v-QD8JrcMbJMFPQQu1PSTsdrWODfFdMHc9bHt1sd34dvjFAq22rjKu4dwsAx_H7ZtZrhvLWwo78QTo54ttp5Yv0-1t62tfHjehP2iTLHEAEiwFumgawutGetWvf-HQn1fhNgWyr-16C1M2EbxDfarg8CrdapFXAgl5PpaREIcW_QX2u4S4Unj16OLhlfA9Y7KiqbKFysvxx6SI8fEJMqb8QhF6QhnR-n8prXk3dS_ZLnGxhRWPskQAli3gp2wf8Cm3e0jj7fUllcs7KIzb5BJjNHyj6e30oESkgPkC3hgmpUhb06eCxT-YgaMPbPHveE_F7KfUTiCs_jIdKG0UShKv5JT9Ld7Uweq-b7ZswsZJznbMdvNg)
### 上传的.config建议只添加修改部分 [地址](https://github.com/coolsnowwolf/lede/issues/2288)

步骤：在本地生成.config这个配置文件》》》然后在目录建立.config,将配置差异部分写进这个文件》》》然后编译》》》完成

````
打开自己编译目录，先和大屌源码同步一下

 git pull
 ./scripts/feeds update -a
 ./scripts/feeds install -a
然后执行 make menuconfig 选好后执行

make defconfig
./scripts/diffconfig.sh > seed.config
这样配置的差异部分就写入seed.config这个文件了
在命令行可以输入cat seed.config查看这个文件，也可以用别的软件打开

````

````
进阶篇

集成更多神秘插件功能

项目地址

https://github.com/kenzok8/openwrt-packages
https://github.com/xiaorouji/openwrt-passwall


本地重新生成配置文件 再选择插件主题等 保存上传

sudo ./scripts/feeds update -a
sudo ./scripts/feeds install -a
sudo make menuconfig

github上修改 diy-part1.sh

sed -i '$a src-git passwall https://github.com/xiaorouji/openwrt-passwall' feeds.conf.default #软件源，理论上添加这个都够了
sed -i '$a src-git small https://github.com/kenzok8/small' feeds.conf.default
sed -i '$a src-git kenzo https://github.com/kenzok8/openwrt-packages' feeds.conf.default
添加最后两行

````

## 三、借助 GitHub Actions 的 OpenWrt 在线集成自动编译 [地址：在线集成自动编译](https://github.com/KFERMercer/OpenWrt-CI)

# 本地编译


帖子：
https://github.com/coolsnowwolf/lede
https://www.right.com.cn/forum/thread-4073227-1-2.html
https://www.right.com.cn/forum/thread-4070537-1-1.html
https://www.right.com.cn/forum/thread-344825-1-1.html
 

````
sudo apt update -y

sudo apt full-upgrade -y

sudo apt install -y ack antlr3 aria2 asciidoc autoconf automake autopoint binutils bison build-essential \
bzip2 ccache cmake cpio curl device-tree-compiler fastjar flex gawk gettext gcc-multilib g++-multilib \
git gperf haveged help2man intltool libc6-dev-i386 libelf-dev libglib2.0-dev libgmp3-dev libltdl-dev \
libmpc-dev libmpfr-dev libncurses5-dev libncursesw5-dev libreadline-dev libssl-dev libtool lrzsz \
mkisofs msmtp nano ninja-build p7zip p7zip-full patch pkgconf python2.7 python3 python3-pip libpython3-dev qemu-utils \
rsync scons squashfs-tools subversion swig texinfo uglifyjs upx-ucl unzip vim wget xmlto xxd zlib1g-dev

git clone https://github.com/coolsnowwolf/lede
cd lede

feeds.conf.default 修改这个，添加源，直接vi feeds.conf.default 命令添加
src-git helloworld https://github.com/fw876/helloworld
src-git kenzo https://github.com/kenzok8/openwrt-packages
src-git small https://github.com/kenzok8/small

./scripts/feeds update -a
./scripts/feeds install -a
make menuconfig
./scripts/diffconfig.sh > seed.config
这样配置的差异部分就写入seed.config这个文件了 
cat seed.config查看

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
./scripts/feeds update -a && ./scripts/feeds install -a  #如有错误先执行 ./scripts/feeds clean 再执行本行重新拉源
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

# 安装docker
``
docker --version #查看版本号

opkg update    #更新

opkg list          #插件列表

opkg list|grep docker      #查看docker列表

opkg install docker         #安装

``
### 定时任务
crontab -e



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


# openwrt添加开机运行脚本

````
1.进入/etc/init.d/目录创建脚本test

vim test

2.在/etc/init.d/test中按照以下格式编写shell脚本
````
````
#!/bin/sh /etc/rc.common
START=99
STOP=15

start() {
 .......
}
````
````
START的值决定这个脚本的启动顺序，这里为99
start()里执行增加的功能脚步或者写脚本启动自己的程序
3.给脚本添加可执行权限

chmod +x test

4.创建一个软链接

/etc/init.d/test enable

文件全路径/etc/init.d/test enable的命令实质上是为脚本文件创建一个软链接，软链接存放于/etc/rc.d/下
这时可以看到
````
![启动内容图片](https://github.com/crazynet999/vps-/blob/master/openwrt%E5%BC%80%E6%9C%BA%E5%90%AF%E5%8A%A8.png)
````
/etc/rc.d/目录下可以看到其它的启动脚本和顺序
这样就完成了。
可以在/etc/init.d/目录看脚本自启动状态

for F in /etc/init.d/* ; do $F enabled && echo $F on || echo $F **disabled**; done

执行完命令就看看到自己脚步自启动是on还是off.

````

自动检测https://www.cnblogs.com/jesn/p/17167544.html