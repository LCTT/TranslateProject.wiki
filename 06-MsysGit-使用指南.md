<pre>
Msysgit是Git版本控制系统在Windows下的版本.  
为什么使用Msysgit而不是官方的Git：  
1. 安装程序只有15M，下载速度快（比起官方的30M+要快很多）
2. 有图形和命令行两种方式供你选择
3. 简单易使用
</pre>

>本文将分为两个部分教你使用Git上传翻译完成的文章。

首先，我们要去网上去搜Msysgit的最新版，或者[点击这里](https://code.google.com/p/msysgit/downloads/detail?name=Git-1.8.4-preview20130916.exe)下载。本文用的是1.8.4版本。

安装过程略，这不是本文的重点。

###图形模式

安装完成后，在开始菜单里打开 **Git GUI** ，你将会看到如图所示的界面：

![](http://g.hiphotos.bdimg.com/album/s%3D1100%3Bq%3D90/sign=2b628e37e7dde711e3d247f797dff56a/3812b31bb051f81978183d78d8b44aed2e73e7c7.jpg)

因为我们要使用LCTT的Git仓库，所以，这里选择 **克隆已有版本库** 。单击后会出现如图所示的界面：
  
![](http://e.hiphotos.bdimg.com/album/s%3D1100%3Bq%3D90/sign=fecefed1552c11dfdad1bb22531759a1/9d82d158ccbf6c811c1d15dabe3eb13533fa40dd.jpg)

在这里我们需要把LCTT的仓库地址填入 **source location** ，然后在 **target directory** 里填入本地存放路径。

<pre>
LCTT Git仓库地址：https://github.com/LCTT/TranslateProject.git
</pre>

* 注意 - 本地存放路径里一定不要填入已存在的目录，否则会报错,如图：

![](http://e.hiphotos.bdimg.com/album/s%3D1100%3Bq%3D90/sign=1cbf281d97cad1c8d4bbf8264f0e5c78/6c224f4a20a4462325069d509a22720e0cf3d737.jpg)

你可以这么写：

![](http://b.hiphotos.bdimg.com/album/s%3D1100%3Bq%3D90/sign=4e6a690bcb3d70cf48faae0cc8ecea71/9922720e0cf3d7ca4a9f0444f01fbe096b63a992.jpg)

如果以上没有任何问题后，你就可以看到如图所示的界面：  

![](http://g.hiphotos.bdimg.com/album/s%3D1100%3Bq%3D90/sign=6efd79c4a5efce1bee2bcccb9f61c8af/8718367adab44aedd06184d6b11c8701a18bfbd1.jpg)

> 到此只剩下上传了，笔者第一次用的时候出了不少问题，各位也要注意，尽量避免出错。

根据LCTT的WIKI知道，翻译完成的需要移动到translate目录下等待校对，那么，接下来看看是怎么做的。

当你移动后，记得点击界面上的**重新扫描**。

假设我们现在要翻译`A Visual History Of The Last 20 Years Of Open Source Code`，那么，就需要我们去移动文章，再用 **Git GUI** 上传。

当我们移动文章后，使用 **Git GUI** 的重新扫描就能看到如下效果：

![](http://a.hiphotos.bdimg.com/album/s%3D1100%3Bq%3D90/sign=1cd9216236a85edffe8cfa2279643252/b999a9014c086e06bd7d777900087bf40ad1cb2f.jpg)

我们做的改动已经被识别出来了，接下来点击 **缓存改动** ，如图：  

![](http://f.hiphotos.bdimg.com/album/s%3D1100%3Bq%3D90/sign=1d9de334adc3793179688228dbf48c34/a2cc7cd98d1001e95c6c353dba0e7bec54e797ab.jpg)

这时候就要提交了，在提交描述中可以写`翻译完成`或者其他能表示你已经翻译完成的文字描述即可。

提交后，接着点击 **上传** ：

![](http://c.hiphotos.bdimg.com/album/s%3D1100%3Bq%3D90/sign=5552720bcb3d70cf48faae0cc8ecea71/9922720e0cf3d7ca51a71f44f01fbe096b63a9aa.jpg)

里面的设置保持默认就好，点击 **上传** ，在上传过程中会要求你输入Github的用户名和密码，按提示操作即可完成上传，可以在网页上看到操作是否成功。

###命令行模式

命令行模式相对就会简单一些只要熟记那些命令就可以了。  

从桌面或开始菜单打开 **Git Bash** ，Git Bash是模拟linux终端的软件，熟悉命令的可以用这个操作Git。

以下是用windows下的git shell操作的。

####下载git仓库：

> $ git clone https://github.com/LCTT/TranslateProject.git

####设置你自己的username和email，因为github每次commit都会记录它们：

> $ git config --global user.name "your name"  
> $ git config --global user.email "your_email@youremail.com"

####移动文章到translate目录：

> $ mv source/A\ Visual\ History\ Of\ The\ Last\ 20\ Years\ Of\ Open\ Source\ Code.md translate/

文件名中如果有空格等字符，应该加“  \ ”进行转义。

按照翻译组的WIKI要求，将翻译过的文章移动到translated目录，是为了防止source目录因文章过多而变的混乱。 

当然，你也可以手动移动或复制。

####提交和上传  

首先需要到translate目录里add一下文章  

> $ cd translate\  
> $ git add "A Visual History Of The Last 20 Years Of Open Source Code.md"  

然后commit  

> $ git commit -m "translated"  

_注意："translated" 可以替换为其他文字描述来表示你已经翻译完成_

上传到GitHub  

> $ git push origin master  

此命令会将本地仓库推送到远程服务器  

如果产生了如下错误：  


	To git@github.com:lzjun/test.git  
	! [rejected] master -> master (non-fast-forward)  
	error: failed to push some refs to 'git@github.com:lzjun/test.git'  
	To prevent you from losing history, non-fast-forward updates were rejected  
	Merge the remote changes (e.g. 'git pull') before pushing again. See the  
	'Note about fast-forwards' section of 'git push --help' for details.  </
	
可以先同步一下代码：  

> $ git pull  

至此，教程结束！

初稿：[Vito][]   

欢迎各位一起完善本篇指南，帮助更多人来学习和使用git。  

[Vito]:http://vitoinworld.farbox.com/
