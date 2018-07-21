# learngit

***

git学习指南（笔记）

## git使用指南
* git init 初始化（创建）仓库

***

* git add 文件
* git commit -m "提交描述"
###  修改之后重新提交
提交必走流程：
1. git add .(文件添加跟踪)
2. git commit -m '提交描述' （给提交加描述，以后看日志会更清楚）
## 以上两边只有对文件有修改就要执行。
* 如果只是修改已经提交过的文件（git add 执行过的文件），只需git commit -am 'first'一步即可完成提交
* -m '注释不能有空格'
***

* git push -u origin master 这是提交到远程仓库操作（后面接的是分支名，这里使用主分支）
* git diff 查看文件修改信息

# 链接远程仓库的两种方法
1. * **链接远程仓库`git remote add origin git@github.com:FengHanC/learngit.git`** 
   * _（仓库链接格式：git@github.com:用户名/仓库名.git）_
2. * **在GitHub上创建并克隆仓库`git clone git@github.com:FengHanC/learngit.git`**
   * _（格式同上）这时本地就会有一个仓库了_

> ### 远程仓库修改会影响本地的提交
> * 这时就需要用到git pull（推送）来同步本地仓库
> * 这时就可以正常push了，注意：git add/git commit是不能省的

### 版本回退
* `git log` 查看提交日志（查看日志id）按q退出查看
* `git reset --hard id` 日志id（取一小段6-8个左右，git会自动补全）


***

# 分支处理
1. 查看分支 git branch
2. 新建分支 git branch dev （dev分支名）
3. 切换分支 git checkout dev/master (切换的分支名)
4. 合并分支 git merge dev （切换回主分支操作）
5. 删除分支 git branch -d dev (dev要删除的分支)

***
### 个人总结的一些注意点：
1. 修改远程仓库文件，本地提交修改会冲突，所以要先将远程仓库的修改pull推送到本地，这样本地进行修改之后就能正常提交了。


***

# 本地对仓库文件的修改(删除)会出现上传错误问题
  * 目前解决方法是删除.git文件夹里的.COMMIT_EDITMSG.swp文件即可重新上传
  * 也可以直接在运行"git rm .git/.COMMIT_EDITMSG.swp"
***
