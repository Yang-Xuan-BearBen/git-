git pull origin branch_name                    # 用于拉取和合并
git push -u origin branch_name                 # 将当前分支推送至远程仓库，并建立追踪关系
git branch -vv                                 # 查看远程关联状态
git push --set-upstream origin branch_name     # 推送代码并建立追踪





git stash                                      # 暂存已修改的文件
git stash -u                                   # 暂存已修改和新增的文件
git stash list                                 # 列出当前的暂存区
git stash pop stash@{1}                        # 获取stash@{1}版本的暂存区，然后删除stash@{1}暂存
git stash apply stash@{1}                      # 获取stash@{1}版本的暂存区，不删除stash@{1}暂存
git stash push -u -m "第二次尝试，样式处理不好"    # 暂存已修改和新增的文件，并命名

