**目录**
> 提供此目录方便您快速理清整体思路
* [1. Git 的安装与配置](#1-git-)
  * [a. 安装 Git](#a--git)
  * [b. 配置用户名和邮箱](#b-)
* [2. Fork TranslateProjcet 项目](#2-fork-translateprojcet-)
  * [a. 进行 Fork](#a--fork)
  * [b. Clone 你的仓库到本地](#b-clone-)
* [3. 获取 LCTT 的更新](#3--lctt-)
  * [a. 为 LCTT 添加别名](#a--lctt-)
  * [b. 获取 LCTT 更新并合并](#b--lctt-)
* [4. 在自己的仓库中进行翻译工作](#4-)
  * [a. 对你想要翻译的文章进行标注，避免重复翻译](#a-)
  * [b. 对你的文章进行翻译吧。](#b-)
  * [c. 翻译完成](#c-)
* [5. 一些问题的解决](#5-)



本篇主要介绍在命令行(linux 或者 Git Bash)下如何使用 **Git** 。

> 下文中 $ 表示普通用户的输入提示符；# 表示 Root 用户的输入提示符
>
> 命令后的 # 表示对该命令的注释

## 1. Git 的安装与配置

### a. 安装 Git

如果你的操作系统是 RHEL/CentOS/Fedora 等发行版，请使用如下命令来安装 git

```bash
$ su root
# yum -y install git 
```

如果你的操作系统是 Fedora 且版本高于 22，请使用如下命令

```bash
$ su root
# dnf -y install git
```
如果你的操作系统基于 ArchLinux ，请使用如下命令

```bash
$ sudo pacman -S git
```

### b. 配置用户名和邮箱

```
$ git config --global user.name "yourname"
$ git config --global user.email "youremail"
```

> `—global`是全局配置

> 这里的邮箱最好与 Github 注册邮箱保持一致

## 2. Fork TranslateProjcet 项目

> **为什么要 Fork？**
>
> 作为一个项目贡献者，你是不可以直接修改 LCTT/TranslateProject 这个仓库中的内容的。所以你要 Fork 这个项目，从而拥有一个自己的独立的仓库。
> 之后，你可以对自己的仓库进行修改、提交更新。然后在自己仓库的 Github 页面上提交 PR，从而完成对项目的贡献。
>
> （其中的相关词汇，你会在后续介绍中，逐渐明白）

### a. 进行 Fork

要 PR 推送，首先，我们需要去 [LCTT 项目](https://github.com/LCTT/TranslateProject)把仓库 Fork 到自己的仓库里。

如下图所示，我们点击 **"Fork"** 按钮，如果一切顺利（当然这里一般不会出什么错），接下来 Fork 成功后将跳转到 Fork 过来的项目，这就完成了 Fork 。

![Fork 项目](https://github.com/LCTT/wiki-images/raw/master/TranslateProject/05/1-fork-project.jpg)

![Fork 成功](https://github.com/LCTT/wiki-images/raw/master/TranslateProject/05/2-enter-your-own-project.jpg)

### b. Clone 你的仓库到本地

【推荐】使用 SSH URL 来 Clone 你的仓库

```bash
$ git clone --depth=1 git@github.com:yourname/TranslateProject.git
```

> SSH 比 HTTP 模式更加安全和快捷，但使用 SSH Clone 需要提前配置好你的 SSH-Key
>
> 具体可以参考 Github 官方教程：[生成并配置 SSH Key](https://help.github.com/articles/generating-ssh-keys)

或使用 HTTP URL 来 Clone 你的仓库

 ```bash
$ git clone --depth=1 https://github.com/yourname/TranslateProject.git 
 ```

> **如何找到两种 URL？**
>
> 两种 URL 都可以在 Fork 完成后，你自己的 TranslateProject 项目页面中找到，具体可以参考下方的截图
>
> ![获取 URL](https://github.com/LCTT/wiki-images/raw/master/TranslateProject/05/3-get-fork-url.jpg)

## 3. 获取 LCTT 的更新

> 建议在每次翻译进行之前，都重新获取 LCTT 的更新

世界不会因我们的无知而停下脚步，所以，在你进行上述操作的时候，LCTT/TranslateProject 这个主项目可能进行了更新。所以在开始翻译之前，我们最好获取 LCTT 的更新，使自己的电脑中仓库内容是和 LCTT/TranslateProject 同步的。

### a. 为 LCTT 添加别名

> 这一步需要进入你本地的 TranslateProject 目录。进入这个目录后，Git Bash 提示将会变色，Linux 命令行下则没有变化

```
$ cd TranslateProject/
$ git remote add LCTT https://github.com/LCTT/TranslateProject.git  
$ git branch -av
```

> 上述命令中的 LCTT 是别名，别名可以任意填写，之后可以用将这个分支fetch到本地，然后可以通过 branch 命令查看改动，有更新的话再合并。

### b. 获取 LCTT 更新并合并

```bash
$ git checkout master
$ git fetch LCTT
$ git reset --hard LCTT/master
$ git push -f origin master
```

## 4. 在自己的仓库中进行翻译工作

### a. 对你想要翻译的文章进行标注，避免重复翻译

1. 进入 TranslateProject 目录

```Bash
$ cd TranslateProject/ #不管是对版本库做什么操作一定要先进入版本库的目录
```

2. 找到你要翻译文章，为该文章开启新的分支

 ```bash
$ git branch translate-new master # 这里的 translate-new 是分支名，可以改成任何你自己喜欢的分支名
$ git checkout translate-new 
 ```

3. 找到你想翻译的文章，打开文件，在文件的头部(一般是第一行)进行署名，说明此文章正在由你翻译，一般的格式是“【某某翻译中】”（或者使用英文"Your Github ID Translating")
4. 提交更改，并推送到自己的仓库

```
$ git add filename #注意：一定要进入TranslateProject目录后再做此操作;此处的 filename 是你要翻译的文章名
$ git commit -m "YourGithubID translating"  #""内可以是任何可以说明你正在翻译此篇文章的内容，如"某某翻译中"
$ git push origin translate-new  
```

> 注：在使用add添加文件到索引中时，如果文件名有空格，那么，有三种方式供你选择：
>
> 1. 使用TAB键补全
> 2. 给文件名加上引号，如："a b c.md"
> 3. 使用转义符号""来转义如空格之类的字符，如：a\ b\ c.md

5. 发起  Pull Request 

> 默认情况下，PR操作是无法使用CLI工具进行的，我们要回到网页上继续操作。
>
> （但是，如果你非要使用CLI工具进行PR操作，请访问 [Github command line tools](http://nodegh.io/)（网站的访问和工具的下载都需要翻墙）

打开 GitHub 网页，选择我们已 Fork 的 LCTT 的项目。

![找到项目](https://github.com/LCTT/wiki-images/raw/master/TranslateProject/05/4-enter-your-own-project-from-index.jpg)

进入到项目页面后，切换项目到我们刚刚创建的 **translate-new** 分支

![](https://github.com/LCTT/wiki-images/raw/master/TranslateProject/05/5-switch-branch.jpg)

![](https://github.com/LCTT/wiki-images/raw/master/TranslateProject/05/6-make-new-pull-request.jpg)

下面的截图中，有个重点不能错，在截图中标记1的是不能错的，如果顺序不对，会导致LCTT收不到你PR，但是如果你之前的操作都是正确的，这里也会是正确的，若要修改，点击即可。

![](https://raw.githubusercontent.com/LCTT/wiki-images/master/TranslateProject/05/7-compare-file-changes.jpg.jpg)

你会进入如下所示页面，会要求你写提交原因或理由，一般在标题中写**“某某翻译中”** 或 **“翻译完成”** 等可描述你所做更改的文字加上文章名字,最后点击 **“Creat pull request”** ，如果成功则会自动跳转到相应页面。

![](https://github.com/LCTT/wiki-images/raw/master/TranslateProject/05/8-open-a-pull-request.jpg)

### b. 对你的文章进行翻译吧。（喂，还不快去翻译？）

### c. 翻译完成

1. 翻译完成需要将文章从 source 目录移动到 translated 目录（ source 目录中不要保留文章的英文原始档案）

```bash
$ cd TranslateProject/
$ mv source/filename translated/
或
$ cp source/filename translated/
$ rm -fr source/filename
```

2. 提交更改并推送到自己的仓库

```bash
$ cd TranslateProject/  
$ git add -A  # 或 git add filename
$ git commit -am "translated"
$ git push origin translate-new 
```

3. 发起 Pull Request（简称 PR ）

PR 的发起步骤，和之前的介绍是相同的。

## 5. 一些问题的解决

当然如果出现一些暂时无法解决的问题（比如：push 的时候要求先 pull ，然后又无法 pull ；等等），这个时候有两个简单的解决方案：

1. 重新 Clone 
2. 重新 Fork

重新 Clone ，就是把 **本地的 TranslateProject 删除** ，然后再 Clone 一次。但是不是每次重新 Clone 都能解决问题。

所以就有了重新 Fork ，步骤如下：

例如 ，你要删除已经 Fork 过的 TranslateProject ，那么操作如下：

到自己 Fork 过的仓库里选择 **Setttings** ，然后选择 **Options** ==> **delete this repository** ，如图：

![](https://github.com/LCTT/wiki-images/raw/master/TranslateProject/05/9-enter-settings.jpg)

![](https://github.com/LCTT/wiki-images/raw/master/TranslateProject/05/10-find-the-delete-button.jpg)

点击 **Delete This Repository** 

![](https://github.com/LCTT/wiki-images/blob/master/TranslateProject/05/11-confirm-delete.jpg)

到这里你之前 Fork 的仓库就会被删除，现在再去[LCTT](https://github.com/LCTT/TranslateProject) 重新 Fork 一下就好。

关于 Git 命令行工具使用的说明就到这里，感谢阅读！

----

初稿原本：[Vito](http://vitoinworld.farbox.com/)

初稿修改：[Vic___](http://www.vicyu.net/) , [hongchuntang](https://github.com/hongchuntang), [intermerlin](https://github.com/intermerlin)，[itsang](http://github.com/itsang)

次稿原本：[Vizv](https://github.com/vizv), [bestony](https://github.com/bestony)
