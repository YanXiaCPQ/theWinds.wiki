1. 查看版本信息<br>
`docker version`   /  `docker -v`
1. 查找镜像 search<br>
`docker search ubuntu` 
1. 拉取镜像 pull<br>
`docker pull ubuntu:latest`<br>
  (latest是一个标签’tag’，表示当前最新版本)
1. 查看本地镜像仓库<br>
`docker images`
1. 启动镜像 run<br>
`docker run -i -t  REPOSITORY  /bin/bash`<br>
-i ：表示打开并保持stdout<br>
-t ：表示分配一个终端(pseudo-tty)，一般这个模式可以启动bash<br>
执行后，我们终端的字头变成root@xxx(镜像id):/#   意味着该镜像创建了一个容器实例，可以进行操作了。
1. 退出容器<br>
`exit` 直接退出，容器不在后台运行<br>
`ctrl+p ctrl+q` 退出，容器在后台运行
1. 进入后台运行的容器 attach<br>
`docker attach aa97ba3292ce`<br>
aa97ba3292ce是容器的id
1. 保存环境 commit<br>
`exit` # 先退出容器<br>
`docker commit -m "ubuntu with vim" -a "sgy" aa97ba3292ce sgy/ubuntu:vim`<br>
其中，-m指定说明信息；-a指定用户信息；aa97ba3292ce代表容器的id；sgy/ubuntu:vim指定目标镜像的用户名、仓库名和 tag 信息。我这里都是为了博客瞎编的用户名，我自己的用户名也不是sgy，你运行命令的时候使用自己注册Docker时的用户名。
1. 启动、停止、重启容器aa97ba3292ce（镜像id，下同)<br>
~$ `docker start aa97ba3292ce`<br>
~$ `docker stop aa97ba3292ce`<br>
~$ `docker restart aa97ba3292ce`
1. 删除容器或镜像 rm<br>
注意：删除镜像前必须先删除以此镜像为基础的容器（哪怕是已经停止的容器），否则无法删除该镜像<br>
~$ `docker rm container_id`<br>
~$ `docker rmi image_id`

# 报错信息
run时报unable to prepare context: unable to evaluate symlinks in Dockerfile path: lstat /var/apps/Dockerfile: no such file or directory 错误。解决方式，新建一个Dockerfile文件即可。原因：  
1、目录下的结构，项目的jar包和Dockerfile文件必须放在同一目录（以后研究是否可以分开放，名字是否可以更改），文件名字必须为Dockerfile。否则执行的时候可能会报一下异常：

unable to prepare context: unable to evaluate symlinks in Dockerfile path: lstat /var/apps/Dockerfile: no such file or directory

2、Dockerfile文件的创建，第一步是创建一个普通的文件，命名为Dockerfile。Dockerfile其实只是一个普通的文件，只是里面包含一些docker运行的指令。这一点一般都没有说明，对我这种开发兼运维的人来说真的很头疼，不知道怎么入手。如果执行build指令的时候没有新建Dockerfile也会报1中的异常。


# 基于容器制作镜像
** 以docker + jupyter为例**
1. docker pull ubuntu
1. docker images
1. docker run -it -p 9901:8888 cd6d8154f1e1 /bin/bash    [-p 9901:8888是端口映射][cd6d8154f1e1是镜像id]
1. apt-get update 更新源
1. apt-get install wget
1. cd /opt
1. wget https://repo.anaconda.com/archive/Anaconda3-5.2.0-Linux-x86_64.sh [python3.6.5]
1. bash Anaconda3-5.3.0-Linux-x86_64.sh
1. source /root/.bashrc
1. jupyter notebook --generate-config
1. ipython
1. from notebook.auth import passwd
1. passwd()
1. exit()
1. apt-get install vim -y
1. vim /root/.jupyter/jupyter_notebook_config.py
> * c.NotebookApp.ip='*'                       # 设置所有ip可以访问
> * c.NotebookApp.password = u'sha:ce...       # 刚才复制的那个密文'
> * c.NotebookApp.open_browser = False         # 禁止自动打开浏览器
> * c.NotebookApp.port =8888                   #指定打开的端口
1. nohup jupyter notebook --allow-root &
1. ctrl+p ctrl+q 后台运行 


## 重新进入正在运行的容器
1. docker ps 查看正在运行的容器
1.  docker attach d48b21a7e439【容器id】

## 基于容器制作镜像
1. docker ps 查看正在运行的容器
1. docker commit -a "pqchen<888@qq.com>" -p -m "提交说明"  <容器ID或容器名> [<仓库名>[:<标签>]]    【制作镜像】

## 分发镜像文件 
docker允许把镜像导入和导出，包括镜像的源属性信息和所有层存储为tar格式的打包文件，并在其他服务器导入该镜像，并运行。   

## 导出镜像  
docker save -o nginx.tar nginx:latest   
其中-o表示输出到文件，nginx.tar为目标文件，nginx:latest是源镜像名（name:tag）

## 导入镜像
docker load -i nginx.tar  
其中-i表示从文件输入。会成功导入镜像及相关元数据，包括tag信息