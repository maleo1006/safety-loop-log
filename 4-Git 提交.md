---
tags:
  - Git
  - Github
  - 版本控制
  - 分支
  - gitignore
  - safety-loop
---
# Git 提交：从本地代码到 GitHub，搞懂每一次提交到底去了哪

> 项目代码写完只是第一步。真正开始维护一个项目，还要会记录每一次修改、管理分支、同步远程仓库，以及别把不该上传的文件传上去。
> 这篇顺着 SafetyLoop 的实际开发过程，把 Git 从"四个区域"到"日常提交"到"冲突和 .gitignore"整条链路走一遍。核心就四件事：**改了什么、准备提交什么、提交到了哪里、出问题怎么退回来。**

## 一、Git 到底在管什么：四个区域，三个动作

### 1.1 四个区域

```text
        修改代码
           ↓
┌──────────────────────┐
│ 工作区 Working Tree   │  ← 我正在编辑的文件
└──────────────────────┘
           │ git add
           ↓
┌──────────────────────┐
│ 暂存区 Staging Area   │  ← 本次准备提交的修改
└──────────────────────┘
           │ git commit
           ↓
┌──────────────────────┐
│ 本地仓库 Local Repo   │  ← 本地形成一个版本记录
└──────────────────────┘
           │ git push
           ↓
┌──────────────────────┐
│ 远程仓库 Remote Repo  │  ← GitHub 上的版本记录
└──────────────────────┘
```

这四层各有各的"当前状态"，命令只是把内容从一层搬到下一层。所以先记住每层怎么查、怎么搬：

| 区域 | 里面是什么 | 怎么看它 | 怎么往下一层搬 |
|---|---|---|---|
| 工作区 | 磁盘上真实的文件，改的、新建的、删的都在这里 | `git status`、`git diff` | `git add` |
| 暂存区 | 已经挑好、下次 commit 会包含的内容 | `git status`、`git diff --staged` | `git commit` |
| 本地仓库 | 一条条提交记录，每个 commit 一个 ID | `git log --oneline` | `git push` |
| 远程仓库 | GitHub 上那份，别人也能看到的历史 | `git remote -v`、网页上看 | `git pull` / `git fetch` 拉回来 |

### 1.2 三个核心动作

```bash
git add .
git commit -m "feat: add hazard export"
git push origin main
```

| 命令 | 干了什么 | 记成一句话 |
|---|---|---|
| `git add .` | 把工作区的修改放进暂存区 | 选内容 |
| `git commit -m "..."` | 把暂存区固化成一条本地版本记录 | 存版本 |
| `git push origin main` | 把本地提交同步到 GitHub | 传远程 |
## 二、本地项目怎么和 GitHub 关联起来

### 2.1 `git init` 和 `git clone`：方向是反的

| 命令 | 作用 | 适用场景 |
|---|---|---|
| `git init` | 把当前目录变成一个全新的本地 Git 仓库 | 本地已经有项目，才开始用 Git 管 |
| `git clone <地址>` | 把远程仓库连同全部版本历史复制到本地 | GitHub 上已经有仓库，想拉下来 |

一个是"本地先有，往上传"，一个是"远程先有，拉下来"。顺序不一样，别混。

### 2.2 本地仓库挂到远程仓库上

本地 `git init` 过、GitHub 上也建了空仓库，中间还差一根线：

```bash
git remote add origin https://github.com/用户名/仓库名.git
```

看当前挂了哪些远程地址：

```bash
git remote -v
```

```text
origin  https://github.com/用户名/仓库名.git (fetch)
origin  https://github.com/用户名/仓库名.git (push)
```

`origin` 只是**远程仓库的默认别名**，不是特殊命令，也不是 GitHub 的固定名字。叫 `github`、`upstream` 都行，只是全世界教程都写 `origin`。

## 三、日常开发的标准流程：status → add → commit → push

每做完一个功能就走一遍，别跳步。

### 3.1 第一步：先看改了什么

```bash
git status
```

`git status` 里的几个区块要认全，不然很容易把"没 add"当成"没改"：

| 出现在哪个区块 | 英文原文 | 意思 |
|---|---|---|
| 已暂存 | `Changes to be committed` | 下次 commit 会带上，已经 `add` 过 |
| 已改未暂存 | `Changes not staged for commit` | 改了但还没 `add`，**不会进这次提交** |
| 未跟踪 | `Untracked files` | 新建文件，Git 还没开始管 |
| 干净 | `nothing to commit, working tree clean` | 工作区和上次提交完全一致 |

它还会告诉你当前在哪个分支、有没有没提交的东西。例如：

```text
On branch main
Changes not staged for commit:
  modified: backend/src/main/java/...
  modified: frontend/src/views/...

Untracked files:
  backend/src/test/...
```

### 3.2 第二步：把要提交的内容放进暂存区

三种写法，区别只在范围：

| 命令 | 作用范围 | 什么时候用 |
|---|---|---|
| `git add .` | 当前目录及子目录下的变更 | 在项目根目录执行时最常用 |
| `git add -A` | 整个仓库的新增、修改、删除 | 想明确表达"整个仓库都算" |
| `git add 文件路径` | 只暂存指定文件 | 只想提交某几个文件 |

```bash
git add .
git add -A
git add backend/src/main/java/com/anxun/safetyloop/...
```

在项目根目录执行的话，`git add .` 通常就能覆盖整个项目的修改；`git add -A` 更像是把"整个仓库"这件事说清楚。

### 3.3 第三步：提交前再检查一遍暂存区

| 命令 | 比较的是哪两边 | 用来看什么 |
|---|---|---|
| `git diff` | 工作区 ↔ 暂存区 | "改了但还没 add"的内容 |
| `git diff --staged` | 暂存区 ↔ 上一次提交 | "即将进入这次 commit"的内容 |

```bash
git status
git diff
git diff --staged
```

**为什么非要这一步**：`git add` 只是把东西搬进暂存区，不代表这些都该提交。MinIO 测试文件、日志、密钥、别的项目的文件一旦混进去，尤其是 push 之后再发现，清理就得靠改写历史，很难看。

### 3.4 第四步：生成一次本地提交

```bash
git commit -m "feat: add hazard export"
```

`-m` 后面是本次提交的说明。提交成功后看历史：

```bash
git log --oneline
```

```text
8cbdb63 feat: complete safety-loop modules
68833be refactor: optimize project structure
```

每次 commit 都是一个版本快照，前面那串是提交 ID（SHA 的缩写）。

### 3.5 第五步：推送到 GitHub

```bash
git push origin main
```

| 部分 | 含义 |
|---|---|
| `git push` | 推送本地提交 |
| `origin` | 远程仓库别名 |
| `main` | 目标分支 |

执行成功后，GitHub 对应分支就更新了。

### 3.6 一套可以直接抄的流程

| 步骤 | 命令 | 目的 |
|---|---|---|
| 1 看状态 | `git status` | 确认在哪个分支、改了哪些文件 |
| 2 看内容 | `git diff` | 确认改动本身是对的 |
| 3 进暂存区 | `git add -A` | 挑出这次要提交的 |
| 4 查暂存区 | `git status` + `git diff --staged` | 确认没混进不该提交的 |
| 5 提交 | `git commit -m "feat: xxx"` | 本地形成一条记录 |
| 6 推送 | `git push origin main` | 同步到 GitHub |
| 7 看结果 | `git log --oneline -5` | 确认记录在、顺序对 |

**个人开发不用每次都敲全，但 `status → add → commit → push` 这条主线必须清楚。**

## 四、Commit Message：别写"update""修改一下"

### 4.1 时间久了回看，垃圾信息读不了

| 写法                                  | 时间久了打开提交记录的观感 | 能用吗 |
| ----------------------------------- | ------------- | --- |
| `update` / `修改代码` / `提交一下` / `test` | 完全想不起来改了什么    | 不能用 |
| `feat: add hazard export`           | 一眼知道加了隐患导出    | 能用  |

格式就一条：**`类型: 简短描述`**

```bash
git commit -m "feat: add hazard export"
git commit -m "fix: resolve login permission issue"
git commit -m "docs: update deployment guide"
git commit -m "refactor: optimize hazard service"
git commit -m "test: add hazard service tests"
```

### 4.2 常见提交类型

| 类型 | 含义 | SafetyLoop 里的例子 |
|---|---|---|
| `feat` | 新功能 | 新增隐患导出 |
| `fix` | 修复问题 | 修登录权限异常 |
| `docs` | 文档修改 | 更新 README、开发记录 |
| `style` | 不动逻辑的格式调整 | 空格、缩进、换行 |
| `refactor` | 重构 | 优化代码结构，外部功能不变 |
| `test` | 测试相关 | 新增或修改测试用例 |
| `chore` | 杂项维护 | 改工具配置、依赖维护 |
| `perf` | 性能优化 | 优化查询效率 |
| `build` | 构建系统或依赖配置 | 调 Maven、npm 构建 |
| `ci` | 持续集成配置 | 改 GitHub Actions 工作流 |

### 4.3 一次提交装多少东西

原则：**一个 commit 只表达一件事。**

不好的写法：`feat: add hazard export and update README and fix login and modify UI`。

一个功能动十个文件，放同一个 commit 完全没问题。**判断标准不是文件数量，是这些改动是不是同一件事。**

## 五、分支：为什么不能所有开发都堆在 main

### 5.1 分支是什么

从某个版本切出去，单独走一条开发路线：

```text
              feature/rabbitmq
             /
main ── A ── B ── C
             \
              feature/rag
```

`main` 是主分支，保存相对稳定的代码；新功能在独立分支上做，做完测过再合回来。

### 5.2 命名习惯

| 分支 | 用途 |
|---|---|
| `main` | 主分支 |
| `develop` | 开发集成分支 |
| `feature/rabbitmq` | RabbitMQ 功能开发 |
| `feature/rag` | RAG 功能开发 |
| `fix/login` | 登录问题修复 |

### 5.3 分支命令：想干什么，敲什么

| 想干什么 | 命令 |
|---|---|
| 看本地分支 | `git branch` |
| 看本地 + 远程分支 | `git branch -a` |
| 建分支（不切） | `git branch feature/rag` |
| 切过去 | `git switch feature/rag` |
| 建好并切过去 | `git switch -c feature/rag` |
| 合并进来（先切到接收方） | `git switch main` + `git merge feature/rag` |
| 推送新分支并建立跟踪 | `git push -u origin feature/rag` |
| 删已合并的本地分支 | `git branch -d feature/rag` |

`-u` 是建立"本地分支 ↔ 远程分支"的跟踪关系。配好之后，在这个分支上直接 `git push`、`git pull` 就行，不用再每次写 `origin 分支名`。

### 5.4 个人项目到底要不要分支

```text
main
  ├── feature/rabbitmq
  └── feature/rag
```

一个人开发、功能又小，直接往 main 上提交也没问题。但只要某个功能要做一段时间、中间还可能推翻重来（比如 RabbitMQ 那套 Outbox 改造），拉个分支更安全。**关键不是流程好看，是别让半成品把 main 弄坏。**

## 六、push / pull / fetch / merge：四个方向别搞混

### 6.1 一张表分清方向

| 命令 | 数据往哪走 | 会不会动我的代码 | 什么时候用 |
|---|---|---|---|
| `git push` | 本地 → 远程 | 不动 | 提交完传上去 |
| `git pull` | 远程 → 本地并合并 | **会** | 想直接拿远程最新 |
| `git fetch` | 远程 → 本地（只更新远程分支信息） | 不动 | 想先看看远程有什么变化 |
| `git merge` | 别的分支 → 当前分支 | **会** | 把功能分支合进来 |

### 6.2 push 和 pull

```bash
git push origin main
git pull origin main
```

`git pull` 通常等于两步：

```bash
git fetch
git merge
```

### 6.3 fetch：只看不动

```bash
git fetch origin
```

它会更新本地保存的远程分支信息，但不会把远程提交合进当前分支。可以先看完远程变化，再决定怎么整合。

### 6.4 merge：把"指定分支"合进"当前所在分支"

```bash
git switch main
git merge feature/rag
```

注意方向：**先切到接收方（main），再 merge 来源分支**。合并不是把所有分支都合一遍。

### 6.5 推之前为什么要先同步

同一个仓库在另一台电脑上改过，或者远程已经有新提交，直接 push 会被拒绝。

```bash
git status
git fetch origin
```

先确认当前分支和远程分支的关系，再决定 `pull`、`merge` 还是 `rebase`。本地没有未提交的修改、又确定要把远程 main 合进来，才执行：

```bash
git switch main
git pull origin main
```

> **不要在不了解工作区状态时，直接就 `pull`、`reset` 或 `--force`。** 先 `git status`，确认本地修改保住了没有，再动手。

## 七、冲突：两边改了同一个文件怎么办

### 7.1 冲突长什么样

我在本地把某行改成 A，远程把同一行改成 B，Git 判断不出该留哪个，就把两边都写进文件，让人手选：

```text
<<<<<<< HEAD
当前分支的内容
=======
准备合并进来的分支内容
>>>>>>> feature/rag
```

| 标记 | 含义 |
|---|---|
| `<<<<<<< HEAD` | 当前分支（我这边）的内容 |
| `=======` | 两边的分隔线 |
| `>>>>>>> feature/rag` | 正在合进来的那个分支的内容 |

### 7.2 解决步骤

| 步骤 | 做什么 | 命令 |
|---|---|---|
| 1 | 打开冲突文件，看清两边各改了什么 | — |
| 2 | 按业务含义定最终代码，必要时把两边合理部分合起来 | — |
| 3 | **删掉三个冲突标记** | — |
| 4 | 跑项目和测试，确认没把功能弄坏 | — |
| 5 | 重新加入暂存区 | `git add 冲突文件路径` |
| 6 | 确认状态、完成合并 | `git status` → `git commit` |

如果这次是 merge，所有冲突解决完再 `git commit`，Git 会生成合并提交（具体取决于合并方式和配置）。

> 冲突不是"选左边还是选右边"的二选一。它的本质是**读懂两份代码各自想干什么，再写出最终应该是什么**。看到冲突就无脑全选一边，是最容易把别人的改动吃掉的做法。

## 八、.gitignore：哪些文件不该进版本库

### 8.1 先分清"该提交"和"不该提交"

| 类别 | 例子 | 为什么不该提交 |
|---|---|---|
| 本地依赖 | `node_modules/` | 有依赖清单就能重装，几百 MB 传上去没意义 |
| 编译产物 | `target/`、`dist/`、`*.class` | 每次构建都变，历史里全是噪音 |
| 本地运行数据 | `/dev/minio/` | 是本机跑出来的数据，不是源码 |
| 日志 | `*.log`、`logs/` | 会一直增长 |
| IDE 配置 | `.idea/` | 每个人的 IDE 设置不同 |
| 缓存 | `__pycache__/`、`*.pyc`、`.pytest_cache/` | 解释器生成物 |
| 敏感配置 | `.env`、`application-dev.yml` | 里面有密码、密钥，传上去等于泄露 |
### 8.2 实际用的规则
```gitignore
# IDEA
.idea/

# Java 编译产物
target/
*.class

# 前端依赖与构建产物
node_modules/
dist/

# 日志
*.log
logs/

# Python 缓存
__pycache__/
*.pyc
.pytest_cache/

# 环境变量
.env
.env.*

# 本地开发配置（按项目实际情况调整）
application-dev.yml

# 本地 MinIO 数据
/dev/minio/
```

> **不要直接抄网上的 .gitignore。** 每个项目目录结构不同，规则到底管不管用，得看它匹配的路径在不在。

### 8.3 根目录和子目录的 .gitignore，管的地方不一样

```text
safety-loop/
├── .gitignore           # 整个仓库的通用规则
├── backend/
│   └── .gitignore       # 只针对 backend 及其子目录
└── frontend/
    └── .gitignore       # 只针对 frontend 及其子目录
```

| 位置 | 负责范围 | 适合放什么 |
|---|---|---|
| 根目录 `.gitignore` | 整个仓库 | 通用规则、根目录下的本地数据 |
| `backend/.gitignore` | backend 及其子目录 | Java/Python 后端特有的规则 |
| `frontend/.gitignore` | frontend 及其子目录 | 前端依赖、构建产物 |
## 九、IDEA 的按钮和命令行是同一件事

**IDEA 的 Git 面板是把命令可视化了**，不是另一套版本控制。

| IDEA 操作 | 等价命令 |
|---|---|
| Commit | `git commit` |
| Push | `git push` |
| Pull | `git pull` |
| Fetch | `git fetch` |
| 新建分支 | `git switch -c` / `git branch` |
| 合并分支 | `git merge` |
| 查看历史 | `git log` |

日常用 IDEA 点更省事，但常用命令得会。**出问题时，命令行更容易看清 Git 现在在哪一层、卡在哪一步。**

## 十、常用命令速查

### 10.1 按用途查

| 用途 | 命令 |
|---|---|
| 看状态 | `git status` |
| 看未暂存的改动 | `git diff` |
| 看已暂存的改动 | `git diff --staged` |
| 看提交历史 | `git log --oneline -5` |
| 暂存整个仓库 | `git add -A` |
| 提交 | `git commit -m "feat: xxx"` |
| 推送到远程 | `git push origin main` |
| 拉取并合并 | `git pull origin main` |
| 只取不合 | `git fetch origin` |
| 看远程地址 | `git remote -v` |
| 看本地和远程分支 | `git branch -a` |
| 建并切分支 | `git switch -c feature/rag` |
| 合并分支 | `git merge feature/rag` |
| 推送新分支 | `git push -u origin feature/rag` |
| 看某次提交改了什么 | `git show 提交ID` |
### 10.2 撤销与恢复：先看清在哪一层再动手

| 想撤销什么          | 命令                               | 后果                    |
| -------------- | -------------------------------- | --------------------- |
| 丢掉工作区某个文件的修改   | `git restore 文件路径`               | 修改直接没了，捡不回来           |
| 把文件从暂存区撤回，保留修改 | `git restore --staged 文件路径`      | 只是撤销 add              |
| 改最近一次提交的说明     | `git commit --amend -m "新的提交说明"` | 还没推送时安全；已推送会改写历史      |
| 看某次提交具体改了什么    | `git show 提交ID`                  | 只看不改                  |
| 找回被 reset 掉的提交 | `git reflog`                     | 看 HEAD 移动记录，从里面找提交 ID |
`--amend` 和 `reflog` 都跟"改写历史"有关：**没推送过的，随便折腾；已经推送的，先想清楚有没有别人在用这个分支。**
> 下面这两条不是"清理命令"，是**破坏性操作**：
> - `git reset --hard`：工作区和暂存区的修改直接丢。
> - `git push --force`：远程分支历史被覆盖，别人的提交可能就没了。
> 没有明确目的、没有确认没人在用这个分支之前，不要随手敲。

## 十一、最后：Git 真正要拿住的是什么

一开始学 Git 最容易变成背命令。真正理解之后会发现，就六件事：

| 能力 | 落到的具体动作 |
|---|---|
| 版本记录 | 每次 commit 说清改了什么，`git log` 能读懂 |
| 提交管理 | 一个 commit 一件事，`add` 之前先 `diff` |
| 分支管理 | 独立功能独立分支，别把 main 弄坏 |
| 远程同步 | `fetch` 看、`pull` 合、`push` 传，方向别反 |
| 变更审查 | `.gitignore` + `status`，敏感文件和垃圾文件别传上去 |
| 问题恢复 | 冲突会解，误操作知道用 `restore` 和 `reflog` 查回来 |

个人项目不用一上来就学 Git Flow，先把这条主线练熟：

```bash
git status → git add -A → git commit -m "feat: xxx" → git push origin main
```

分支、拉取、合并、冲突解决，都是在这条主线上加出来的能力。



搞懂 Git 提交

GIt不是背命令，是基本功。（叠甲：直接AI也可以，我自己觉得还是要学一学）。一直觉得 Git 就是把代码上传到 GitHub，还要背一堆命令，真正自己开始做完整项目之后，才发现版本管理还有这么多细节。这次结合 SafetyLoop 项目的开发经历，把 Git 的基础概念、日常提交、分支管理、.gitignore、IDEA 操作和实际踩过的坑整理了一遍。

