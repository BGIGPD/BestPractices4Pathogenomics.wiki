# 课程介绍与准备

## 本课程项目包含哪些内容？

1. **维基页面** 包括：
    - 课程内容/时间表
    - 核心概念的快速介绍
    - 实践分析的逐步指导

2. **Git 仓库**，其中：
    - 我们会提前为你准备好必要的脚本和数据
    - 用于以下生信基础操作的练习：
        - 安装或加载必要的环境和包
        - 收集和存储数据集
        - 编辑和执行脚本
        - 提交代码更改
        - 推送和拉取更改以保持工作更新
    - 与团队同步和工作，实现协作

# 零基础准备工作

## 1.熟悉 Linux Shell

Shell 是一种程序语言，用于让用户与操作系统交互。通过它可以执行命令、运行程序以及操作文件和目录。以下是一些主流的Shell：

- **Bash（Bourne Again SHell）**：Linux 和类 Unix 操作系统中最常用的 Shell。
- **Zsh（Z Shell）**：具有语法高亮、命令补全和主题等功能的高级 Shell。
- **Fish（Friendly Interactive Shell）**：用户友好的 Shell，具有语法高亮、命令补全和自动建议等功能。

为了标准化教学，确保代码执行的一致性和练习的可操作性，我们建议大家在我们的堡垒机上使用 Bash Shell。以下是登录方法：

从本地终端：
```bash
ssh uomc-worker01.genomics.cn
```

使用 Xshell：
![Xshell 登录](images/xshell.png)

更多细节请查看我们关于 **如何使用堡垒机** 的指南。

对于 **Linux** 和 **Mac** OS 用户，Bash 已经预装在你的系统中，只需打开 `Terminal` （`终端`）即可。

对于 **Windows** OS 用户，获取 Bash 稍微复杂一些，有以下选择：

1. 在 Windows 机器上安装一个 Linux 发行版，例如 [Ubuntu](https://ubuntu.com/download/desktop) 或 [Fedora](https://getfedora.org/en/workstation/download/)。
2. 使用支持 Bash 的终端模拟器，例如 [Git Bash](https://git-scm.com/downloads) 或 [Cygwin](https://www.cygwin.com/)。
3. [推荐但安装比较复杂] Windows Subsystem for Linux (WSL)：Windows 10 的一项功能，允许你在 Windows 机器上直接运行 Linux 发行版。

更多学习 Shell 的资源：
- [Learn Shell](http://www.learnshell.org/)
- [Bash 参考手册](https://tiswww.case.edu/php/chet/bash/bashref.html)
- [Bash 快捷键](https://github.com/LeCoupa/awesome-cheatsheets/blob/master/languages/bash.sh)

## 2.使用虚拟环境（如 Conda/mamba）

Conda 是一个流行的包和环境管理系统，主要用于安装软件包、管理依赖关系以及创建隔离的环境。如果你曾经手动安装过包，那么尝试一下 Conda 会是个不错的选择。
Mamba 是 conda-forge社区针对conda运行缓慢的问题，开发的一个替代品，它使用C++重写了conda的依赖解析器，从而大大提高了conda的运行速度。

在我们的课程中出现的mamba命令，均可以用conda进行替换，请读者根据自己的使用习惯进行选择。


在UOMC服务器上，由于home目录的配额有限，请安装到`/data` 目录下，并使用我们推荐的mamba安装包：

```bash
mkdir /data/<yourname>
bash /data/Miniforge3-Linux-x86_64.sh
```
并在交互命令中选择安装到`/data/<yourname>/miniforge3`下。  

> 请注意，<yourname> 需要替换为你的用户名（需连同尖括号一起替换）。


而在个人电脑上，我们推荐直接安装在home目录下：

```bash
# 下载安装包
curl -L -O "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-$(uname)-$(uname -m).sh"

# 执行安装包
bash Miniforge3-$(uname)-$(uname -m).sh
```

如果安装成功，你的终端应该会显示类似以下的消息：

```
Unpacking payload ...

Installing base environment...

Preparing transaction: ...working... done
Executing transaction: ...working... done
installation finished.
```

## 3.使用 Git 进行版本控制

Git 是一个广泛使用的分布式版本控制系统，用于在软件开发过程中跟踪源代码的变化。它旨在以快速高效的方式处理从小型到大型的项目。

安装 Conda 并激活基础环境后，`git` 应该已经安装好了。

但如果你是第一次使用 Git，你可能需要配置你的作者信息，以便我们可以区分你的工作和其他人的工作。

```bash
git config --global --add user.name YourName # 将 `YourName` 替换为你的名字；
git config --global --add user.email YourEmail # 将 `YourEmail` 替换为你的电子邮件；
```

### 3.1 克隆课程仓库

进入你想要存储课程仓库的文件夹。当你登录到堡垒机后,运行以下命令：

```bash
cd /data/<yourname>
git clone https://github.com/BGIGPD/BestPractices4Pathogenomics.git
```

如果没有出错，你应该会看到以下输出：

```
Cloning into 'BestPractices4Pathogenomics'...
remote: Enumerating objects: 6, done.
remote: Counting objects: 100% (6/6), done.
remote: Compressing objects: 100% (4/4), done.
remote: Total 6 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
Receiving objects: 100% (6/6), done.
```

克隆仓库后，你应该会在当前目录中看到一个名为 `BestPractices4Pathogenomics` 的新文件夹。
进入该文件夹：

```bash
cd BestPractices4Pathogenomics
```

检查当前仓库状态以及所在分支
```bash
git status
```

切换到教程分支`2025`
```bash
git checkout 2025
```

### 3.2 创建你自己的工作分支

为你的工作创建一个新的分支。

**重要**：将 `YourName` 替换为你自己的名字或你想要使用的任何名字。
```
git checkout -b YourName
```
如果没有出错，你应该会看到以下输出：
```
Switched to a new branch 'YourName'
```

### 3.3 开始我们的工作

创建一个新文件夹和一个 README 文件。
```
mkdir YourName
```

然后进入该文件夹：
```
cd YourName
```

使用 `vi` 编辑它（它是 `vim` 的简写，了解更多基本用法可以点击 [这里](https://www.freecodecamp.org/news/vim-beginners-guide/)）：
```
vi README.md
```
在 vi 编辑器中，你应该先按 'i' 进入 `--INSERT--` 模式。

添加一个 `markdown` 语法的 h1 标题 "About this project"。写一些关于你的工作的内容，然后保存它。例如：
```markdown
# About this project

This is my work.
```

保存内容时，按 'ESC' 退出 `--INSERT--` 模式，然后输入：
```
:wq
```
保存并退出 vi 编辑器。这里 `w` 表示 `write`（保存），`q` 表示 `quit`。

### 3.4 将你的工作提交到仓库

```
git status
git add README.md
git status
git commit -m 'My work begin' README.md
```

### 3.5 与远程分支同步

```
git push origin YourName
```

> 注意，由于该操作是将本地代码推送到本教程仓库，若并非注册的项目成员，可能出现权限异常。本命令仅作演示，可以更换为任意有权限的项目仓库进行练习实践。

很好！你现在应该已经了解了 Git 风格的版本控制工作流程。

## 4.安装 R 和 RStudio

### 4.1 安装 R

R（[The R Project for Statistical Computing](https://www.r-project.org/)）是一种编程语言和环境，常用于统计计算、数据分析和可视化。它被统计学家、数据挖掘者和研究人员广泛用于各种涉及数据操作和分析的任务。
由于在远程服务器上显示图像通常较为复杂且不便，我们建议你在本地系统（笔记本电脑）上安装它。

找到下载页面，选择一个靠近你所在位置的镜像，并下载适合你操作系统的 R 的正确版本。
![下载和安装 R](images/R-download-page.png)

### 4.2 安装 RStudio

访问 RStudio 网站（[RStudio](https://www.rstudio.com/products/rstudio/download/)）并下载适合你操作系统的 RStudio 的正确版本。
![RStudio 安装程序](images/Rstudio-installer.png)


## 6.了解更多关于 Git 的基本操作

阅读以下部分并尝试它们！
1. 入门
    - [关于 Git](https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control)
    - [版本控制系统的简史](https://git-scm.com/book/en/v2/Getting-Started-A-Short-History-of-Git)
    - [什么是 Git？](https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F)
    - [命令行基础](https://git-scm.com/book/en/v2/Getting-Started-The-Command-Line)
    - [安装 Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
    - [首次使用 Git 配置](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup)
    - [获取帮助](https://git-scm.com/book/en/v2/Getting-Started-Getting-Help)
2. Git 基础
    - [获取 Git 仓库](https://git-scm.com/book/en/v2/Git-Basics-Getting-a-Git-Repository)
    - [记录对仓库的更改](https://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository)
    - [查看提交历史](https://git-scm.com/book/en/v2/Git-Basics-Viewing-the-Commit-History)
    - [撤销操作](https://git-scm.com/book/en/v2/Git-Basics-Undoing-Things)
    - [与远程仓库协作](https://git-scm.com/book/en/v2/Git-Basics-Working-with-Remotes)



# FAQ：网络原因导致代码无法从GitHub.com获取

暂时使用另一个 Git 代码托管平台

```bash
git clone https://gitee.com/bgigpd/BestPractices4Pathogenomics.git
```

将分支参数替换为你定义的名字。