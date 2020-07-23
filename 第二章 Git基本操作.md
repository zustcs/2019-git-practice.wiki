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

`git push`

将`commit`过的代码上传到远程仓库

## 图文操作

### 安装Git

#### Windows

钉钉群里上传了`Windows`版本的git安装包，根据系统的位数选择安装就行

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

#### 题外话

`Windows`、`Mac`、`Linux`等系统都是不错的开发环境，各有各的优点和缺点

请不要被网上的无脑吹蛊惑了，因为大部分情况都是知识储备不足......

希望大家不要形成鄙视链！

希望大家不要形成鄙视链！

希望大家不要形成鄙视链！

### 注册一个GitHub账号

国内可以直接访问，但是速度较慢，可以使用钉钉群内发的工具

访问[GitHub](https://github.com/)，填写用户名、邮箱、密码

点击`Sign up`

### 创建一个仓库（项目）

点击`Repositories`选项卡

再点击绿色的`New`

填写项目名为`git-practice`

第二行为`描述`可不填

选择`public`公开，这意味着所有人都可以看到你的代码

- [ ] `Initialize this repository with a README`是自动生成一个`README.md`文件（不选）

![2-1](./pic/2-1.png)

点击`Create repository`创建项目

完成后如图所示

![2-2](./pic/2-2.png)