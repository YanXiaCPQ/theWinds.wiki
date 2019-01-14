# **软件安装配置**
1. [RetDec安装过程](https://github.com/YanXiaCPQ/theWinds/wiki/Home/_edit#retdec%E5%AE%89%E8%A3%85%E8%BF%87%E7%A8%8B)
1. [cmake手动升级](https://github.com/YanXiaCPQ/theWinds/wiki/Home/_edit#cmake%E6%89%8B%E5%8A%A8%E5%8D%87%E7%BA%A7)
1. [python升级且设置软链接](https://github.com/YanXiaCPQ/theWinds/wiki/Home/_edit#3%E4%BF%AE%E6%94%B9python%E8%BD%AF%E8%BF%9E%E6%8E%A5)


# 1. RetDec安装过程
RetDec是一个基于LLVM的可重定向的机器代码反编译器。<br>
注：这家伙很耗内存和时间，需要20G内存，一个837KB的exe用了24分钟。<br>
Regression ：[https://github.com/avast-tl/retdec](https://github.com/avast-tl/retdec) <br>
1. 查看cmake版本>=3.6.1, $`cmake --version` ,[版本低则手动升级](https://github.com/YanXiaCPQ/theWinds/wiki/Home/_edit#cmake%E6%89%8B%E5%8A%A8%E5%8D%87%E7%BA%A7)
1. 查看python版本>=3.4, $`python -V`,[版本低则升级且设置软链接](https://github.com/YanXiaCPQ/theWinds/wiki/Home/_edit#3%E4%BF%AE%E6%94%B9python%E8%BD%AF%E8%BF%9E%E6%8E%A5)
1. gcc >=5.4，$`gcc -v`
1. 执行命令<br>
$`sudo apt-get install build-essential git perl python3 bison flex libfl-dev autoconf automake libtool pkg-config m4 zlib1g-dev upx doxygen graphviz` <br>
（注： 原regression中该命令包含cmake，但使用该命令只能升级到3.5.2，不符合要求故手动升级）
1. Clone the repository: <br>
    $`git clone https://github.com/avast-tl/retdec`
1. $`cd retdec`
1. $`mkdir build  retdec_install（准备安装的目录） && cd build`   
1. $`cmake .. -DCMAKE_INSTALL_PREFIX= /home/...../retdec_install`  (安装目录绝对路径)  
1. $`make -jN` (N is the number of CPU cores to use for parallel build)    40分钟
1. $`make install `  30分钟<br>
测试部分：
1. $`cd ..`
1. $`cd retdec_install/bin`
1. $`python retdec-decompiler.py XXX.exe` <br>
  安装文件中没有exe文件，需要手动添加，我用的是filezilla传输文件。注意用户权限问题，权限不足传输不了,最高权限设置:chomd -R 777 FileName

# 2. **Cmake手动升级**
环境：Ubuntu16.04
1. $`apt-get autoremove cmake`
2. $`wget https://cmake.org/files/v3.12/cmake-3.12.2-Linux-x86_64.tar.gz`
3. $`tar zxvf cmake-3.12.2-Linux-x86_64.tar.gz`
4. $`mv cmake-3.12.2-Linux-x86_64 /opt/cmake-3.12.2`
5. $`ln -sf /opt/cmake-3.12.2/bin/*  /usr/bin/`
6. $`cmake --version` <br>
参考文献：<br>
[https://www.linuxidc.com/Linux/2018-09/154165.htm](https://www.linuxidc.com/Linux/2018-09/154165.htm)<br>
[返回RetDec安装步骤](https://github.com/YanXiaCPQ/theWinds/wiki/Home/_edit#retdec%E5%AE%89%E8%A3%85%E8%BF%87%E7%A8%8B)


# 3.**修改python软连接**
1. $`apt-get install python3`<br>
1. 首先查看Python默认版本:<br>
ubuntu@user~$:`python --version`
1. 搜索系统是否已经安装Python3.5:（根据实际修改版本号）<br>
ubuntu@user~$:`whereis python3.5`<br>
如果结果里有/usr/bin/python3.5说明已经安装，如果没有则需要手动安装。<br>
1. 安装完成后，需要删除原有的Python连接文件:<br>
ubuntu@user~:`rm /usr/bin/python`
1. 然后建立指向Python3.5的软连接：<br>
ubuntu@user~:`ln -s /usr/bin/python3.5 /usr/bin/python`
1. 之后把路径/usr/bin/加入环境变量PATH中：<br>
ubuntu@user~:`PATH=/usr/bin:$PATH`

现在输入`python --version`你就会发现python默认版本变为Python3.5了<br>
[返回RetDec安装步骤](https://github.com/YanXiaCPQ/theWinds/wiki/Home/_edit#retdec%E5%AE%89%E8%A3%85%E8%BF%87%E7%A8%8B)
