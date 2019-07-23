（图文详情请看前面的.pdf文件）

从最新版本的linux系统开始，默认的是 Mariadb而不是mysql！这里依旧以mysql为例进行展示  
1、先检查系统是否装有mysql  
`rpm -qa | grep mysq`  
这里返回空值，说明没有安装  
这里执行安装命令是无效的，因为centos-7默认是Mariadb，所以执行以下命令只是更新Mariadb数据库  
`yum install mysql`(不要执行这句)  
删除可用 `yum remove mysql`  
2.下载mysql的repo源  
`wget http://repo.mysql.com/mysql-community-release-el7-5.noarch.rpm`  
安装mysql-community-release-el7-5.noarch.rpm包  
`sudo rpm -ivh mysql-community-release-el7-5.noarch.rpm`  
安装这个包后，会获得两个mysql的yum repo源：  
/etc/yum.repos.d/mysql-community.repo  
/etc/yum.repos.d/mysql-community-source.repo  
3.安装mysql
`sudo yum install mysql-server`  
根据步骤安装就可以了，不过安装完成后，没有密码，需要重置密码。  
安装后再次查看mysql  
