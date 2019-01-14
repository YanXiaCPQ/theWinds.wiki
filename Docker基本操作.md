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

