# **Cmake手动升级**
环境：Ubuntu16.04
1.	$`apt-get autoremove cmake`
2.	$`wget https://cmake.org/files/v3.12/cmake-3.12.2-Linux-x86_64.tar.gz`
3.	$`tar zxvf cmake-3.12.2-Linux-x86_64.tar.gz`
4.	$`mv cmake-3.12.2-Linux-x86_64 /opt/cmake-3.12.2`
5.	$`ln -sf /opt/cmake-3.12.2/bin/*  /usr/bin/`
6.	$`cmake --version`
参考文献：<br>
[https://www.linuxidc.com/Linux/2018-09/154165.htm](https://www.linuxidc.com/Linux/2018-09/154165.htm)<br>
返回RetDec安装步骤
