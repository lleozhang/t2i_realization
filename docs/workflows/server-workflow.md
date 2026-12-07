# 远程服务器与 Git 工作流程

## 工作环境与测试

项目主要工作环境为远程服务器 **32、33、34、35、36**。所有测试均须在其中的远程服务器上执行，包括单元测试、集成测试、冒烟测试及实验验证。可以从本地通过 SSH 操作，测试进程必须运行在远程服务器上。交付时记录服务器编号、执行命令、完整 Commit SHA、退出码及日志位置。

## 项目目录与分支

每台服务器上为每个项目保留一个项目根目录，每个分支使用根目录下独立的子目录。建议用 `git worktree` 共享 Git 对象和远程引用。例如，`t2i_realization/master/` 用于同步主分支，`t2i_realization/task-example/` 用于对应任务分支。

每次开始工作，先在服务器上的 `master/` 中检查状态并更新到最新的远程 `master`，再以更新后的提交作为任务基线。示例中 `task/example` 和 `task-example` 分别是新分支名和新子目录名。

```bash
# 在项目的 master/ 子目录中执行
git status --short --branch
git fetch --prune origin
git checkout master
git pull --ff-only origin master
git rev-parse HEAD
git rev-parse origin/master
# 确认工作树干净、两个 SHA 一致后，再创建新任务工作树
git worktree add -b task/example ../task-example origin/master
```

如果工作树有未提交修改，或 `master` 无法快进、与 `origin/master` 的 SHA 不一致，先保留现有工作并处理差异，再继续。已有任务子目录时复用该工作树。要把已有本地分支放入新的子目录，可使用 `git worktree add ../task-example task/example`，前提是该分支尚未在其他工作树检出。

只有任务明确指定继续某个未合并 PR 时，才使用该 PR 的分支子目录和指定基线。先核对 PR 编号、head 分支及完整 SHA，再从对应远程获取提交并检出。任务指定验收或实验 SHA 时，实际执行的提交必须与指定 SHA 一致。

后续使用 `git fetch` 更新远程引用、`git pull --ff-only` 同步对应分支、`git checkout` 检出所需引用，并在任务工作树中通过 `git push -u origin task/example` 首次发布任务分支。已有仓库通过这些命令增量同步，完整克隆仅用于服务器上的首次建库。

## 任务交付与流程沉淀

完成任务后，把能够复用的操作固化成脚本或 Markdown，放入 `docs/` 下并登记到 [可复用工作流目录](../README.md)。根据工作流类型记录用途、前置条件、执行命令和预期产物，方便下一次直接复用。
