# 参考链接
https://backlog.com/git-tutorial/cn/intro/intro2_2.html  
https://www.liaoxuefeng.com/wiki/896043488029600  

# 快速链接
1. [基本操作](https://github.com/YanXiaCPQ/theWinds/wiki/Git%E7%9A%84%E5%9F%BA%E6%9C%AC%E6%93%8D%E4%BD%9C#%E5%9F%BA%E6%9C%AC%E6%93%8D%E4%BD%9C)
1. [分支管理](https://github.com/YanXiaCPQ/theWinds/wiki/Git%E7%9A%84%E5%9F%BA%E6%9C%AC%E6%93%8D%E4%BD%9C#git-%E5%88%86%E6%94%AF%E7%AE%A1%E7%90%86)
1. [命令细节](https://github.com/YanXiaCPQ/theWinds/wiki/Git%E7%9A%84%E5%9F%BA%E6%9C%AC%E6%93%8D%E4%BD%9C#%E5%91%BD%E4%BB%A4%E7%BB%86%E8%8A%82)
1. [从远程仓库只获取单个文件](https://github.com/YanXiaCPQ/theWinds/wiki/Git%E7%9A%84%E5%9F%BA%E6%9C%AC%E6%93%8D%E4%BD%9C#%E5%A6%82%E4%BD%95%E4%BB%8E%E8%BF%9C%E7%A8%8B%E6%BA%90%E4%B8%BB%E6%9C%8D%E5%8A%A1%E5%99%A8updatecheckout%E5%8D%95%E4%B8%AA%E6%96%87%E4%BB%B6)

# 1.基本操作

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

# 2.Git 分支管理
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

# 3.命令细节

一、 github添加、删除远程仓库

git remote用于管理远程仓库

git remote 不带参数时可以参看远程仓库名称



git remote -v 可以查看远程仓库名称和网址





git remote add  仓库名  仓库地址  添加远程仓库，同时设置远程仓库的名字，一般仓库名称是origin，当然你也可以写成其他的名字



git remote rm  origin       删除名字为origin的远程仓库



二、 github添加、删除本地分支

一个项目在本地的仓库可以有好几个分支。分支是用于项目版本的管理，不同分支上的代码版本可以不一样。

git branch 用于管理分支

git branch 可以查看本地仓库的分支情况



前面带星号的分支是你当前所处的分支。

git branch 分支名        创建分支



这样就创建了名为br的分支

git checkout 分支名      切换到特定分支



以上两个命令可以合成一个命令 ：git  checkout -b 分支名 相当于创建分支后还切换到新创建的分支

git branch -d 分支名   删除某个分支



此时存现错误是因为我们的现在工作在br分支下，所以不能删除该分支。所以必须先用 git checkout 分支名切换到其他分支后，才能删除br。







git merge 分支名   合并某个分支到现在的所处的分支





三、 github添加、删除远程分支

git branch -r 可以查看远程仓库的分支情况



origin的远程仓库下有一个dev分支

git branch -a 可以查看所以分支的情况，即本地分支和远程分支



上面部分是本地分支，下面红色的部分是远程分支：remotes/



远程分支的创建不能通过git branch 进行。而是在git  push的时候默认执行。

所以，我们需要先了解一下git push的用法。

git push <远程主机名>  <本地分支名>：<远程分支名>

需注意的是，分支的推送顺序写法是<来源地>：<目的地>

如果省略远程分支名则表示将本地分支推送到与之存在“追踪关系”的远程分支（通常两张同名），如果远程分支不存在，则会被新建。

我们先查看远程仓库中的分支，只有一个dev



运行：



再次查看：



远程仓库便多了一个名为des的分支



远程分支的删除也不能用git branch，同样采用git push

git push <远程主机名> --detete <删除分支名>





或者：

git push <远程主机名>   :<远程分支名>

省略本地分支名相当于推送了一个空的本地分支到远程分支上，就相当于删除了远程分支



当然，同删除本地分支一样，这时，我们也可能出现无法删除的情况

现在，我的远程仓库有两个分支：



我要删除一个：



出现如下错误：


这是因为在我们的远程仓库中master是默认分支，所以无法删除。所以我们需要将远程仓库中的默认分支改为另外的分支。当然，如果你现在的远程仓库中只有一个分支，则肯定是不能进行改变的，那我们可以先按照上述方法创建一个新的分支之后再更改。这里我有两个分支，所以无需更改。

进入github的远程仓库，点击如下界面中的setting



进入如下界面，再点击branch



设置branch中的default branch，更改为master之外的分支，这里我设置的dev，然后点击一下update后确认。



这样就把远程仓库的默认分支更改了

然后我们再执行删除master分支的操作



就成功了






四、 git fetch、pull命令的用法

这里我顺带记录一下git pull和fech两个命令的用法

git fetch <远程仓库>

这个命令用于取回远程仓库上的更新到本地仓库，默认是取回远程仓库上的所有更新，如果要取回指定分支上的内容，可以使用：

git fetch <远程仓库> <分支名>



这样取回的分支是不会影响本地仓库中的代码，通常用于查看他人进程。

取回远程分支之后，可以在远程分支的基础上创建新的分支





也可以将远程分支和本地分支合并：

git merge origin/dev

或者

git rebase origin/dev

表示将当前分支与远程分支合并

git pull <远程主机名> <远程分支>：<本地分支>



相当于将origin远程仓库中dev分支上的内容与本地master分支合并。

如果远程分支是与当前分支合并，可以省略冒号后的内容

# 4.如何从远程源主服务器update/checkout单个文件？
`git fetch`<br>
`git checkout origin/master -- path/to/file`  "path/to/file"直接写需要更新的文件路径，路径不需要再写远程主机的名字，直接写文件或文件夹的名字即可

# 5.git bush显示中文问题
针对`git status`: 输入  `git config --global core.quotepath false`  
针对整个git bush，在option中设置utf-8  