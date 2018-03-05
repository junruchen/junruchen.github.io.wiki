# Git 命令
Git 分布式版本控制系统

## 1. 安装成功后的配置命令
```
$ git config --global user.name "Your Name" 
$ git config --global user.email "email@example.com"
```

## 2. 工作流

1. 工作目录[Dir]，保存实际文件; ----add---->
2. 缓存区[Index]，临时保存改动; ----commit----> 
3. HEAD，指向最近一次提交的结果

## 3. 常用命令
```
$ git init      //创建仓库［master分支］
//注意：使用命令 $ ls -ah 可以查看被隐藏的 .git 目录，该目录用来跟踪管理版本库，最好不要手动修改

$ git status    //查看仓库状态
 
$ git add file  //添加文件到仓库，如：$ git add newFile.txt
$ git add -A    //添加所有变化到仓库，包括：修改文件，删除文件，增加新文件
$ git add *    //添加所有变化到仓库，与 $ git add -A 一样
$ git add .    //仅添加文件内容修改以及新文件到仓库，不包括被删除的文件
$ git add -u    //仅添加已经add的文件产生的变化到仓库，不会提交新文件

$ git commit -m "commit message"  //提交更改到仓库，引号内为说明信息

$ git diff file //查看某个文件修改的内容，如：$ git diff newFile.txt

$ git log <--pretty=oneline>   //查看历史提交日志，使用--pretty=oneline参数可以使每条日志展示的一行
//增加 --graph 可以查看分支合并图

$ git checkout --file          //将文件退回到最近一次 commit 或者 add 的状态，即版本库中的文件将替换工作区的文件

$ git rm file   //从本地仓库中删除文件
```
### 版本回退`[待验证]`
HEAD ：表示当前版本； HEAD^ ：表示上一个版本； HEAD^^ ：表示上上个版本；

HEAD～i ：表示第i个版本，如：HEAD～100: 表示之前第100个版本
```
$ git reset --hard 版本        //回退到某一个版本，如：git reset --hard HEAD^  回到上一个版本
$ git reset --hard commit_id  //回到指定commit_id的版本，commit_id可以使用下面一条命令获取

$ git reflog    //查看历史命令日志
```
### 远程仓库
```
$ git remote add origin 仓库地址   //与指定地址的仓库进行关联

$ git push origin 分支名称     //当前分支推送到远程仓库
//第一次推送可加上 -u 参数，以后的推送就可以使用简写命令 $ git push。如：$ git push -u origin master 

$ git remote   //查看远程仓库的信息， 可以使用参数 -v ，查看更详细的信息

$ git pull     //获取最新仓库数据
//在分支上使用 $ git pull 提示 no tracking information时，可使用 $ git branch --set-upstream-to=origin/分支名称
```
### 分支
```
$ git branch 分支名称    //创建分支
$ git branch           //查看所有分支，并用＊标记处当前分支
$ git branch -d 分支名称   //删除分支
$ git branch -D 分支名称   //强行删除一个未合并的分支

$ git checkout 分支名称        //切换分支
$ git checkout －b 分支名称    //创建并切换到该分支

$ git merge 分支名称    //合并指定分支到当前分支
//默认是 fast forword 模式合并，该模式合并后历史看不到合并记录
//可增加参数 -no-ff 使用普通模式合并，查看历史可以看到合并记录
```
### BUG分支
临时分支，当工作区有分支不能提交且必须创建一个临时分支时，可选择将工作现场存储
```
$ git stash        //存储当前的工作空间

$ git stash list   //查看存储的所有工作空间

$ git stash apply  //默认恢复第一个工作现场，可以增加 stash@{i} 指定恢复i现场。不会删除stash list中内容

$ git stash pop    //默认恢复第一个工作现场，可以增加 stash@{i} 指定恢复i现场。不会删除stash list中内容

$ git stash drop   //默认删除第一个工作现场，可以增加 stash@{i} 指定删除i现场
```
### 标签
```
$ git tag 标签名     //创建标签，默认标签在最新一次commit提交上面
$ git tag 标签名 commit_id    //将标签创建在相应的提交上
$ git tag -a 标签名 -m "标签说明"   //创建带说明信息的标签

$ git tag           //查看标签列表，按字母顺序排列
 
$ git tag -d 标签名  //删除标签

$ git push origin 标签名    //将标签推送到远程
$ git push origin --tags   //推送全部标签

$ git push origin :refs/tags/标签名   //删除远程标签
```
### Git自定义
在Git工作区的根目录下创建一个特殊的.gitignore文件，然后把要忽略的文件名填进去，Git就会自动忽略这些文件。

GitHub已经为我们准备了各种配置文件，所有配置文件可以直接在线浏览：https://github.com/github/gitignore
```
$ git check-ignore -v 名称     //检测.gitignore文件中该名称是否正确

$ git add -f 文件名            //强制添加被忽略的文件

$ git config --global alias.别名 命令名称   //为命令指定别名
如：$ git config --global alias.st status
如：$ git config --global alias.unstage 'reset HEAD'
```

