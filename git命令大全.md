## 1.上传

+ 克隆远程仓库到本地

```git
git clone https://gitee.com/mangolinlin/note.git
```
## 2.新建代码库
+ 在当前目录新建一个git代码库
```git
git init
```
+ 新建一个目录，将其初始化为git代码库
```git
git init [project-name]
```
+ 下载一个项目和它的整个代码历史
```git
git clone [url]
```
## 3.配置
+ git的设置文件.gitconfig，它可以在用户主目录下（全局配置），也可以在项目目录下（项目配置）。
+ 显示当前的git配置
```git
git config--list
```
+ 编辑git配置文件
```git
git config -e [--global]
```
+ 设置提交代码时的用户信息
```git
git config [--global] user.name "[name]"
git config [--global] user.email "[email address]"
```
## 4.增加/删除文件
+ 添加指定文件到暂存区
```git
git add [file1] [file2] [……]
```
+ 添加指定目录到暂存区，包括子目录
```git
git add [dir]
```
+ 添加当前目录的所有文件到暂存区
```git
git add .
```
+ 添加每一个变化前，都会要求确认
+ 对于同一个文件的多处变化，可以实现分次提交
```git
git add -p
```
+ 删除工作区文件，并且将这次删除放入暂存区
```git
git rm [file1] [file2] ……
```
+ 停止追踪指定文件，但该文件会保留在工作区
```git 
git rm --cached [file]
```
+ 改名文件，并且将这个改名放入暂存区
```git
git mv [file-origina] [file-renamed]
```
## 5.代码提交
+ 提交暂存区到仓库区
```git
git commit -m [message]
```
+ 提交暂存区的指定文件到仓库区
```git
git commit [file1] [file2] …… -m [message]
```
+ 提交工作区自上次commit之后的变化，直接到仓库区
```git
git commit -a
```
+ 提交时显示所有diff信息
```git
git commit -v
```
+ 使用一次新的commit，替代上一次提交
+ 如果代码没有任何新变化，则用来改写上一次commit的提交信息
```git
git commit --amend -m [message]
```
+ 重新上一次commit，并包括指定文件的新变化
```git
git commit --amend [file1] [file2] ……
```
## 6. 分支
+ 列出所有本地分支
```git
git branch
```
+ 列出所有远程分支
```git
git branch -r
```
+ 列出所有本地分支和远程分支
```git
git branch -a
```
+ 新建一个分支，但依然停留在当前分支
```git
git branch [branch-name]
```
+ 新建一个分支，并切换到该分支
```git
git checkout -b [branch]
```
+ 新建一个分支，指向指定commit
```git
git branch [branch] [commit]
```
+ 新建一个分支，与指定的远程分支建立追踪关系
```git
git branch--track [branch] [remote-branch]
```
+ 切换到指定分支，并更新工作区
```git
git checkout [branch-name]
```
+ 切换到上一个分支
```git
git checkout -
```
+ 建立追踪关系，在现有分支与指定的远程分支之间
```git
git branch--set-upstream [branch] [remote-branch]
```
+ 合并指定分支到当前分支
```git
git merge [branch]
```
+ 选择一个commit， 合并进当前分支
```git
git cherry-pick [commit]
```
+ 删除分支
```git
git branch -d [branch-name]
```
+ 删除远程分支
```git
git push origin --delete [branch-name]
git branch -dr [remote/branch]
```
## 7.标签
+ 列出所有tag
```git
git tag
```
+ 新建一个tag在当前commit
```git
git tag [tag]
```
+ 新建一个tag在指定commit
```git
git tag [tag] [commit]
```
+ 删除本地tag
```git
git tag -d [tag]
```
+ 删除远程tag
```git
git push origin:refs/tags/[tagName]
```
+ 查看tag信息
```git
git show [tag]
```
+ 提交指定tag
```git
git push [remote] [tag]
```
+ 提交所有tag
```git
git push [remote] --tags
```
+ 新建一个分支，指向一个tag
```git 
git checkout -b [branch] [tag]
```
## 8.查看信息
+ 显示有变更的文件
```git
git status
```
+ 显示当前分支的版本历史
```git
git log
```
+ 显示commit历史，以及每次commit发生变更的文件
```git
git log --stat
```
+ 搜索提交历史，根据关键词
```git
git log -S [keyword]
```
+ 显示某个commit之后的所有变动，每个commit占据一行
```git
git log [tag]HEAD --pretty=format:%s
```
+ 显示某个commit之后的所有变动，其”提交说明“必须符合搜索条件
```git log [tag]HEAD --grep feature
```
+ 显示某个文件的版本历史，包括文件改名
```git 
git log --follow [file]
git whatchanged [file]
```
+ 显示指定文件相关的每一次diff
```git
git log -p [file]
```
+ 显示过去5次提交
```git
git log -5 --pretty --oneline
```
+ 显示所有提交过的用户，按提交次数排序
```git
git shortlog-sn
```
+ 显示指定文件是什么人在什么时间修改过
```git
git blame [file]
```
+ 显示暂存区和工作区的差异
```git
git diff
```
+ 显示暂存区和上一个commit的差异
```git
git diff --cached [file]
```
+ 显示工作区与当前分支最新commit之间的差异
```git
git diff HEAD
```
+ 显示两次提交之间的差异
```git
git diff [first-branch]……[second-branch]
```
+ 显示今天你写了多少行代码
```git
git diff --shortstat "@{0 day ago}"
```
+ 显示某次提交的元数据和内容变化
```git
git show [commit]
```
+ 显示某次提交发生变化的文件
```git
git show --name-only [commit]
```
+ 显示某次提交时，某个文件的内容
```git
git show [commit]:[filename]
```
+ 显示当前分支的最近几次提交
```git 
git reflog
```
## 9.远程同步
+ 下载远程仓库的所有变动
```git
git fetch [remote]
```
+ 显示所有远程仓库
```git
git remote -v
```
+ 显示某个远程仓库的信息
```git
git remote show [remote]
```
+ 增加一个新的远程仓库，并命名
```git
git remote add [shortname] [url]
```
 + 取回远程仓库的变化，并与本地分支合并
```git
git pull [remote] [branch]
```
+ 上传本地指定分支到远程仓库
```git
git push [remote] [branch]
```
+ 强行推送当前分支到远程仓库即使有冲突
```git
git push [remote] --force
```
+ 推送所有分支到远程仓库
```git
git push [remote] --all
```
## 10.撤销
+ 回复暂存区的指定文件到工作区
```git
git checkout [file]
```
+ 恢复某个commit的指定文件到暂存区和工作区
```git
git checkout [commit] [file]
```
+ 恢复暂存区的所有文件到工作区
```git
git checkout .
```
+ 重置暂存区的指定文件，与上一次commit保持一致，但工作区不变
```git
git reset [file]
```
+ 重置暂存区与工作区，与上一次commit保持一致
```git
git reset --hard
```
+ 重置当前分支的指针为指定commit，同时重置暂存区，但工作区不变
```git
git reset [commit]
```
+ 重置当前分支的HEAD为指定commit，同时重置暂存区和工作区，与指定commit一致
```git
git reset --hard [commit]
```

+ 重置当前HEAD为指定commit，但保持暂存区和工作区不变
```git
git reset --kep [commit]
```
+ 新建一个commit，用来撤销指定commit
+ 后者的所有变化都将被前者抵消，并且应用到当前分支
```git
git revert [commit]
```
+ 暂时将未提交的变化移除，稍后再移入
```git
git satsh
git stash pop
```
## 11.其他
+ 生成一个可供发布的压缩包
```git
git archive
```
