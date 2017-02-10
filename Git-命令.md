## Git 分布式版本控制系统
### 安装成功后的配置命令
```
$ git config --global user.name "Your Name" 
$ git config --global user.email "email@example.com"
```
### 常用命令
```
$ git init      //创建仓库［master分支］。
//注意：使用命令 $ ls -ah 可以查看被隐藏的 .git 目录，该目录用来跟踪管理版本库，最好不要手动修改。
 
$ git add file  //添加文件到仓库，如：$ git add newFile.txt
$ git add -A    //添加所有文件到仓库

$ git commit -m "commit message"  //提交更改到仓库，引号内为说明信息

$ git status    //查看仓库状态

$ git diff file //查看某个文件修改的内容，如：$ git diff newFile.txt

$ git log <--pretty=oneline>   //查看历史提交日志，使用--pretty=oneline参数可以使每条日志展示的一行

$ git checkout --file          //将文件退回到最近一次 commit 或者 add 的状态，即版本库中的文件将替换工作区的文件。

$ git rm file   //从本地仓库中删除文件
```
### 版本回退
HEAD ：表示当前版本； HEAD^ ：表示上一个版本； HEAD^^ ：表示上上个版本；

HEAD～i ：表示第i个版本，如：HEAD～100: 表示之前第100个版本。
```
$ git reset --hard 版本        //回退到某一个版本，如：git reset --hard HEAD^  回到上一个版本。
$ git reset --hard commit_id  //回到指定commit_id的版本，commit_id可以使用下面一条命令获取。

$ git reflog    //查看历史命令日志
```
### 远程仓库
```
$ git remote add origin 仓库地址   //与指定地址的仓库进行关联。

$ git push origin 分支名称          //当前分支推送到远程仓库，第一次推送可加上 -u 参数，以后的推送就可以使用简写命令 $ git push。如：$ git push -u origin master 。


```
