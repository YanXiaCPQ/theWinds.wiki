### 设置path优先级  
`export PATH=/usr/local/jdk/bin:$PATH`  
或  
`export PATH=$PATH:/usr/local/jdk/bin`    

echo $PATH 可以查看环境变量  

### 防火墙报错  
关于ModuleNotFoundError: No module named ‘gi’  
修改 vi /usr/sbin/firewalld  
修改 vi /usr/bin/firewall-cmd  
的#!/usr/bin/python变更为/usr/bin/python2  
查看开放的端口
重启防火墙
关闭防火墙
开启防火墙

### 基本常用命令
解压有密码： `unzip -P passwork filename.zip` passwork是要解压的密码，这个不会有提示输入密码的操作，也不需要引号。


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


