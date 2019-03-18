数据流重定向  
1.  标准输入　　（ stdin ） ：代码为 0   ，使用 <  或 <<  ;  
2.  标准输出　　（ stdout ）：代码为 1  ，使用 >  或 >>  ;   
3.  标准错误输出（ stderr ）：代码为 2  ，使用 2>  或 2>>  
实例：  
1. 将 stdout  与 stderr  分存到不同的文件去  
 find /home -name .bashrc > list_right 2> list_error  
由于权限问题会产生正确的输出和错误输出，该命令将正确输出存到list_right文件中，将错误输出存到list_error文件中   
2. /dev/null 垃圾桶黑洞设备与特殊写法
 /dev/null  可以吃掉任何导向这个设备的信息  
 find /home -name .bashrc 2> /dev/null  将错误的数据丢弃，屏幕上显示正确的数据  
3. ‘<’ -- "将原本需要由键盘输入的数据，改由文件内容来取代 "
用 stdin  取代键盘的输入以创建新文件的简单流程 
 cat > catfile < ~/.bashrc  