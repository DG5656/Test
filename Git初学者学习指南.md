# Git 初学者学习指南

> 适用环境：Windows、PowerShell、VS Code、Java 学习项目  
> 当前电脑已安装 Git：`git version 2.53.0.windows.3`

## 1. Git 是什么

Git 是一个**版本控制工具**。它可以记录文件每一次有意义的修改，让你能够：

- 查看自己改了什么；
- 保存一个可以恢复的版本；
- 撤销错误修改；
- 创建不同分支开发功能；
- 与其他人协作；
- 把本地代码同步到 GitHub、Gitee 等远程平台。

Git 不等于 GitHub：

- **Git**：安装在电脑上的版本管理工具；
- **GitHub/Gitee**：保存 Git 仓库的远程网站；
- 没有网络时，Git 的大部分功能仍然可以使用。

## 2. 必须理解的三个区域

Git 中的文件主要在三个区域之间流转：

```text
工作区                 暂存区                 本地仓库
正在编辑的文件  →  准备提交的修改  →  已保存的历史版本
                 git add          git commit
```

### 2.1 工作区（Working Tree）

你在 VS Code 中看到并修改的文件，例如 `Day2.java`。

### 2.2 暂存区（Staging Area）

暂时存放“下一次准备提交的修改”。执行 `git add` 后，修改进入暂存区。

### 2.3 本地仓库（Repository）

执行 `git commit` 后，Git 会把暂存区中的内容保存为一个历史版本。

> 提交不是上传。`git commit` 只保存到本地；`git push` 才会上传到远程仓库。

## 3. 第一次使用 Git

### 3.1 查看 Git 版本

```powershell
git --version
```

### 3.2 配置用户名和邮箱

用户名和邮箱会记录在每次提交中。邮箱可以使用 GitHub/Gitee 账号绑定的邮箱。

```powershell
git config --global user.name "你的名字"
git config --global user.email "你的邮箱"
```

查看配置：

```powershell
git config --global --list
```

这项全局配置通常保存在用户目录中，文件很小，不需要特意移动到 D 盘。

## 4. 创建第一个练习仓库

建议先创建一个独立练习目录，不要直接拿重要项目试验危险命令。

```powershell
New-Item -ItemType Directory -Path "D:\git-practice"
Set-Location "D:\git-practice"
git init
```

`git init` 会在当前目录创建隐藏的 `.git` 文件夹。从此，这个目录就成为 Git 仓库。

检查状态：

```powershell
git status
```

> `.git` 保存了仓库历史和配置，不要手动修改或删除。

## 5. 完成第一次提交

### 5.1 创建文件

可以在 VS Code 中创建 `Hello.java`：

```java
public class Hello {
    public static void main(String[] args) {
        System.out.println("Hello Git!");
    }
}
```

### 5.2 查看状态

```powershell
git status
```

新文件会显示为 `Untracked files`，表示 Git 还没有跟踪它。

### 5.3 添加到暂存区

只添加一个文件：

```powershell
git add Hello.java
```

添加当前目录下的全部修改：

```powershell
git add .
```

再次检查：

```powershell
git status
```

### 5.4 提交版本

```powershell
git commit -m "feat: add Hello program"
```

提交信息应该简短说明“这次修改做了什么”。

常用提交前缀：

| 前缀 | 含义 | 示例 |
|---|---|---|
| `feat` | 新增功能 | `feat: add user class` |
| `fix` | 修复问题 | `fix: correct age output` |
| `docs` | 修改文档 | `docs: add Git notes` |
| `refactor` | 重构代码 | `refactor: extract print method` |
| `test` | 添加或修改测试 | `test: add user test` |
| `chore` | 工具或杂项修改 | `chore: update gitignore` |

## 6. 每天最常用的 Git 工作流

每完成一个小功能，可以按这个顺序操作：

```powershell
git status
git diff
git add 文件名
git diff --staged
git commit -m "清晰的提交说明"
git log --oneline
```

各命令的作用：

1. `git status`：查看哪些文件发生了变化；
2. `git diff`：查看还没有暂存的具体修改；
3. `git add`：选择本次要提交的修改；
4. `git diff --staged`：提交前检查暂存内容；
5. `git commit`：保存一个本地版本；
6. `git log`：确认提交是否成功。

## 7. 查看修改和历史

### 7.1 查看当前状态

```powershell
git status
```

简洁显示：

```powershell
git status --short
```

常见标记：

- `??`：未跟踪的新文件；
- `M`：文件被修改；
- `A`：文件已加入暂存区；
- `D`：文件被删除。

### 7.2 查看未暂存的修改

```powershell
git diff
```

### 7.3 查看已暂存的修改

```powershell
git diff --staged
```

### 7.4 查看提交历史

```powershell
git log
git log --oneline
git log --oneline --graph --all
```

每个提交都有一个唯一的哈希值，例如：

```text
a1b2c3d feat: add Hello program
```

## 8. 撤销修改

撤销前先运行 `git status`，确认文件目前在哪个区域。

### 8.1 撤销工作区中未暂存的修改

```powershell
git restore Hello.java
```

这会丢弃该文件尚未提交的修改，操作前要确认内容不再需要。

### 8.2 把文件移出暂存区

```powershell
git restore --staged Hello.java
```

文件内容仍然保留，只是不再参与下一次提交。

### 8.3 修改最近一次提交信息

```powershell
git commit --amend -m "新的提交说明"
```

只建议修改尚未推送、且只有自己使用的提交。

### 8.4 恢复某个历史版本中的文件

```powershell
git restore --source 提交哈希 Hello.java
```

恢复后先检查差异，再决定是否创建新提交。

### 8.5 初学阶段不要随便使用

```powershell
git reset --hard
git clean -fd
```

它们可能直接删除未提交的修改或未跟踪文件。除非明确知道影响范围并且已有备份，否则不要执行。

## 9. 分支

分支可以让你在不影响主线代码的情况下开发新功能。

### 9.1 查看分支

```powershell
git branch
```

### 9.2 创建并切换分支

```powershell
git switch -c feature/user
```

### 9.3 切回主分支

```powershell
git switch main
```

如果主分支叫 `master`，则运行：

```powershell
git switch master
```

### 9.4 合并分支

先切换到要接收修改的分支，再执行合并：

```powershell
git switch main
git merge feature/user
```

确认合并成功后，可以删除已经完成的本地分支：

```powershell
git branch -d feature/user
```

## 10. 合并冲突

当两个分支修改了同一文件的同一位置时，Git 可能无法自动判断保留哪一份，于是产生冲突。

冲突文件可能出现：

```text
<<<<<<< HEAD
当前分支的内容
=======
另一个分支的内容
>>>>>>> feature/user
```

处理步骤：

1. 打开冲突文件；
2. 决定保留哪部分内容，或把两部分合理合并；
3. 删除 `<<<<<<<`、`=======`、`>>>>>>>` 标记；
4. 编译或测试代码；
5. 添加并提交解决结果。

```powershell
git add 冲突文件
git commit -m "fix: resolve merge conflict"
```

如果不想继续本次合并：

```powershell
git merge --abort
```

## 11. 远程仓库

### 11.1 本地仓库与远程仓库的关系

- 本地提交：`git commit`；
- 上传提交：`git push`；
- 下载并合并远程修改：`git pull`；
- 只下载远程信息、不自动合并：`git fetch`。

### 11.2 查看远程地址

```powershell
git remote -v
```

### 11.3 关联远程仓库

先在 GitHub 或 Gitee 创建一个空仓库，然后复制其 HTTPS 地址：

```powershell
git remote add origin https://github.com/用户名/仓库名.git
```

首次推送主分支：

```powershell
git branch -M main
git push -u origin main
```

以后通常只需要：

```powershell
git push
```

### 11.4 克隆现有仓库到 D 盘

```powershell
Set-Location "D:\"
git clone https://github.com/用户名/仓库名.git
```

### 11.5 获取远程更新

```powershell
git pull
```

执行 `pull` 前，最好先提交或妥善保存当前修改，避免本地修改与远程修改互相干扰。

## 12. `.gitignore`

`.gitignore` 用来告诉 Git：哪些生成文件、缓存或本地配置不应该提交。

Java 与 VS Code 学习项目可以使用：

```gitignore
# Java 编译结果
*.class

# 常见构建目录
out/
target/
build/

# 日志
*.log

# 操作系统文件
.DS_Store
Thumbs.db

# IDE 本地文件（按项目需要决定是否忽略整个目录）
.idea/
*.iml
```

注意：`.gitignore` 只对尚未被 Git 跟踪的文件生效。如果 `Day2.class` 已经提交过，需要执行：

```powershell
git rm --cached Day2.class
```

然后再提交这次变更。该命令只停止 Git 跟踪，通常不会删除工作区中的文件。

## 13. VS Code 中使用 Git

VS Code 左侧的“源代码管理”面板可以完成常用操作：

- 查看修改文件；
- 点击文件查看差异；
- 点击 `+` 暂存文件；
- 输入提交信息并提交；
- 切换或创建分支；
- 拉取和推送代码；
- 辅助解决合并冲突。

建议学习初期同时观察 VS Code 和终端：

1. 在 VS Code 中修改文件；
2. 在终端运行 `git status` 和 `git diff`；
3. 理解命令后，再使用图形界面提高效率。

## 14. 常见错误

### 14.1 `fatal: not a git repository`

原因：当前目录及其上级目录中没有 `.git`。

解决：

```powershell
Set-Location "正确的项目目录"
git status
```

如果这是一个全新项目，再执行：

```powershell
git init
```

不要在不确定的目录中随意初始化仓库。

### 14.2 `nothing to commit`

通常表示没有新修改，或者修改尚未保存。先检查：

```powershell
git status
```

### 14.3 提交后 GitHub 没有变化

原因：`git commit` 只提交到了本地，还没有推送。

```powershell
git push
```

### 14.4 文件已经 `add`，修改后为何还显示未暂存

`git add` 暂存的是执行命令时的文件内容。之后继续修改，就会同时存在“已暂存版本”和“新修改版本”。再次检查并执行：

```powershell
git diff
git diff --staged
git add 文件名
```

### 14.5 `push` 被拒绝

远程仓库可能存在本地没有的提交。先确认当前修改已妥善保存，然后：

```powershell
git pull
git push
```

如果出现冲突，先解决冲突，不要盲目使用强制推送。

## 15. 良好的提交习惯

- 一个提交只完成一件相对独立的事情；
- 提交前运行代码或测试；
- 提交前检查 `git diff --staged`；
- 不提交密码、令牌、数据库账号等敏感信息；
- 不提交 `.class`、日志、构建缓存等可重新生成的文件；
- 不要长期积累大量修改后一次性提交；
- 提交信息写“做了什么”，避免只写 `update`、`修改`、`123`。

适合当前学习项目的提交示例：

```text
feat: add Day2 User class
feat: add getter and setter methods
fix: remove duplicate public class modifier
docs: add notes about methods and objects
refactor: rename Text method to text
```

## 16. 七天学习安排

### 第 1 天：基本概念

- 理解工作区、暂存区、本地仓库；
- 学会 `init`、`status`、`add`、`commit`；
- 独立完成 3 次小提交。

### 第 2 天：查看变化

- 学会 `diff`、`diff --staged`、`log --oneline`；
- 修改 Java 文件并在提交前检查差异。

### 第 3 天：撤销操作

- 练习 `restore` 和 `restore --staged`；
- 区分“撤销文件修改”和“取消暂存”。

### 第 4 天：分支

- 创建 `feature/user` 分支；
- 在分支中修改 `User` 类；
- 切回主分支并完成合并。

### 第 5 天：冲突

- 在两个分支中修改同一行；
- 主动制造一次冲突；
- 手动解决并提交。

### 第 6 天：远程仓库

- 创建 GitHub 或 Gitee 仓库；
- 学会 `remote`、`push`、`pull`、`clone`；
- 在 D 盘重新克隆自己的项目。

### 第 7 天：完整实践

- 为 Java 学习项目添加 `.gitignore`；
- 完成一个小功能；
- 创建分支、提交、合并并推送；
- 用 `git log --oneline --graph --all` 查看完整历史。

## 17. 综合练习

在 `D:\git-practice` 中完成以下任务：

1. 初始化 Git 仓库；
2. 创建并提交 `Hello.java`；
3. 修改输出内容，用 `git diff` 查看变化；
4. 暂存修改，用 `git diff --staged` 再次检查；
5. 创建第二次提交；
6. 创建 `feature/user` 分支；
7. 添加 `User.java` 并提交；
8. 切回主分支，合并 `feature/user`；
9. 添加 `.gitignore`，忽略 `*.class`；
10. 编译 Java 程序，确认 `.class` 没有进入待提交列表；
11. 使用 `git log --oneline --graph --all` 查看历史。

完成标准：不看答案也能解释每条命令改变了哪个区域。

## 18. 常用命令速查表

| 目的 | 命令 |
|---|---|
| 查看版本 | `git --version` |
| 初始化仓库 | `git init` |
| 查看状态 | `git status` |
| 暂存文件 | `git add 文件名` |
| 暂存当前目录全部修改 | `git add .` |
| 查看未暂存修改 | `git diff` |
| 查看已暂存修改 | `git diff --staged` |
| 创建提交 | `git commit -m "说明"` |
| 查看简洁历史 | `git log --oneline` |
| 取消暂存 | `git restore --staged 文件名` |
| 撤销未暂存修改 | `git restore 文件名` |
| 查看分支 | `git branch` |
| 创建并切换分支 | `git switch -c 分支名` |
| 切换分支 | `git switch 分支名` |
| 合并分支 | `git merge 分支名` |
| 查看远程地址 | `git remote -v` |
| 下载仓库 | `git clone 仓库地址` |
| 拉取远程修改 | `git pull` |
| 推送本地提交 | `git push` |

## 19. 需要牢牢记住的五句话

1. `git add` 是放入暂存区，`git commit` 是保存到本地仓库。
2. `git commit` 不等于上传，上传使用 `git push`。
3. 执行命令前先用 `git status` 确认当前状态。
4. 提交前用 `git diff --staged` 检查真正要提交的内容。
5. 不确定时不要使用 `reset --hard`、`clean -fd` 或强制推送。
