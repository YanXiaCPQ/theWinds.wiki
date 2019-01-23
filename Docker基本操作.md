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
