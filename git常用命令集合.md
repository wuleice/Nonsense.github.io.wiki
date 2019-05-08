1，从git库上clone代码到本地：

git clone http://xxxxxx.git

2，保存输入的用户密码到硬盘：

git config credential.helper store

3，从主干更新合入代码到本地分支：

git fetch

git merge origin/master

4，恢复本地代码和仓库上一致：

git reset --hard

5，删除远端不存在的分支

git remote prune origin