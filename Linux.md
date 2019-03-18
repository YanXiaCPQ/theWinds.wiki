基本环境是Centos7

# **配置静态IP**
## **ubuntu静态IP**
1. `ip addr`  （ipconfig的替代）【用来查看红色字体部分】
>  lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1  
>     link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00  
>     inet 127.0.0.1/8 scope host lo  
>        valid_lft forever preferred_lft forever  
>     inet6 ::1/128 scope host   
>        valid_lft forever preferred_lft forever  

>  ens33: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP group default qlen 1000  

2. 设置静态ip，主要红色部分与上一步相同，其余部分主要拼写！！！  
`vim /etc/network/interfaces`
> auto ens33  
> iface ens33 inet static  
> address 192.168.60.6  
> netmask 255.255.255.0  
> gateway 192.168.60.2  

3. 设置DNS  
`vi /etc/resolv.conf`
> nameserver 8.8.4.4

4. 重启网络  
`service networking restart`  
`sudo /etc/init.d/networking restart`  

5. 偶尔需要升级apt  
`sudo apt-get update`

## **Centos7 静态IP**
[root@localhost ~]# cat /etc/sysconfig/network-scripts/ifcfg-ens33  
HWADDR=00:0C:29:77:B5:48  
TYPE=Ethernet  
PROXY_METHOD=none  
BROWSER_ONLY=no  
BOOTPROTO=static  
#BOOTPROTO=dhcp  
DEFROUTE=yes  
IPV4_FAILURE_FATAL=no  
IPV6INIT=yes  
IPV6_AUTOCONF=yes  
IPV6_DEFROUTE=yes  
IPV6_FAILURE_FATAL=no   
IPV6_ADDR_GEN_MODE=stable-privacy  
NAME=ens33  
UUID=1fdd4879-f949-49c9-afd0-dbbb561acb98  
DEVICE=ens33  
ONBOOT=yes  

DNS1=202.101.172.35  
DNS2=8.8.4.4  
IPADDR=192.168.60.3  
NETMASK=255.255.255.0  
GATEWAY=192.168.60.2  
**ZONE=public**   
重启网络  
`service networking restart`  
`sudo /etc/init.d/networking restart`  
## ping外网  
配置DNS指向  
vim /etc/resolv.conf  
nameserver 202.101.172.35  
nameserver 8.8.4.4 

# **小技巧**
## 设置path优先级  
`export PATH=/usr/local/jdk/bin:$PATH`  
或  
`export PATH=$PATH:/usr/local/jdk/bin`    

echo $PATH 可以查看环境变量  

## linux清理缓存的命令  
查看缓存的命令

　　free -m

清理缓存的命令　  
echo 1 > /proc/sys/vm/drop_caches  
echo 2 > /proc/sys/vm/drop_caches  
echo 3 > /proc/sys/vm/drop_caches  


### 基本常用命令
统计文件个数：


# 压缩与解压
## 方法一：用tar命令 对文件加密压缩和解压

### 压缩：

[html] view plain copy  
`tar -zcf - filename |openssl des3 -salt -k password | dd of=filename.des3`  

此命令对filename文件进行加码压缩 生成filename.des3加密压缩文件， password 为加密的密码

### 解压：

[html] view plain copy
`dd if=filename.des3 |openssl des3 -d -k password | tar zxf -  `
注意命令最后面的“-” 它将释放所有文件， -k password 可以没有，没有时在解压时会提示输入密码   

## 方法二：用zip命令对文件加密压缩和解压  

### 压缩  

[html] view plain copy  
`zip -re filename.zip filename` 回车，输入2次密码  

[html] view plain copy  
`zip -rP passwork filename.zip` filename passwork是要输入的密码  

### 解压： 

[html] view plain copy  
`unzip filename.zip` 按提示输入密码  

[html] view plain copy  
`unzip -P passwork filename.zip` passwork是要解压的密码，这个不会有提示输入密码的操作  

# 防火墙
## firewalld的基本使用
* 启动： `systemctl start firewalld`   
* 关闭： `systemctl stop firewalld`   
* 查看状态： `systemctl status firewalld`  
* 开机禁用  ： `systemctl disable firewalld`   
* 开机启用  ： `systemctl enable firewalld`   

## 开启一个端口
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



# centos报错信息
## 1. python升级为pyhton3且建立软连接后，无法使用yum 
报语法错误  
`File "/usr/bin/yum", line 30`  
    `except KeyboardInterrupt, e:`  
                            `^`  
`SyntaxError: invalid syntax`  
这是因为yum依赖python2。解决方法：  
'vi /usr/bin/yum'
这个文件第1行的`#!/usr/bin/python`替换成`#!/usr/bin/python2`
参考文献：https://typecodes.com/linux/python3caseyumbug.html

## 2. gcc升级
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

## 3. 空间不足解决  
`No space left on device`  
1. 先查看磁盘使用情况，找到空间不足的磁盘分区:  
df -h  
2. 去到该分区，使用命令查看文件空间占用情况，然后视情况删除大文件。  
du -h --max-depth=1  
本次是 /root/ceotos-root 满了，里面有垃圾箱可以清除。

# 使用 passwd 命令可以用来修改用户密码

$ passwd

输入以上命令后回车，即可直接输入旧密码以及新密码，修改当前用户的密码

对于root用户来说，可以直接修改其他用户的密码：

$ passwd <user_name>

回车后直接输入新密码即可。

# 定时任务crontab 
**列出crontab文件** 
crontab -l

**编辑crontab文件**
crontab -e

**删除crontab文件**
crontab -r

**恢复crontab文件**
crontab <filename>

### 任务添加格式 :  
*　　*　　*　　*　　*　　command  
分　 时　 日　  月　  周　  命令  
第1列表示分钟1～59  每分钟用*或者 */1表示  
第2列表示小时0～23（0表示0点）  
第3列表示日期1～31  
第4列表示月份1～12  
第5列标识号星期0～6（0表示星期天）  
第6列要执行的命令  

crontab文件的例子：  
30 21 *  *  *  systemctl restart httpd.service  
表示每晚21:30重启apache。  

45 4 1,10,22  *  * systemctl restart httpd.service  
表示每月1、10、22日的4 : 45重启apache。  

10 1 * * 6,0 systemctl restart httpd.service  
表示每周六、周日的1 : 10重启apache。  

0,30 18-23 * * * systemctl restart httpd.service  
表示在每天18 : 00至23 : 00每隔30分钟重启apache。

0 23 * * 6 systemctl restart httpd.service  
表示星期六晚上11点重启apache。

* */1 * * * systemctl restart httpd.service  
每一小时重启apache

* 23-7/1 * * * systemctl restart httpd.service  
晚上11点到早上7点之间，每隔一小时重启apache

0 11 4 * mon-wed systemctl restart httpd.service  
每月的4号与每周一到周三的11点重启apache

0 4 1 jan * systemctl restart httpd.service  
表示一月一号的4点重启apache
