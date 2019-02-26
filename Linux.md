### 设置path优先级  
`export PATH=/usr/local/jdk/bin:$PATH`  
或  
`export PATH=$PATH:/usr/local/jdk/bin`    

echo $PATH 可以查看环境变量  



### 基本常用命令
统计文件个数：


# 1. 压缩与解压
## 1.1方法一：用tar命令 对文件加密压缩和解压

### 1.1.1压缩：

[html] view plain copy  
`tar -zcf - filename |openssl des3 -salt -k password | dd of=filename.des3`  

此命令对filename文件进行加码压缩 生成filename.des3加密压缩文件， password 为加密的密码

### 1.1.2解压：

[html] view plain copy
`dd if=filename.des3 |openssl des3 -d -k password | tar zxf -  `
注意命令最后面的“-” 它将释放所有文件， -k password 可以没有，没有时在解压时会提示输入密码   

## 1.2方法二：用zip命令对文件加密压缩和解压  

### 1.2.1压缩  

[html] view plain copy  
`zip -re filename.zip filename` 回车，输入2次密码  

[html] view plain copy  
`zip -rP passwork filename.zip` filename passwork是要输入的密码  

### 1.2.2解压： 

[html] view plain copy  
`unzip filename.zip` 按提示输入密码  

[html] view plain copy  
`unzip -P passwork filename.zip` passwork是要解压的密码，这个不会有提示输入密码的操作  

# 2. 防火墙
## 2.1 firewalld的基本使用
* 启动： `systemctl start firewalld`   
* 关闭： `systemctl stop firewalld`   
* 查看状态： `systemctl status firewalld`  
* 开机禁用  ： `systemctl disable firewalld`   
* 开机启用  ： `systemctl enable firewalld`   

## 2.2 开启一个端口
* 添加  
`firewall-cmd --zone=public --add-port=xxx/tcp --permanent`    （--permanent永久生效，没有此参数重启后失效）
xxx是端口号，下同
* 重新载入  
`firewall-cmd --reload`
* 查看  
`firewall-cmd --zone= public --query-port=xxx/tcp`  
* 删除
`firewall-cmd --zone= public --remove-port=xxx/tcp --permanent`  

### 防火墙报错  
关于ModuleNotFoundError: No module named ‘gi’  
修改 `vi /usr/sbin/firewalld`  
修改 `vi /usr/bin/firewall-cmd`  
的#!/usr/bin/python变更为/usr/bin/python2  



# 1.centos
## 1.1python升级为pyhton3且建立软连接后，无法使用yum 
报语法错误  
`File "/usr/bin/yum", line 30`  
    `except KeyboardInterrupt, e:`  
                            `^`  
`SyntaxError: invalid syntax`  
这是因为yum依赖python2。解决方法：  
'vi /usr/bin/yum'
这个文件第1行的`#!/usr/bin/python`替换成`#!/usr/bin/python2`
参考文献：https://typecodes.com/linux/python3caseyumbug.html

## 1.2 gcc升级
使用yum install gcc，其版本相当于没升级  
解决方式：  
`wget http://ftp.gnu.org/gnu/gcc/gcc-6.2.0/gcc-6.2.0.tar.bz2`  
`tar jxf gcc-6.2.0.tar.bz2`  
`cd gcc-6.2.0`  
`./contrib/download_prerequisites`  
`mkdir gcc-build-6.2.0`  
`cd gcc-build-6.2.0/`  
`../configure -enable-checking=release -enable-languages=c,c++ -disable-multilib`  
`make`这一步相当漫长....    
`make install`  
设置path优先级，gcc可以共存的  
参考文献:https://blog.csdn.net/furzoom/article/details/53322510  

**空间不足解决**：  
`No space left on device`  
1. 先查看磁盘使用情况，找到空间不足的磁盘分区:  
df -h  
2. 去到该分区，使用命令查看文件空间占用情况，然后视情况删除大文件。  
du -h --max-depth=1  
本次是 /root/ceotos-root 满了，里面有垃圾箱可以清除。

# linux清理缓存的命令  
查看缓存的命令

　　free -m

清理缓存的命令　  
echo 1 > /proc/sys/vm/drop_caches  
echo 2 > /proc/sys/vm/drop_caches  
echo 3 > /proc/sys/vm/drop_caches  

# ping外网
## 配置DNS指向
vim /etc/resolv.conf  
nameserver 202.101.172.35  
nameserver 8.8.4.4  