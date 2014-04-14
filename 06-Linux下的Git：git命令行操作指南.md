本篇主要介绍在命令行(linux 或者 Git Bash)下如何使用 **git** 。
所以， **fork** 和 **pull request** 还不会以及使用**windows**的同学请参考[Msysgit操作指南][1]。

##1. GIT的安装与配置
###a. 安装Git
基于RHEL/Centos/Fedora的使用以下命令：

	$su root
	# yum -y install git

基于Debian/Ubuntu的使用以下命令：

	$ sudo apt-get install git

基于Arch的使用以下命令：

	$ sudo pacman -S git

###b. 配置用户名和邮箱

	$ git config --global user.name "yourname"
	$ git config --global user.email "youremail"

> --global是全局配置

> 最好与github注册邮箱保持一致

##2. Fork TranslateProject项目，从而创建自己的项目仓库
###a. 在 LCTT/TranslateProject的项目主页 fork主项目

[LCTT/TranslateProject的项目主页][6]
 
>作为一个项目贡献者，你是不可以直接修改LCTT/TranslateProject这个仓库中的内容的。所以你要fork这个项目，从而拥有一个自己的独立的仓库。

>之后，你可以对自己的仓库进行修改、提交更新。然后在自己仓库的Github页面上提交PR，从而完成对项目的贡献。

###b. clone你自己的仓库到本地

http clone url：

	$ git clone https://github.com/yourname/TranslateProject.git

ssh clone url:

	$ git clone git@github.com:yourname/TranslateProject.git


> ssh 比 http模式更加安全和快速，但ssh需要配置SSH-key

>	[生成和配置SSH-key][3]

> 你所需要的url 来自 "fork完成后，你自己的TranslateProject项目页面",具体位置就是下面有标记的地方
> ![](http://a.hiphotos.bdimg.com/album/s%3D1100%3Bq%3D90/sign=3b5a6cc260d9f2d3241120ee99dcb162/d009b3de9c82d1588c110a92820a19d8bc3e4205.jpg)

##3. 获取LCTT的更新

因为世界是不会因为我们的无知而停下脚步的，所以在你进行上述操作的时候，LCTT/TranslateProject这个主项目可能进行了更新。
所以在开始翻译之前，我们最好获取LCTT的更新，使自己的电脑中仓库内容是和LCTT/TranslateProject同步的。

###a. 为LCTT添加别名

> 这一步需要进入TranslateProject目录
> Git Bash提示将会变色，linux命令行下没有变化

	$ cd TranslateProject/
	$ git remote add LCTT https://github.com/LCTT/TranslateProject.git  

> 上述命令的LCTT部分是别名，别名可以任意填写
> 之后可以用将这个分支fetch到本地，然后可以通过branch命令查看改动，有更新的话再合并。

	$ git fetch LCTT
	$ git branch -av

###b.获取LCTT的更新与合并###

	$ git pull LCTT master

> PS：克隆完后，所使用的url，系统会自动别名为origin，所以origin就是你的克隆url

##4. 在自己的仓库中进行翻译工作**

###a. 对你想要翻译的文章进行标注，避免重复翻译
> 1) 进入TranslateProject目录

	$ cd TranslateProject/ #不管是对版本库做什么操作一定要先进入版本库的目录

> 2) 在你想翻译的文章开头进行署名，说明此文章正在由你翻译，一般的格式是“【某某翻译中】”（或者使用英文"Your Github ID Translating")

> 3) 提交更改(commit)

	$ git commit -am "YourGithubID translating"  #""内可以是任何可以说明你正在翻译此篇文章的内容，如"某某翻译中"
	$ git push origin master
	或
	$ git add filename #注意：一定要进入TranslateProject目录后再做此操作
	$ git commit -m "YourGithubID translating"  #""内可以是任何可以说明你正在翻译此篇文章的内容，如"某某翻译中"
	$ git push origin master  

> 建议选择第二个方式提交（为什么呢？因为这样可以明确的指定文件，不会造成提交其他无关文件的困扰）

> 注：在使用add添加文件到索引中时，如果文件名有空格，那么，有三种方式供你选择：  
- 1.使用TAB键补全
- 2.给文件名加上引号，如："a b c.md"
- 3.使用转义符号"\"来转义如空格之类的字符，如：a\ b\ c.md

> 4) 发起Pull Request（简称PR）

###b. 对你的文章进行翻译吧。（喂，还不快去翻译？）
###c. 翻译完成
> 1) 翻译完成需要将文章从source目录移动到translated目录（source目录中不要保留文章的英文原始档案）

	$ cd TranslateProject/
	$ mv source/filename translated/
	或
	$ cp source/filename translated/
	$ rm -fr source/filename
> 2) 推送到自己的仓库

    $ cd TranslateProject/
    $ git commit -am "translated"
    $ git push origin master

> 3) 发起Pull Request（简称PR）

**8.上传到自己的仓库**

	$ git push origin master

> 输完这条命令后会提示你输入用户名和密码，只要输入相应的用户名和密码即可



感谢阅读！

之后我会整理一些git命令发上来，敬请期待！（这是Vito说的哦）

初稿：[Vito][2] 
修改：[Vic___][4] , [hongchuntang][5]

[1]:https://github.com/LCTT/TranslateProject/wiki/05-Windows%E4%B8%8B%E7%9A%84Git%EF%BC%9AMsysgit%E6%93%8D%E4%BD%9C%E6%8C%87%E5%8D%97
[2]:http://vitoinworld.farbox.com/
[3]:https://help.github.com/articles/generating-ssh-keys
[4]:http://www.vicyu.net/
[5]:https://github.com/hongchuntang
[6]:https://github.com/LCTT/TranslateProject