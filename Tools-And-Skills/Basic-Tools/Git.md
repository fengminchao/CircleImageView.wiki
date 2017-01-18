# Git
## 1.Git简介
Git是现今最好的分布式版本控制系统，最早由Linus 开发出来，Git最初是为了更好地管理 Linux 内核开发而设计，现今运用到各种系统开发协作中。

Git 特点：

* 速度飞快，适合开发管理各种大型项目
* 完全分布式
* 大多数操作都在本地完成，最后只要在有网的时候将本地仓库 push 到远程仓库即可
* 对非线性开发模式的强力支持

## 2.Git原理
Git 之所以是当今最好用的版本控制系统，是因为其在保存和对待各种信息的时候和其他版本控制系统存在着很大的差异，Git 对于数据的变更看作是对整个系统的一组快照，当每次提交更新时，Git 会将全部文件制成一个快照并保存这个快照的索引，Git 对带数据更像是一个快照流。

### Git 中的三种状态：
* 已提交
* 已修改
* 已暂存

已提交表示已经提交更新至 Git 仓库，已修改表示当前目录文件已经被修改，但还没暂存或提交至 Git 仓库，已暂存表示对一个修改的当前文件做了标记，但还没有提交至 Git 仓库。
 
所以引入了三个工作区域的概念：Git 仓库，工作目录，暂存区域
基本的 Git 流程也就是 ：
* 先初始化仓库：git init,在工作目录修改文件
* 使用 git add 将文件的快照放入暂存区域
* 使用 git commit -m "xxx" 提交更新，找到暂存区域的文件，将快照存储到 Git 仓库。

## 3.Git常用操作
### 最基本的几个命令
* 初始化当前目录，变为 Git 可管理的仓库：$ git init
* 把指定文件添加到暂存区：$ git add [filename]  
* 把目录下所有的文件添加到暂存区:$ git add .
* 把文件快照提交至 Git 仓库：$ git commit -m "xxx"
* 把本地仓库的推送到远程仓库 : $ git push [url] 

### 远程仓库相关的命令

* 克隆远程仓库至本地：$ git clone [url]
* 查看远程仓库：$ git remote -v
* 添加远程仓库：$ git remote add [name] [url]
* 删除远程仓库：$ git remote rm [name]
* 修改远程仓库：$ git remote set-url --push [name] [newUrl]
* 拉取远程仓库：$ git pull [remoteName] [localBranchName]
* 推送远程仓库：$ git push [remoteName] [localBranchName]

如果想把本地的分支 test 提交到远程仓库，并作为远程仓库的 master 分支，
或者作为另外一个名叫 test 的分支，如下：

```
$ git push origin test:master            // 提交本地 test分支作为远程的 master 分支
$ git push origin test:test              // 提交本地 test 分支作为远程的 test 分支
```

### 分支 (branch) 操作相关命令

* 查看本地分支：$ git branch
* 查看远程分支：$ git branch -r （ 如果还是看不到就先 git fetch origin 先 ）
* 创建本地分支：$ git branch [name] ----注意新分支创建后不会自动切换为当前分支
* 切换分支：$ git checkout [name]
* 创建新分支并立即切换到新分支：$ git checkout -b [name]
* 直接检出远程分支：$ git checkout -b [name] [remoteName] (如：git checkout -b myNewBranch origin/dragon)
* 删除分支：$ git branch -d [name] ---- -d选项只能删除已经参与了合并的分支，对于未有合并的分支是无法删除的。如果想强制删除一个分支，可以使用-D选项
* 合并分支：$ git merge [branch] ----将名称为[branch]的分支与当前分支合并
* 不论是否快进更新都创建注释,默认快进创建注释：$ git merge --no-ff [branch]
* 合并最后的2个提交：$ git rebase -i HEAD~2 ---- 数字2按需修改即可（如果需提交到远端$ git push -f origin master 慎用！）
* 创建远程分支(本地分支push到远程)：$ git push origin [name]
* 删除远程分支：$ git push origin :heads/[name] 或 $ git push origin :[name]

### 版本 (tag) 操作相关命令

* 查看版本：$ git tag
* 创建版本：$ git tag [name]
* 删除版本：$ git tag -d [name]
* 查看远程版本：$ git tag -r
* 创建远程版本(本地版本push到远程)：$ git push origin [name]
* 删除远程版本：$ git push origin :refs/tags/[name]
* 合并远程仓库的tag到本地：$ git pull origin --tags
* 上传本地tag到远程仓库：$ git push origin --tags
* 创建带注释的tag：$ git tag -a [name] -m 'yourMessage'
忽略一些文件、文件夹不提交

在仓库根目录下创建名称为".gitignore"的文件，写入不需要的文件夹名或文件，每个元素占一行即可，如
target
bin
*.db

### 版本回退

* 删除当前仓库内未受版本管理的文件：$ git clean -f
* 恢复仓库到上一次的提交状态：$ git reset --hard
* 回退所有内容到上一个版本：$ git reset HEAD^
* 回退 hello.md 这个文件的版本到上一个版本：$ git reset HEAD^ hello.md
* 回退到某个版本：$ git reset 057d 
* 将本地的状态回退到和远程的一样：$ git reset –hard origin/master  
* 向前回退到第3个版本：$ git reset –soft HEAD~3



## 4.更多
更多 Git 操作可以查看   
 [官方文档](https://git-scm.com/doc)  
 [Pro Git](https://git-scm.com/book/en/v2)


