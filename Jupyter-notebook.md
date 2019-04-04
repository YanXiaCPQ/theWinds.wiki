# 6.**Jupyter notebook**
##  6.1**Jupyter notebook修改默认目录**
### 6.1.1 Windows下
jupyter notebook图标（快捷方式）--属性--“快捷方式”选项卡--目标(T)：
将文本框里最后的参数 _%USERFILE%_ 修改为默认打开目录的绝对路径
打开jupyter,点击Nbextensions选项卡。勾选
- Codefolding in Editor
- Freeze
- AutoSaveTime
### 6.1.2 Linux下  
wget https://repo.anaconda.com/archive/Anaconda3-5.2.0-Linux-x86_64.sh [python3.6.5]  
bash Anaconda3-5.3.0-Linux-x86_64.sh  
source /root/.bashrc  
jupyter notebook --generate-config  
ipython  
from notebook.auth import passwd  
passwd()  
exit()   
vim /root/.jupyter/jupyter_notebook_config.py  
>> c.NotebookApp.ip='*' # 设置所有ip可以访问   
>> c.NotebookApp.password = u'sha:ce... # 刚才复制的那个密文'   
>> c.NotebookApp.open_browser = False # 禁止自动打开浏览器  
>> c.NotebookApp.port =8888 #指定打开的端口 `  
nohup jupyter notebook --allow-root &  
ctrl+p ctrl+q 后台运行  


vim ~/.jupyter/jupyter_notebook_config.py   
c.NotebookApp.ip='*'  
c.NotebookApp.open_browser = False  
c.NotebookApp.password = u'sha:ce...刚才复制的那个密文'  
c.NotebookApp.port =8882 #随便指定一个端口  
c.NotebookApp.notebook_dir = '/root'  # 修改jupyter打开默认路径  
c.NotebookApp.allow_remote_access = True  # 不加的话，可能会报`socket.gaierror: [Errno -2] Name or service not known`错误，但实际上是`KeyError: 'allow_remote_access'`错误  
后台启动  
nohup jupyter notebook --allow-root &   
## 6.2jupyter notebook修改默认浏览器
1. 进入jupyter安装目录，我的是F:\SoftwareInstall\anaconda3\Scripts。打开cmd, 输入`jupyter notebook --generate-config`  
1. 查找jupyter_notebook_config.py, 我的在C:\Users\admin\.jupyter\jupyter_notebook_config.py  
1. 找到c.NotebookApp.browser = ''，在下方输入

import webbrowser

webbrowser.register("chrome",None,webbrowser.GenericBrowser(u"C:\\ProgramFiles(x86)\\Google\\Chrome\\Application\\chrome.exe"))

c.NotebookApp.browser = 'chrome'

注意：输入命令要满足python格式，开头不要有空格，否则会出错

## 6.3 Jupyter notebook 插件安装 
`conda install -c conda-forge jupyter_contrib_nbextensions`  
`conda install -c conda-forge jupyter_nbextensions_configurator`  
`conda install yapf 代码美化（小锤子 crtl+L）`  
可能会进入虚拟环境(base)，使用`conda deactivate`退出即可。插件不生效，则重启一下机器即可。
**1. Collapsible headings**  
放下/收起notebook的某些内容  
**2. Notify**  
Notify功能就能在任务处理完后及时向你发送通知  
**3. Codefolding**  
折叠代码  
**4. tqdm_notebook**  
显示进度条  
**5. %debug**  
调试代码，直接跳到错误的地方  
**6. Table of Contents**  
自动生成目录  
**7. freeze**  
冻结
**8. ScrollDown**  
**9. AutoSaveTime**   
**10 .Variable Inspector**  
扩展收集所有已定义的变量并将其显示在浮动窗口中。 扩展程序也可拖动，可调整大小，可折叠  
**11. ExecuteTime**  
**12. Hide input all**  
收起所有代码  