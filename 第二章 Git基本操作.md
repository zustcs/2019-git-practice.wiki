下面的内容主要帮助大家理解，许多比喻可能不恰当

## 基本指令介绍

### 初始化

`git init`

这个命令将会在你操作的目录下生成`.git`文件夹

那么这个被操作的目录将被视为工作区（放代码的文件夹）

### 添加远程仓库

`git remote add 名字 链接`

### 暂存代码

`git add 文件名`

自动识别文件中修改的部分，移入一个临时区域

### 提交

`git commit -m "记录的注释"`

将临时区域中的代码打包并添加其对应的作用

以上两个操作相当于把修改、新增的代码贴个标签，比如`“添加了XXX功能”`、`“修复了XXX问题”`

### 上传

`git push 远程仓库名 本地分支`

将`commit`过的代码上传到远程仓库

## 图文操作

### 安装Git

#### Windows

钉钉群里上传了`Windows`版本的git安装包，根据系统的位数选择安装就行

下面提一点可选项：

![install](https://i.loli.net/2020/07/24/FL9nxMTcDfm1X2s.png)

勾选了`Windows Explorer integration`的话会在右键菜单栏里增加两个快捷方式

![menu](https://i.loli.net/2020/07/24/AWBvxXEgpTKIMYj.png)

`Git GUI`提供了`Git`操作的可视化界面，基本用不到，觉得菜单里碍眼可以不勾选

![ps](https://i.loli.net/2020/07/24/cUBJEKRxnYTzPoA.png)

`Git Bash`一般也用不太到，使用`Windows`自带的`PowerShell`也可以满足，在文件夹内`Shift+右键`就可以出现，觉得菜单里碍眼可以不勾选

![ps](https://i.loli.net/2020/07/24/eYM3fOA1WNUcPgn.png)

![Git Bash](https://i.loli.net/2020/07/24/MyB39jmDzetuhK6.png)

`Associate .git*` &`Associate .sh` 是为两个后缀的文件添加关联软件

`.git*`是指一些有关`git`的配置文件会关联记事本之类的编辑器

`.sh`是`Linux`内的`bash`脚本文件，和`Windows`中`.bat`的文件是一个道理

如果以后有需要可以写一些有关`Git`操作的脚本来辅助你快速完成相关操作，双击就可以在`Git Bash`里直接执行了

----

上面的图文不理解也没事，一路`Next`下去就行

#### Mac

可以先安装`Homebrew`

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
```

然后使用指令

```bash
brew install git
```

#### 说明

因为我的开发环境是`Windows`，所以后面的截图也都以`Windows`的环境为主，不过`Mac`的操作也都是类似的

上面`Mac`的操作是搜索出来的，不保证绝对有效，使用第一段指令的时候可能需要用到梯子

#### 题外话

`Windows`、`MacOS`、`Linux`等系统都是不错的开发环境，各有各的优点和缺点

如果看到类似于`Windows是最垃圾的开发平台`的话，请务必给一个差评

讲出这类话的人基本都只会用狭隘的眼光去判断事情，缺乏程序员谦虚的精神

对于计算机方面的东西来说一般永远都不会有个一个定论，更新迭代的非常快

当你的编程能力以及对计算机的了解达到一定程度之后，是不存在非系统不能解决的问题的（除了开发特定应用）

所以现在的主要目标还是提升自己的编程能力，而不是囿于开发环境的问题上

~~不过`Mac`长得确实挺好看~~

----

### 注册一个GitHub账号

国内可以直接访问，但是速度较慢，可以使用钉钉群内发的工具

访问[注册页面](https://github.com/join)，填写用户名、邮箱、密码

![sign up](https://i.loli.net/2020/07/24/jbHXc7IDlZiJsFe.png)

![verify](https://i.loli.net/2020/07/24/YoTFHlv8JPyIKDO.png)

验证完邮箱就可以正常使用了

### 配置你的Git信息

`Windows`中`Win+R`打开`运行`，在其中输入`cmd`回车，打开`命令提示符`（当然用`PowerShell`也行）

输入以下指令：

```bash
git config --global user.email "注册的邮箱"
git config --global user.name "注册的用户名"

# 示例
git config --global user.email "12345678@qq.com"
git config --global user.name "zhengxukun"
```

`--global`指的是全局设定，也就是以后`commit`操作的时候会默认填入这些信息

当然你也可以为不同的项目设置不同的`commit`作者信息，在项目目录内输入以上指令时去掉`--global`就行

### 创建一个仓库（项目）

点击`Repositories`选项卡

![repo](https://i.loli.net/2020/07/24/WeNcqoUzE6Af1LD.png)

再点击绿色的`New`![new](https://i.loli.net/2020/07/24/5IJ7aUXbt1j4RZF.png)

填写项目名为`git-practice`

第二行为`描述`可不填

选择`public`公开，这意味着所有人都可以看到你的代码

- [ ] `Initialize this repository with a README`是自动生成一个`README.md`文件（不选）

![2-1](https://i.loli.net/2020/07/24/RAjKGqgaQzc1PO5.png)

点击`Create repository`创建项目

完成后如图所示： 

![2-2](https://i.loli.net/2020/07/24/xCuMV1XL2ZzdwQb.png)

### 同步本地文件至GitHub

新建一个文件夹作为你的工作区

在文件夹内创建一个文件`README.md`并在里面输入`# 这是标题`（用记事本打开就行，也可以用下面的指令创建）

然后用`CMD`或是`PowerShell`打开该目录（文件夹内`Shift+右键`或是用`cd 文件夹路径`指令进入）

```bash
# 直接用指令创建文本文件(PowerShell)
echo "# 这是标题" | out-file README.md -encoding utf8

# 直接用指令创建文本文件(CMD)
chcp 65001 & echo # 这是标题 >> README.md
```

```bash
# 初始化
git init

# 添加文件
git add README.md

# 提交
git commit -m "添加了说明"

# 添加远程仓库并取名为origin 记得把下面的"GitHub用户名"部分替换掉，"git-practice"表示仓库名
git remote add origin https://github.com/GitHub用户名/git-practice.git

# 推送至仓库 -u 表示设置为默认参数，以后就可以直接输入 git push 就能完成推送了
git push -u origin master
```

`git push`时会提示输入`GitHub`账号密码，按要求填写就行

![2-10](https://i.loli.net/2020/07/24/KQV9zspMAHq7fuc.png)

然后打开`GitHub`看看是否成功了吧~

![2-11](https://i.loli.net/2020/07/24/Qzrp7KBdP2fwDoA.png)

----

`README.md`用的是`Markdown`语法，感兴趣可以学一下，上次钉钉群里发的`Typora`软件就是一个编辑器

## 作业

1. 完成上述图文操作
2. 在钉钉群发的表格内填写你的GitHub账号和邮箱，收集好后会统一邀请你们进实验室的群组，到时候需要在邮箱里接受邀请
3. 把平时练习写的代码传到`GitHub`上（可选）

（考虑到你们还有别的任务还有日常快乐，这次的作业截至到`2020-7-25 23:59:59`，慢慢完成）

[下一章 分支的创建与切换](https://github.com/zustcs/2019-git-practice/wiki/%E7%AC%AC%E4%B8%89%E7%AB%A0-%E5%88%86%E6%94%AF%E7%9A%84%E5%88%9B%E5%BB%BA%E4%B8%8E%E5%88%87%E6%8D%A2)