1.git 与github连接

在git bush 中输入

`ssh-keygen -t rsa -C "your_email@youremail.com"`

一路回车

记事本打开隐藏文件.ssh/id_ras.pub，复制这段SSH密钥。<br>
Linux 的在/root/.ssh/id_ras.pub

打开你GitHub的设置界面，找到SSH and GPG keys这个选项之后，在网页右上角有一个添加新的`SSH keys`点击

在git bush上输入ssh -T git@github.com，来检查是否成功绑定。第一次绑定的时候输入上边的代码之后会提示是否continue，在输入yes后如果出现了：You've successfully authenticated, but GitHub does not provide shell access 即可。

2.创建Git仓库（初始化Git仓库）

git init [指定目录名] 

会生成一个.git目录。[指定目录名]缺省则在当前目录下创建。

3.Git 为你的每一个提交都记录你的名字与电子邮箱地址，所以第一步需要配置用户名和邮箱地址<br>
$ `git config --global user.name 'runoob'`<br>
$ `git config --global user.email test@runoob.com`

4.在当前目录下，将所需的文件纳入版本控制<br>
`git add <fileName>` 告诉Git开始对指定文件进行跟踪<br>
或者 `git add *.c`<br>
    `git add README`

5.然后提交到缓存区<br>
`git commit -m “describe”`

6.克隆：从现有的Git仓库中拷贝项目<br>
`git clone <repo>`
`git clone <repo> [directory]` 克隆到指定目录<br>
注repo :Git仓库； directory：本地目录

7.push到github<br>
`git push -u origin master`   （注：此操作目的是把本地仓库push到github上面，此步骤需要你输入帐号和密码）

基本快照<br>
Git 的工作就是创建和保存你的项目的快照及与之后的快照进行对比。本章将对有关创建与提交你的项目的快照的命令作介绍。

`git add` :将文件添加到缓存

`git status` [-s 简短的输出]:查看项目当前状态<br>
	状态值： <br>
* 	？？：没有将文件添加到缓存<br>
* 	AM：文件添加到缓存后又有改动。<br>
* 	A：执行git add将文件添加到缓存<br>

`git diff` : 查看执行git status 的结果的详细信息<br>
* 	尚未缓存的改动：`git diff`<br>
* 	查看已缓存的改动： `git diff --cached`<br>
* 	查看已缓存的与未缓存的所有改动：`git diff HEAD`<br>
* 	显示摘要而非整个 diff：`git diff –stat`<br>

`git status` 显示你上次提交更新后的更改或者写入缓存的改动， 而 `git diff` 一行一行地显示这些改动具体是啥

`git commit`: 提交

`git reset HEAD [fileName]`: 取消已缓存的内容<br>
执行 git reset HEAD 以取消之前 git add 添加，但不希望包含在下一提交快照中的缓存

`git rm <file>` 要从 Git 中移除某个文件，就必须要从已跟踪文件清单中移除，然后提交<br>
`git rm -f  <file>` 如果删除之前修改过并且已经放到暂存区域的话，则必须要用强制删除选项 -f<br>
`git rm --cached <file>` 如果把文件从暂存区域移除，但仍然希望保留在当前工作目录中，换句话说，仅是从跟踪清单中删除

`git mv` : 用于移动或重命名一个文件、目录、软连接 <br>
`git mv README  README.md`

# Git 分支管理
创建分支<br>
`git branch <branchname>`

切换分支<br>
`git checkout <branchname>`

合并分支<br>
`git merge`

删除分支<br>
`git branch -d <branchname>`

分支合并<br>
`git merge`

git pull 作用是，取回远程主机某个分支的更新，再与本地的指定分支合并。它的完整格式稍稍有点复杂。eg:$ git pull ##远程主机（origin） #远程分之(next)#：#本地分之(master)#
如果远程分支是与当前分支合并，则冒号后面的部分可以省略。eg:$ git pull #远程主机(origin)#　 #远程分之(next)#　相当于1. $ git fetch origin   2.$git merge origin/next
