# Git 技术手册 — 语法·参数·场景·工具集成

> 面向 VibeCoding 场景：Claude Code CLI / Codex / VSCode 全覆盖。
> 每条命令附语法、参数、作用、实际场景。

---

## 第零章：环境与基础

### 0.1 Git 配置（只做一次）

```bash
# 设置用户名（提交记录里显示的名字）
git config --global user.name "fenyan5312"

# 设置邮箱（关联 GitHub 账号用）
git config --global user.email "你的邮箱"

# 设置默认编辑器（提交时写多行信息用，一般不用改）
git config --global core.editor "code --wait"

# 查看所有配置
git config --list

# 查看某一项配置
git config user.name
```

**参数说明**：
- `--global`：对所有仓库生效（存在 `~/.gitconfig`）
- `--local`：只对当前仓库生效（存在 `.git/config`）
- 不加参数：默认 `--local`

### 0.2 初始化仓库

```bash
# 在当前目录初始化一个 Git 仓库
git init

# 在指定目录初始化
git init /path/to/project

# 创建一个初始空提交（干净起点）
git init --initial-branch=main   # 指定默认分支名为 main
```

**作用**：在目录下创建 `.git` 文件夹，Git 开始跟踪这个目录的所有变更。

**你不需要手动 init**，因为你的仓库已经存在。

---

## 第一章：日常三件套 — add / commit / push

### 1.1 git status — 查看当前状态

```bash
git status

# 简洁模式（推荐日常用）
git status -s
git status --short
```

**输出解读（`-s` 模式）**：

| 标记 | 含义 |
|------|------|
| ` M` | 已修改，未暂存（M 在右边） |
| `M ` | 已修改，已暂存（M 在左边） |
| `A ` | 新增文件，已暂存 |
| `??` | 未跟踪的新文件 |
| `D ` | 已删除，已暂存 |
| `MM` | 已暂存后又修改了（两个状态叠加） |
| `R ` | 已重命名 |

**完整模式输出结构**：

```
On branch main                    # 当前在 main 分支
Changes to be committed:          # 已暂存（下次 commit 会包含这些）
  (use "git restore --staged <file>..." to unstage)
        modified:   文件A.md

Changes not staged for commit:    # 已修改但未暂存
  (use "git add <file>..." to update what will be committed)
        modified:   文件B.md

Untracked files:                  # 新文件，Git 还不知道
  (use "git add <file>..." to include in what will be committed)
        文件C.md
```

### 1.2 git add — 暂存文件

```bash
# 暂存单个文件
git add 文件名.md

# 暂存当前目录所有改动（包括新增、修改、删除）
git add .

# 暂存所有改动（和上面一样，但路径范围不同）
git add -A
git add --all

# 暂存当前目录的修改和删除，但不包含新增文件
git add -u
git add --update

# 暂存某个目录下的所有文件
git add 然然/高数/

# 暂存所有 .md 文件
git add *.md

# 暂存时进入交互模式（可以逐行选择暂存哪些修改）
git add -p
git add --patch
```

**参数对比**：

| 命令 | 新增文件 | 修改文件 | 删除文件 | 范围 |
|------|---------|---------|---------|------|
| `git add .` | ✅ | ✅ | ✅ | 当前目录及子目录 |
| `git add -A` | ✅ | ✅ | ✅ | 整个工作区（所有目录） |
| `git add -u` | ❌ | ✅ | ✅ | 整个工作区（已跟踪的文件） |

**日常用 `git add .` 就够了。**

**`git add -p` 详解**（进阶，偶尔用）：

```
# 这会逐段展示你的修改，问你每段要不要暂存
Stage this hunk [y,n,q,a,d,s,e,?]? 

y = 暂存这段
n = 不暂存这段
q = 退出
a = 暂存这段和后面所有段
d = 不暂存这段和后面所有段
s = 把这段拆成更小的段
e = 手动编辑这段
```

场景：你改了一个文件的 5 处内容，但只想提交其中 3 处。

### 1.3 git commit — 提交

```bash
# 最常用：单行提交信息
git commit -m "更新高数错题"

# 不带 -m，会打开编辑器写多行提交信息
git commit

# 暂存所有已跟踪文件的修改并提交（跳过 add 步骤，但不包含新文件）
git commit -a -m "更新错题本"
git commit -am "更新错题本"     # -a 和 -m 可以合并写

# 修改最近一次提交的信息（还没 push 的时候）
git commit --amend -m "修正提交信息"

# 修改最近一次提交，不动信息，把新暂存的文件加进去
git commit --amend --no-edit
```

**参数**：
- `-m "信息"`：提交信息，简短说明你改了什么
- `-a`：自动暂存所有**已跟踪**文件的修改（新文件不行，必须手动 add）
- `--amend`：修改最近一次提交（信息或内容）
- `--no-edit`：不修改提交信息，只追加内容到上次提交
- `-v`：提交时在编辑器里显示本次修改的 diff

**提交信息规范**（推荐养成习惯）：

```
第一行：简述做了什么（不超过 50 字）
空一行
详细说明（可选）

举例：
更新高数第三章错题

修正了极限计算中等价无穷小替换的3道错题
新增了洛必达法则的笔记
```

**实际场景**：
```bash
# 场景：今天做了高数题，修改了错题本
git add 然然/高数/错题本.md 然然/高数/成绩报告.md
git commit -m "更新高数错题：修正极限计算3题，新增洛必达笔记"

# 场景：提交信息写错了，想改
git commit --amend -m "更正：更新高数错题"

# 场景：提交完了发现漏了一个文件
git add 漏掉的文件.md
git commit --amend --no-edit
```

### 1.4 git push — 推送到远程

```bash
# 推到默认远程的默认分支
git push

# 推到指定远程的指定分支（你的常用方式）
git push zhuanshengben main

# 首次推送并建立追踪关系（以后可以直接 git push）
git push -u zhuanshengben main
# 等价于：
git push --set-upstream zhuanshengben main

# 推送所有分支
git push --all

# 推送所有分支和标签
git push --tags

# 强制推送（覆盖远程，危险！）
git push --force
git push -f

# 安全的强制推送（远程有新提交时拒绝）
git push --force-with-lease
```

**参数详解**：
- `-u` / `--set-upstream`：建立本地分支和远程分支的追踪关系，以后这个分支可以直接 `git push` 不用再指定远程和分支名
- `--force` / `-f`：强制推送，用本地覆盖远程（别人的工作可能丢失）
- `--force-with-lease`：比 `--force` 安全，如果远程有你不知道的新提交会拒绝
- `--all`：推送所有分支
- `--tags`：推送所有标签

**你的实际场景**：
```bash
# 场景：第一次推到新仓库，建立追踪
git push -u zhuanshengben main

# 之后每次直接：
git push

# 场景：同时推到两个仓库
git push xiao9 main
git push zhuanshengben main
```

### 1.5 git pull — 拉取远程更新

```bash
# 拉取并合并（等价于 git fetch + git merge）
git pull

# 拉取指定远程和分支
git pull zhuanshengben main

# 拉取后用 rebase 合并（提交历史更干净）
git pull --rebase

# 拉取但不自动合并，只更新远程追踪
git fetch
```

**`git pull` vs `git fetch`**：

| | `git pull` | `git fetch` |
|---|-----------|------------|
| 下载远程更新 | ✅ | ✅ |
| 自动合并到本地 | ✅ | ❌ |
| 用途 | 快速同步 | 先看看远程有什么变化再决定 |

**实际场景**：
```bash
# 场景：每天开始工作前同步一下
git pull zhuanshengben main

# 场景：想先看看远程有什么新东西
git fetch zhuanshengben
git diff HEAD zhuanshengben/main   # 对比差异
# 确认没问题再合并
git merge zhuanshengben/main
```

---

## 第二章：查看与对比

### 2.1 git log — 查看提交历史

```bash
# 完整日志
git log

# 简洁一行（最常用）
git log --oneline

# 带图形的分支图
git log --oneline --graph

# 查看最近 N 条
git log -5
git log --oneline -5

# 查看某个文件的修改历史
git log --oneline -- 然然/高数/错题本.md

# 查看某个时间段
git log --since="2026-01-01" --until="2026-05-01"

# 查看某人的提交
git log --author="fenyan5312"

# 查看每次提交的文件变更统计
git log --oneline --stat

# 查看每次提交的完整 diff
git log -p

# 搜索提交信息中的关键词
git log --oneline --grep="高数"
```

**参数汇总**：
- `--oneline`：每条提交压缩成一行
- `--graph`：用 ASCII 字符画出分支结构
- `--stat`：显示每个提交改了哪些文件、增删多少行
- `-p`：显示每次提交的完整 diff
- `--author=`：按作者过滤
- `--since=` / `--until=`：按时间过滤
- `--grep=`：搜索提交信息
- `-n`：只显示最近 n 条

### 2.2 git diff — 查看差异

```bash
# 查看工作区和暂存区的差异（你改了什么还没 add 的）
git diff

# 查看暂存区和上次提交的差异（你 add 了什么还没 commit 的）
git diff --staged
git diff --cached    # 同义词

# 对比两个分支
git diff main feature

# 对比两个提交
git diff abc1234 def5678

# 对比某个文件
git diff -- 然然/高数/错题本.md

# 只看改了多少行（统计）
git diff --stat

# 对比工作区和上次提交的差异（跳过暂存区）
git diff HEAD
```

**实际场景**：
```bash
# 场景：提交前看看到底改了什么
git diff --staged

# 场景：看看别人改了什么
git diff main feature
```

### 2.3 git show — 查看某个提交的详情

```bash
# 查看最近一次提交的详细内容
git show

# 查看指定提交
git show abc1234

# 只看某个提交改了哪些文件
git show --stat abc1234

# 只看某个提交中某个文件的改动
git show abc1234 -- 然然/高数/错题本.md
```

---

## 第三章：撤销与回滚（核心重点）

### 3.1 工作区撤销 — 丢弃未暂存的修改

```bash
# 新版 Git（2.23+）推荐用法
git restore 文件名.md           # 丢弃单个文件的修改
git restore .                   # 丢弃所有未暂存的修改

# 旧版用法（也还能用）
git checkout -- 文件名.md
git checkout -- .

# 丢弃修改，同时把暂存区的也撤回（彻底还原到上次提交状态）
git restore --staged --worktree 文件名.md
```

**`git restore` vs `git checkout --`**：功能一样，`restore` 是新版专门用于撤销的命令，语义更清晰。

**参数**：
- 不加参数：只恢复工作区
- `--staged`：同时把文件从暂存区移除
- `--source=提交ID`：恢复到指定提交的版本（不写默认是 HEAD）
- `--worktree`：恢复工作区（默认行为，一般省略）

**实际场景**：
```bash
# 场景：AI 改坏了文件，想还原
git restore 然然/高数/错题本.md

# 场景：想还原到某个旧版本
git restore --source=abc1234 -- 然然/高数/错题本.md
```

### 3.2 暂存区撤销 — 取消 add

```bash
# 把文件从暂存区移回工作区（保留文件内容）
git restore --staged 文件名.md

# 旧版用法
git reset HEAD 文件名.md

# 取消所有文件的暂存
git restore --staged .
```

**实际场景**：
```bash
# 场景：add 了太多文件，想挑几个出来
git restore --staged 不想提交的文件.md
# 然后单独 add 想要的
git add 想要提交的文件.md
git commit -m "只提交这部分"
```

### 3.3 提交撤销 — 撤销 commit

```bash
# 撤销最近一次提交，保留修改在工作区（最安全，最常用）
git reset --soft HEAD~1

# 撤销最近一次提交，保留修改在暂存区
git reset --mixed HEAD~1
git reset HEAD~1           # --mixed 是默认值

# 撤销最近一次提交，丢弃所有修改（危险！）
git reset --hard HEAD~1

# 撤销最近 3 次提交
git reset --soft HEAD~3
```

**`HEAD~N` 含义**：
- `HEAD` = 最近一次提交
- `HEAD~1` = 倒数第二次提交
- `HEAD~2` = 倒数第三次提交
- 以此类推

**三种模式对比**：

| 模式 | commit | 暂存区 | 工作区 | 文件修改 |
|------|--------|--------|--------|---------|
| `--soft` | 撤销 | 保留 | 保留 | 保留 |
| `--mixed` | 撤销 | 撤销 | 保留 | 保留 |
| `--hard` | 撤销 | 撤销 | 撤销 | 丢失 |

**实际场景**：
```bash
# 场景：提交了但发现提交信息写错了，想重新提交
git reset --soft HEAD~1
git commit -m "正确的提交信息"

# 场景：提交了但发现改得不对，想回去重来
git reset --hard HEAD~1
```

### 3.4 远程回滚 — 撤销已 push 的提交

```bash
# 方法 A：revert（推荐，安全）
# 生成一个新的提交，内容是"反向操作"
git revert HEAD          # 撤销最近一次
git revert HEAD~2..HEAD  # 撤销最近 3 次
git revert abc1234       # 撤销指定提交
git push

# 方法 B：reset + force push（危险）
git reset --hard abc1234
git push --force
# 更安全的写法：
git push --force-with-lease
```

**`git revert` vs `git reset`**：

| | `revert` | `reset` |
|---|---------|--------|
| 历史 | 保留所有历史 + 新增一个"撤销"提交 | 擦除历史 |
| 安全性 | 安全，适合已推送 | 危险，覆盖远程 |
| 协作 | 别人不受影响 | 别人会出问题 |
| 用途 | 已 push 的提交 | 本地未 push 的提交 |

### 3.5 git stash — 临时保存修改

```bash
# 把当前所有修改临时存起来（工作区变干净）
git stash

# 存的时候加个备注
git stash push -m "正在改高数题，先存一下"

# 查看所有 stash 列表
git stash list

# 恢复最近一次 stash 的内容（并从列表中移除）
git stash pop

# 恢复但不从列表中移除
git stash apply

# 恢复指定的 stash
git stash apply stash@{2}

# 删除某个 stash
git stash drop stash@{0}

# 清空所有 stash
git stash clear

# 只 stash 暂存区的文件
git stash --staged

# 包含未跟踪文件
git stash -u
git stash --include-untracked
```

**实际场景**：
```bash
# 场景：正在改代码，需要紧急切换分支处理别的事
git stash push -m "改了一半的高数笔记"
git checkout 别的分支
# 处理完回来
git checkout main
git stash pop

# 场景：Claude Code 改了一堆东西，你觉得不好想全部重来，但又舍不得删
git stash push -m "AI 改的版本，先存着"
git restore .              # 回到上次提交的状态
# 如果后来觉得 stash 里的改得不错
git stash pop
```

---

## 第四章：远程仓库管理

### 4.1 git remote — 管理远程仓库

```bash
# 列出所有远程仓库（显示名称和 URL）
git remote

# 详细模式（显示 fetch 和 push 的 URL）
git remote -v

# 添加远程仓库
git remote add 名称 URL
git remote add origin https://github.com/fenyan5312/仓库名.git

# 修改远程仓库 URL
git remote set-url 名称 新URL

# 删除远程仓库
git remote remove 名称

# 重命名远程仓库
git remote rename 旧名称 新名称

# 查看某个远程仓库的详细信息
git remote show 名称
```

**你的实际场景**：
```bash
# 场景：查看你有哪些远程
git remote -v
# 输出：
# xiao9          https://github.com/fenyan5312/x9bf.git
# zhuanshengben  https://github.com/fenyan5312/zhuanshengben.git

# 场景：又新建了一个仓库，要加到本地
git remote add 新项目 https://github.com/fenyan5312/新项目.git
git push -u 新项目 main

# 场景：要推到两个远程
git push xiao9 main
git push zhuanshengben main
```

### 4.2 GitHub CLI（gh）— 从命令行操作 GitHub

```bash
# 登录
gh auth login

# 查看登录状态
gh auth status

# 创建仓库并推送（最爽的一条命令）
gh repo create 仓库名 --public --source="目录路径" --remote=远程名 --push

# 创建私有仓库
gh repo create 仓库名 --private --source="." --remote=origin --push

# 查看自己的仓库
gh repo list

# 删除仓库
gh repo delete 仓库名 --yes

# 在浏览器中打开仓库
gh repo view --web
```

**`gh repo create` 参数**：
- `--public` / `--private` / `--internal`：仓库可见性
- `--source=`：本地仓库路径
- `--remote=`：创建的远程名称
- `--push`：创建后立即推送
- `--clone`：创建后克隆到本地（和 `--source` 二选一）
- `--description="说明"`：仓库描述

---

## 第五章：分支管理

### 5.1 基础操作

```bash
# 查看本地分支
git branch

# 查看所有分支（包括远程）
git branch -a

# 创建新分支
git branch 分支名

# 切换分支
git checkout 分支名
git switch 分支名          # Git 2.23+ 推荐

# 创建并切换（二合一）
git checkout -b 分支名
git switch -c 分支名

# 删除本地分支
git branch -d 分支名       # 安全删除（未合并会拒绝）
git branch -D 分支名       # 强制删除

# 删除远程分支
git push origin --delete 分支名

# 重命名当前分支
git branch -m 新名称

# 查看各分支最后一次提交
git branch -v

# 查看哪些分支已合并到当前分支
git branch --merged

# 查看哪些分支未合并
git branch --no-merged
```

### 5.2 合并

```bash
# 把 feature 分支合并到当前分支
git checkout main
git merge feature

# 合并但不快进（保留分支历史）
git merge --no-ff feature

# 放弃合并
git merge --abort
```

### 5.3 rebase — 另一种合并方式

```bash
# 把当前分支的修改"搬"到目标分支的最新提交后面
git checkout feature
git rebase main

# 中途有冲突，解决后继续
git rebase --continue

# 放弃 rebase
git rebase --abort
```

**`merge` vs `rebase`**：

```
merge（合并）：
main:   A → B → C → M（合并提交）
                  \  /
feature:           D → E

rebase（变基）：
main:   A → B → C
                    \
feature:              D' → E'（基于 C 重新生成的提交）
```

**你现阶段用 merge 就行**，rebase 以后协作时再深入。

---

## 第六章：标签（Tag）

```bash
# 创建轻量标签
git tag v1.0

# 创建带说明的标签
git tag -a v1.0 -m "第一次正式发布"

# 查看所有标签
git tag

# 推送标签到远程
git push origin v1.0
git push --tags          # 推送所有标签

# 删除本地标签
git tag -d v1.0

# 删除远程标签
git push origin --delete tag v1.0
```

场景：每完成一轮复习打个标签，方便以后回看。

---

## 第七章：工具集成 — VSCode / Claude Code / Codex

### 7.1 VSCode 集成

**源代码管理面板**（Ctrl+Shift+G）：

```
┌─────────────────────────────────────────────┐
│  源代码管理                     + ○ ● ⊕ ... │
├─────────────────────────────────────────────┤
│  暂存的更改 (2)                             │
│    ✓ 然然/高数/错题本.md           − ↺      │
│    ✓ 然然/高数/成绩报告.md         − ↺      │
│                                             │
│  更改 (1)                                   │
│    ○ 然然/英语/错题本.md           + ↺      │
│                                             │
│  未跟踪的文件 (1)                           │
│    ○ 新文件.md                      + ↺     │
├─────────────────────────────────────────────┤
│  [  更新高数错题          ] [✓ 提交]        │
└─────────────────────────────────────────────┘
```

**操作对应**：
| VSCode 操作 | 等价 CLI 命令 |
|-------------|-------------|
| 点 `+`（暂存） | `git add 文件名` |
| 点 `−`（取消暂存） | `git restore --staged 文件名` |
| 点 `↺`（撤销修改） | `git restore 文件名` |
| 输入框 + ✓ 提交 | `git commit -m "信息"` |
| 点 `+`（全部暂存） | `git add .` |
| ... → 推送 | `git push` |
| ... → 拉取 | `git pull` |
| ... → 同步 | `git pull` + `git push` |
| ... → 创建分支 | `git checkout -b 分支名` |
| ... → 切换分支 | `git checkout 分支名` |

**VSCode 快捷键**：
- `Ctrl+Shift+G`：打开源代码管理
- `Ctrl+Shift+G G`：聚焦到 Git 面板（某些版本）
- 在文件上右键 → 可以看到更多选项（对比、恢复等）

**VSCode 内置 Git 命令面板**（Ctrl+Shift+P → 输入 "Git"）：
```
Git: Commit                 → 提交
Git: Push                   → 推送
Git: Pull                   → 拉取
Git: Fetch                  → 获取远程更新
Git: Create Branch          → 创建分支
Git: Checkout to            → 切换分支
Git: Merge Branch           → 合并分支
Git: Stash Changes          → 暂存修改
Git: Pop Latest Stash       → 恢复最近暂存
Git: Show Git Output        → 查看 Git 输出日志
```

### 7.2 Claude Code CLI 集成

Claude Code 能直接操作你的 Git 仓库，用自然语言就行。

**能做的事情**：

| 场景 | 直接说 |
|------|--------|
| 查看状态 | "看看当前 git 状态" |
| 查看差异 | "看看我改了什么" / "对比一下暂存区的改动" |
| 提交推送 | "帮我提交所有修改并推送到 zhuanshengben" |
| 只提交不推送 | "提交当前修改，提交信息写 xxx" |
| 回滚 | "撤销最近一次提交" / "回退到昨天的版本" |
| 恢复文件 | "把错题本恢复到上一个提交的状态" |
| 新建仓库 | "在 GitHub 创建新仓库叫 xxx 并推送" |
| 分支操作 | "创建一个新分支叫 feature" |
| 查看历史 | "看看最近 10 次提交" |
| 解决冲突 | "git 有冲突，帮我处理" |
| 对比差异 | "对比 main 和当前分支的区别" |
| 暂存修改 | "先 stash 当前修改" |

**Claude Code 会自动做的事**：
- 读取 `git status` 判断当前状态
- 读取 `git diff` 了解改了什么
- 选择合适的命令序列完成你的需求
- 遇到错误会自己诊断并修复

**Claude Code 的 Git 工作流**：
```
你输入需求 → Claude 分析 git 状态 → 执行正确命令 → 反馈结果
```

**建议用法**：
```
# 写完代码后
"帮我提交并推送，写个合适的提交信息"

# 改坏了
"刚才改的都不好，帮我撤销所有修改"

# 想看看改了什么
"看看我改了哪些文件，具体改了什么"

# 要部署/分享
"帮我推到新仓库，仓库名叫 xxx"
```

### 7.3 OpenAI Codex / Cursor 集成

**Cursor 编辑器**（VSCode 魔改版，内置 AI）：

Cursor 的 Git 操作和 VSCode 完全一样（它就是 VSCode），但多了 AI 辅助：

```
在 Cursor 的终端里：
- 可以直接用 CLI 命令
- 可以用 Ctrl+K 让 AI 帮你写 Git 命令
- 源代码管理和 VSCode 一模一样

Cursor 特有的：
- 在源代码管理面板，选中一个文件 → Ctrl+K → 可以让 AI 帮你写提交信息
- 改了文件后，AI 可以自动分析改动并生成提交信息
```

**Codex（OpenAI 的 CLI 工具）**：

```
# Codex CLI 里可以用自然语言：
"帮我 git add 所有修改并提交，提交信息写更新了错题"
"查看 git 历史，找到昨天关于英语的提交"
"把当前改动 stash 起来"
```

**Cursor + Git 常用操作**：

| 操作 | Cursor 方式 |
|------|-----------|
| 提交 | 源代码管理面板 + AI 生成提交信息 |
| 推送 | 终端 `git push` 或 ... → 推送 |
| 回滚 | 终端命令 或 右键文件 → 还原 |
| 对比 | 点击文件 → 自动显示 diff |
| 分支 | 左下角分支名 → 切换/创建 |

### 7.4 工具选择指南

```
你日常用什么？
│
├── 简单提交、日常操作
│   └── VSCode 源代码管理面板（点点鼠标最快）
│
├── 复杂操作、不确定怎么做
│   └── Claude Code CLI（说人话，它帮你搞定）
│
├── 用 Cursor 写代码
│   └── Cursor 终端 + AI 生成提交信息
│
├── 需要精细控制
│   └── 终端 CLI（最精确，参数自己定）
│
└── 创建远程仓库
    └── gh CLI 或 GitHub 网页
```

---

## 第八章：.gitignore — 让 Git 忽略某些文件

```bash
# 在项目根目录创建 .gitignore 文件
# 里面写要忽略的规则：

# 忽略所有 .log 文件
*.log

# 忽略某个目录
node_modules/

# 忽略某个具体文件
config.local.json

# 不忽略某个文件（即使上面的规则匹配了它）
!important.log

# 忽略所有 .tmp 文件但不忽略某个目录下的
*.tmp
!important/tmp/
```

---

## 第九章：git config — 配置项大全

```bash
# 用户信息
git config --global user.name "名字"
git config --global user.email "邮箱"

# 编辑器
git config --global core.editor "code --wait"

# 差异工具
git config --global merge.tool vscode
git config --global merge.vscode.cmd "code --wait $MERGED"

# 别名（给常用命令起短名）
git config --global alias.st "status -s"
git config --global alias.co "checkout"
git config --global alias.br "branch"
git config --global alias.cm "commit -m"
git config --global alias.lg "log --oneline --graph"

# 设了别名后：
git st      # = git status -s
git lg      # = git log --oneline --graph
git cm "信息"  # = git commit -m "信息"

# 查看所有配置
git config --list --show-origin    # 显示每个配置的来源文件

# 查看配置文件位置
git config --list --show-origin | grep user.name
```

---

## 第十章：完整场景速查

### 场景：VibeCoding 日常工作流

```
1. 打开 VSCode / Cursor
2. 让 Claude/Codex 改代码
3. 在源代码管理看改了什么
4. 确认没问题 → 暂存 → 提交 → 推送
5. 确认有问题 → 撤销 → 重新让 AI 改
```

```bash
# 完整 CLI 版
git status -s                          # 看改了什么
git diff                               # 看具体改动
git add .                              # 全部暂存
git commit -m "AI: 重构了错题本格式"    # 提交
git push                               # 推送
```

### 场景：AI 改坏了想重来

```bash
# 没提交
git restore .

# 已提交没推送
git reset --soft HEAD~1
git restore .

# 已提交已推送
git revert HEAD
git push

# 不想丢弃，想先存着
git stash push -m "AI 改的坏版本"
git restore .
```

### 场景：同时用多台电脑同步

```bash
# 电脑 A（学习完了，推上去）
git add .
git commit -m "今天学了英语第三章"
git push

# 电脑 B（打开，拉下来）
git pull
# 继续学习...
git add .
git commit -m "继续学了英语第四章"
git push
```

### 场景：从零创建项目并推到 GitHub

```bash
# 方式 1：本地先建好，再推
mkdir 新项目 && cd 新项目
git init
echo "# 新项目" > README.md
git add .
git commit -m "初始提交"
gh repo create 新项目 --public --source="." --remote=origin --push

# 方式 2：GitHub 先建好，再拉
gh repo create 新项目 --public --clone
cd 新项目
# 开始写代码...
git add .
git commit -m "第一次提交"
git push
```

### 场景：同一条命令推到两个远程

```bash
# 方法 1：分别推
git push xiao9 main
git push zhuanshengben main

# 方法 2：给一个远程配两个 URL
git remote set-url --add --push xiao9 https://github.com/fenyan5312/x9bf.git
git remote set-url --add --push xiao9 https://github.com/fenyan5312/zhuanshengben.git
# 以后直接 git push xiao9 就会同时推到两个仓库
```

---

## 附录：命令速查卡片

### 每天必用
| 命令 | 作用 |
|------|------|
| `git status -s` | 看状态 |
| `git add .` | 全部暂存 |
| `git commit -m "msg"` | 提交 |
| `git push` | 推送 |
| `git pull` | 拉取 |

### 经常查看
| 命令 | 作用 |
|------|------|
| `git log --oneline -10` | 最近 10 次提交 |
| `git diff` | 看未暂存的改动 |
| `git diff --staged` | 看已暂存的改动 |
| `git remote -v` | 看远程仓库 |

### 撤销救急
| 命令 | 作用 | 危险度 |
|------|------|--------|
| `git restore 文件` | 丢弃工作区修改 | ⚠️ |
| `git restore --staged 文件` | 取消暂存 | 安全 |
| `git reset --soft HEAD~1` | 撤销 commit 保留修改 | 安全 |
| `git reset --hard HEAD~1` | 撤销 commit 丢弃修改 | ⚠️⚠️ |
| `git revert HEAD` | 生成反向提交 | 安全 |
| `git stash` | 临时保存 | 安全 |
| `git push --force` | 强制推送到远程 | ⚠️⚠️⚠️ |

### 分支
| 命令 | 作用 |
|------|------|
| `git branch` | 列出分支 |
| `git checkout -b 名` | 创建并切换 |
| `git merge 分支` | 合并分支 |
| `git branch -d 名` | 删除分支 |

### 远程
| 命令 | 作用 |
|------|------|
| `git remote add 名 URL` | 添加远程 |
| `git remote remove 名` | 删除远程 |
| `git push -u 远程 分支` | 首次推送+建立追踪 |
| `gh repo create 名 --push` | 创建 GitHub 仓库 |

---

> 随时打开这个文件查命令。不需要背，用多了自然就记住了。
