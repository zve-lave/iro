# Git / GitHub 常用指令速查

## 配置

```powershell
git config --list                              # 查看所有配置
git config --global user.name "名字"            # 设置用户名
git config --global user.email "邮箱"           # 设置邮箱
git config --global init.defaultBranch main    # 默认分支名
git config --global core.quotepath false       # 中文文件名不乱码
git config --global --list                     # 只看全局
```

## 创建 / 克隆

```powershell
git init                                       # 初始化仓库
git clone git@github.com:用户/仓库.git          # 克隆（SSH）
git clone --depth 1 仓库URL                     # 浅克隆
git clone -b 分支名 仓库URL                     # 克隆指定分支
```

## 日常流程

```powershell
git status                                     # 查看状态
git status -s                                  # 简洁模式
git diff                                       # 工作区 vs 暂存区
git diff --staged                              # 暂存区 vs 上次提交
git add 文件名                                  # 暂存指定文件
git add .                                      # 暂存全部（受 .gitignore 约束）
git add -A                                     # 全部（含删除）
git add -p                                     # 交互式分块暂存
git commit -m "说明"                            # 提交
git commit --amend -m "新说明"                  # 修改上次提交说明
git commit --amend --no-edit                   # 补充文件到上次提交
```

## 推送 / 拉取

```powershell
git push                                       # 推送到已跟踪的远程分支
git push -u origin main                        # 首次推送并建立跟踪
git push origin 分支名                          # 推送指定分支
git push --tags                                # 推送标签
git push origin --delete 分支名                 # 删除远程分支
git push -f --force-with-lease                 # 安全强推（rebase 后用）
git pull                                       # 拉取并合并
git pull --rebase                              # 拉取并变基（历史更干净）
git fetch --all --prune                        # 拉取所有更新并清理失效分支
```

## 历史查看

```powershell
git log --oneline                              # 一行一条
git log --oneline --graph --all                # 图形化看分支
git log -n 5                                   # 最近 5 条
git log --author="名字"                         # 按作者
git log --since="2026-01-01"                   # 按时间
git log -- 文件名                               # 某文件的历史
git log -p 文件名                               # 带具体改动
git blame 文件名                                # 逐行查看作者
git show 提交ID                                 # 查看某次提交
```

## 分支

```powershell
git branch                                     # 本地分支
git branch -a                                  # 全部分支（含远程）
git branch -v                                  # 带最后提交信息
git branch --merged                            # 已合并的分支
git switch 分支名                               # 切换分支（新版）
git switch -c 新分支                            # 创建并切换
git switch -c 本地分支 origin/远程分支           # 基于远程分支创建
git switch -                                   # 切回上一个分支
git branch -d 分支名                            # 删除已合并分支
git branch -D 分支名                            # 强制删除
```

## 合并 / 变基

```powershell
git merge 分支名                               # 合并到当前分支
git merge --no-ff 分支名                       # 保留合并记录
git merge --squash 分支名                      # 压缩成一个提交
git merge --abort                              # 放弃合并
git rebase main                                # 变基到 main
git rebase -i HEAD~3                           # 交互式修改最近 3 条提交
git rebase --continue                          # 解决冲突后继续
git rebase --abort                             # 放弃变基
git cherry-pick 提交ID                          # 挑单个提交
```

## 撤销与回滚

```powershell
# 工作区改动未暂存 → 丢弃
git restore 文件名
git restore .
git checkout -- 文件名                         # 旧版写法

# 已暂存未提交 → 撤回暂存（保留改动）
git restore --staged 文件名
git reset HEAD 文件名

# 已提交未推送 → 撤销提交
git reset --soft HEAD~1                        # 撤销提交，改动留在暂存区
git reset --mixed HEAD~1                       # 撤销提交和暂存，改动留工作区
git reset --hard HEAD~1                        # 彻底丢弃（危险）
git reset --hard origin/main                   # 本地对齐远程

# 已推送 → 用 revert（安全，不破坏历史）
git revert 提交ID
git revert HEAD

# 临时保存
git stash
git stash push -u                              # 含未跟踪文件
git stash list
git stash pop                                  # 恢复并删除记录
git stash apply                                # 恢复但保留记录

# 找回丢失的提交 / 分支
git reflog
git reset --hard HEAD@{3}
git checkout -b 恢复分支 提交ID
```

## 冲突处理

```powershell
git status                                     # 查看冲突文件
# 打开文件，处理 <<<<<<< ======= >>>>>>> 标记
git add 冲突文件
git commit                                     # 或 git rebase --continue
git merge --abort
git rebase --abort
git checkout --ours 文件                        # 取自己这边
git checkout --theirs 文件                      # 取对方那边
```

## 标签

```powershell
git tag                                        # 列出标签
git tag -a v1.0.0 -m "说明"                     # 附注标签
git tag -d v1.0.0                              # 删除本地标签
git push origin v1.0.0                         # 推送单个标签
git push origin --tags                         # 推送全部标签
git push origin --delete v1.0.0                # 删除远程标签
```

## 远程管理

```powershell
git remote -v                                  # 查看远程地址
git remote add origin 地址                      # 添加远程
git remote set-url origin 新地址                # 修改远程地址
git remote remove origin                       # 删除远程
git remote show origin                         # 查看远程详情

# Fork 后同步上游
git remote add upstream 原仓库地址
git fetch upstream
git merge upstream/main
git push origin main
```

## 忽略与清理

```powershell
# .gitignore 常用条目
# node_modules/
# target/
# dist/
# *.log
# .env
# .idea/
# .vscode/

git rm --cached 文件名                          # 停止跟踪但保留本地文件
git rm -r --cached node_modules
git clean -n                                   # 预览将删除的未跟踪文件
git clean -fd                                  # 删除未跟踪文件和目录（危险）
```

## 急救表

| 状况 | 指令 |
|---|---|
| 改乱了，全部回退到远程 | `git reset --hard origin/main` |
| 提错分支了 | 原分支 `git reset --hard HEAD~1`，正确分支 `git cherry-pick 提交ID` |
| 提交说明写错（未推） | `git commit --amend -m "新说明"` |
| 漏了文件 | `git add 文件 && git commit --amend --no-edit` |
| 误删分支 | `git reflog` 找 ID → `git switch -c 分支名 ID` |
| push 被拒（远程有更新） | `git pull --rebase` 后 `git push` |
| 撤销已推送的提交 | `git revert 提交ID && git push` |
| 项目搞脏了重来 | `git fetch --all && git reset --hard origin/main && git clean -fd` |

## 提交信息规范

```
feat:     新功能
fix:      修复 bug
docs:     文档
refactor: 重构
style:    格式（不影响逻辑）
test:     测试
chore:    杂务（构建、依赖）
```

## 习惯建议

1. 一次提交做一件事，避免巨量提交
2. 推之前先 `git pull --rebase`，减少无意义 merge
3. main 分支只通过 PR 合入，不直接 push
4. 提之前用 `git status` 和 `git diff` 确认
5. 强推只用 `--force-with-lease`，不用 `-f`
