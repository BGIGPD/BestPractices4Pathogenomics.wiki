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


## 1.1 登录

为了标准化教学，确保代码执行的一致性和练习的可操作性，我们建议大家在我们的堡垒机上使用 Bash Shell。以下是登录方法：

从本地终端：
```bash
ssh uomc-worker01.genomics.cn
```

使用 Xshell：
![Xshell 登录](images/xshell.png)

更多细节请查看我们关于 **如何使用堡垒机** 的指南。

对于 **Linux** 和 **Mac** OS 用户，Bash 已经预装在你的系统中，只需打开 `Terminal` （`终端`）即可。

对于 **Windows** 系统用户，获取 Bash 稍微复杂一些，有以下选择：

1. 在 Windows 机器上安装一个 Linux 发行版，例如 [Ubuntu](https://ubuntu.com/download/desktop) 或 [Fedora](https://getfedora.org/en/workstation/download/)。
2. 使用支持 Bash 的终端模拟器，例如 [Git Bash](https://git-scm.com/downloads) 或 [Cygwin](https://www.cygwin.com/)。
3. [推荐但安装比较复杂] Windows Subsystem for Linux (WSL)：Windows 10 的一项功能，允许你在 Windows 机器上直接运行 Linux 发行版。

## 1.2 我现在在哪里？
![alt text](assets/whereami.png)

## 1.3 了解 Linux 文件系统

```bash
$ tree -L 1 /
/
├── bin -> usr/bin
├── bin.usr-is-merged
├── boot
├── cdrom
├── CloudrResetPwdAgent
├── dev
├── etc
├── home
├── lib -> usr/lib
├── lib64 -> usr/lib64
├── lib.usr-is-merged
├── lost+found
├── media
├── mnt
├── opt
├── proc
├── root
├── run
├── sbin -> usr/sbin
├── sbin.usr-is-merged
├── snap
├── srv
├── sys
├── tmp
├── usr
└── var
```

> 目之所及，皆为文件

![alt text](assets/FileTree.png)

### 1.4 文件类型

#### 1.4.1 普通文件

普通文件是存储数据或文本的文件，是最常见的文件类型。它们可以包含任何类型的数据，如文本文件、图片、音频文件、视频文件等。

#### 1.4.2 目录

目录是一种特殊的文件，用于组织和存储其他文件和目录。目录是文件系统中的树形结构的基础。

#### 1.4.3 链接  

链接是一种特殊的文件，用于指向另一个文件或目录。链接分为两种类型：硬链接（Hard Link）和软链接（Symbolic Link 或 Soft Link）。

#### 1.4.4 设备文件  

设备文件用于表示系统中的硬件设备。

#### 1.4.5 管道文件 / FIFO
管道文件是一种特殊的文件，用于进程间通信。它允许一个进程将数据写入管道，而另一个进程从管道中读取数据。

#### 1.4.6 套接字文件  

套接字文件用于网络通信或进程间通信。它允许不同进程之间通过网络协议进行通信。

### 1.5 路径

在 Linux 系统中，路径是用来定位文件和目录的一种方式，它对文件系统的组织和管理起着重要作用。

#### 1.5.1 绝对路径

绝对路径是指从根目录（/）开始的完整路径，它能够唯一地标识系统中的一个文件或目录。无论当前工作目录是什么，绝对路径都能准确地找到目标文件或目录。例如：
- `/home/student/.bashrc` 表示从根目录开始，经过 `home` 目录，再进入 `student` 用户的家目录，最后到达 `.bashrc` 文件夹中的 `file.txt` 文件。 
- `/usr/bin` 是一个常见的绝对路径，表示系统中存放可执行文件的目录。
绝对路径的优点是明确且唯一，不会因当前工作目录的变化而改变。它常用于在脚本中指定文件或目录的精确位置，确保程序能够正确地找到目标资源。

#### 1.5.2 相对路径

相对路径是从当前工作目录开始的路径，它依赖于当前的工作目录。相对路径的起点是当前目录，通过一系列的目录层级来定位目标文件或目录。例如：
- 如果当前工作目录是 `/home/student/biociao`，那么 `./miniforge3/LICENSE.txt` 就是一个相对路径，它表示从当前目录进入 `miniforge3` 文件夹，找到 `LICENSE.txt` 文件。
- `./Miniforge3-Linux-x86_64.sh` 表示当前目录下的 `Miniforge3-Linux-x86_64.sh` 文件。其中 `.` 表示当前目录。
- `../bin` 表示当前目录的上一级目录中的 `bin` 目录。其中 `..` 表示上一级目录。  

相对路径的优点是灵活性较高，特别是在处理同一目录下的文件或子目录时，使用相对路径可以避免路径冗长。但它也有局限性，因为它的含义依赖于当前工作目录，如果当前目录发生变化，相对路径可能会失效。

### 1.6 文件权限

![alt text](assets/FilePermission.png)

符号表示法使用字符来表示权限：
- 读权限（r）：用字符 `r` 表示    (4 或 100)。
- 写权限（w）：用字符 `w` 表示    (2 或 010)。
- 执行权限（x）：用字符 `x` 表示  (1 或 001)。
- 无权限（-）：用字符 `-` 表示。

### 1.7 环境变量

```bash
$ env
SHELL=/bin/bash
HISTSIZE=1000
HISTTIMEFORMAT=%F %T student
PWD=/home/student
LOGNAME=student
XDG_SESSION_TYPE=tty
HOME=/home/student
LANG=en_US.UTF-8
LS_COLORS=rs=0:di=01;34:ln=01;36:mh=00:pi=40;33:so=01;35:do=01;35:bd=40;33;01:cd=40;33;01:or=40;31;01:mi=00:su=37;41:sg=30;43:ca=00:tw=30;42:ow=34;42:st=37;44:ex=01;32:*.tar=01;31:*.tgz=01;31:*.arc=01;31:*.arj=01;31:*.taz=01;31:*.lha=01;31:*.lz4=01;31:*.lzh=01;31:*.lzma=01;31:*.tlz=01;31:*.txz=01;31:*.tzo=01;31:*.t7z=01;31:*.zip=01;31:*.z=01;31:*.dz=01;31:*.gz=01;31:*.lrz=01;31:*.lz=01;31:*.lzo=01;31:*.xz=01;31:*.zst=01;31:*.tzst=01;31:*.bz2=01;31:*.bz=01;31:*.tbz=01;31:*.tbz2=01;31:*.tz=01;31:*.deb=01;31:*.rpm=01;31:*.jar=01;31:*.war=01;31:*.ear=01;31:*.sar=01;31:*.rar=01;31:*.alz=01;31:*.ace=01;31:*.zoo=01;31:*.cpio=01;31:*.7z=01;31:*.rz=01;31:*.cab=01;31:*.wim=01;31:*.swm=01;31:*.dwm=01;31:*.esd=01;31:*.avif=01;35:*.jpg=01;35:*.jpeg=01;35:*.mjpg=01;35:*.mjpeg=01;35:*.gif=01;35:*.bmp=01;35:*.pbm=01;35:*.pgm=01;35:*.ppm=01;35:*.tga=01;35:*.xbm=01;35:*.xpm=01;35:*.tif=01;35:*.tiff=01;35:*.png=01;35:*.svg=01;35:*.svgz=01;35:*.mng=01;35:*.pcx=01;35:*.mov=01;35:*.mpg=01;35:*.mpeg=01;35:*.m2v=01;35:*.mkv=01;35:*.webm=01;35:*.webp=01;35:*.ogm=01;35:*.mp4=01;35:*.m4v=01;35:*.mp4v=01;35:*.vob=01;35:*.qt=01;35:*.nuv=01;35:*.wmv=01;35:*.asf=01;35:*.rm=01;35:*.rmvb=01;35:*.flc=01;35:*.avi=01;35:*.fli=01;35:*.flv=01;35:*.gl=01;35:*.dl=01;35:*.xcf=01;35:*.xwd=01;35:*.yuv=01;35:*.cgm=01;35:*.emf=01;35:*.ogv=01;35:*.ogx=01;35:*.aac=00;36:*.au=00;36:*.flac=00;36:*.m4a=00;36:*.mid=00;36:*.midi=00;36:*.mka=00;36:*.mp3=00;36:*.mpc=00;36:*.ogg=00;36:*.ra=00;36:*.wav=00;36:*.oga=00;36:*.opus=00;36:*.spx=00;36:*.xspf=00;36:*~=00;90:*#=00;90:*.bak=00;90:*.crdownload=00;90:*.dpkg-dist=00;90:*.dpkg-new=00;90:*.dpkg-old=00;90:*.dpkg-tmp=00;90:*.old=00;90:*.orig=00;90:*.part=00;90:*.rej=00;90:*.rpmnew=00;90:*.rpmorig=00;90:*.rpmsave=00;90:*.swp=00;90:*.tmp=00;90:*.ucf-dist=00;90:*.ucf-new=00;90:*.ucf-old=00;90:
LC_TERMINAL=iTerm2
SSH_CONNECTION=111.199.109.170 1966 172.31.0.122 22
LESSCLOSE=/usr/bin/lesspipe %s %s
XDG_SESSION_CLASS=user
TERM=xterm-256color
LESSOPEN=| /usr/bin/lesspipe %s
USER=student
LC_TERMINAL_VERSION=3.5.11
SHLVL=1
XDG_SESSION_ID=20
XDG_RUNTIME_DIR=/run/user/1000
SSH_CLIENT=111.199.109.170 1966 22
XDG_DATA_DIRS=/usr/local/share:/usr/share:/var/lib/snapd/desktop
PATH=/home/student/bin:/home/student/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin
DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/1000/bus
SSH_TTY=/dev/pts/0
_=/usr/bin/env
```

更多关于 Linux 操作的知识：  

- [鸟哥私房菜](https://linux.vbird.org) 
- [Linux Journey](https://linuxjourney.com)

更多Shell 的学习内容：
- [Learn Shell](http://www.learnshell.org/)
- [Bash 参考手册](https://tiswww.case.edu/php/chet/bash/bashref.html)
- [Bash 快捷键](https://github.com/LeCoupa/awesome-cheatsheets/blob/master/languages/bash.sh)



## 2.使用虚拟环境（如 Conda/mamba）

Conda 是一个流行的包和环境管理系统，主要用于安装软件包、管理依赖关系以及创建隔离的环境。如果你曾经手动安装过包，那么尝试一下 Conda 会是个不错的选择。
Mamba 是 conda-forge社区针对conda运行缓慢的问题，开发的一个替代品，它使用C++重写了conda的依赖解析器，从而大大提高了conda的运行速度。

在我们的课程中出现的mamba命令，均可以用conda进行替换，请读者根据自己的使用习惯进行选择。


在UOMC服务器上，由于home目录的配额有限，请安装到`/data` 目录下，并使用我们推荐的mamba安装包：

```bash
mkdir /data/<username>
bash /data/Miniforge3-Linux-x86_64.sh
```
并在交互命令中选择安装到`/data/<username>/miniforge3`下。  

> 请注意，<username> 需要替换为你的用户名（需连同尖括号一起替换）。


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
git config --global --add user.name username # 将 `username` 替换为你的名字；
git config --global --add user.email YourEmail # 将 `YourEmail` 替换为你的电子邮件；
```

### 3.1 克隆课程仓库

进入你想要存储课程仓库的文件夹。当你登录到堡垒机后,运行以下命令：

```bash
cd /data/<username>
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

**重要**：将 `username` 替换为你自己的名字或你想要使用的任何名字。
```
git checkout -b username
```
如果没有出错，你应该会看到以下输出：
```
Switched to a new branch 'username'
```

### 3.3 开始我们的工作

创建一个新文件夹和一个 README 文件。
```
mkdir username
```

然后进入该文件夹：
```
cd username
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
git push origin username
```

> 注意，由于该操作是将本地代码推送到本教程仓库，若并非注册的项目成员，可能出现权限异常。本命令仅作演示，可以更换为任意有权限的项目仓库进行练习实践。

很好！你现在应该已经了解了 Git 风格的版本控制工作流程。

## 3.6 了解更多关于 Git 的基本操作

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


## 4.安装 R 和 RStudio

### 4.1 安装 R

R（[The R Project for Statistical Computing](https://www.r-project.org/)）是一种编程语言和环境，常用于统计计算、数据分析和可视化。它被统计学家、数据挖掘者和研究人员广泛用于各种涉及数据操作和分析的任务。
由于在远程服务器上显示图像通常较为复杂且不便，我们建议你在本地系统（笔记本电脑）上安装它。

找到下载页面，选择一个靠近你所在位置的镜像，并下载适合你操作系统的 R 的正确版本。
![下载和安装 R](images/R-download-page.png)

### 4.2 安装 RStudio

访问 RStudio 网站（[RStudio](https://www.rstudio.com/products/rstudio/download/)）并下载适合你操作系统的 RStudio 的正确版本。
![RStudio 安装程序](images/Rstudio-installer.png)




# FAQ：网络原因导致代码无法从GitHub.com获取

暂时使用另一个 Git 代码托管平台

```bash
git clone https://gitee.com/bgigpd/BestPractices4Pathogenomics.git
```

将分支参数替换为你定义的名字。