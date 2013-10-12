本篇主要介绍在命令行下如何使用 **git** ，所以， **fork** 和 **pull request** 还不会的同学请参考[07 如何使用Fork Pull Request同步LCTT的更新和翻译后的提交][1]。

**安装git**

基于RHEL的使用以下命令：

	$ yum -y install git

基于Debian的使用以下命令：

	$ sudo apt-get install git

**配置用户名和邮箱**

	$ git config --gobal user.name "yourname"
	$ git config --global user.email "youremail"

> --global是全局配置

**clone仓库到本地**

	$ git clone https://github.com/yourname/TranslateProject.git

**为LCTT添加别名**

> 这一步需要进入TranslateProject目录

	$ cd TranslateProject/
	$ git remote add LCTT https://github.com/LCTT/TranslateProject.git  

> LCTT是别名，别名可以任意

**获取LCTT的更新与合并**

	$ git fetch LCTT
	$ git merge LCTT/master
    或
    $ git pull LCTT master

> 这两种方式是等价的

**上传到自己的仓库**

	$ git push origin master

> 输完这条命令后会提示你输入用户名和密码，只要输入相应的用户名和密码即可

###修改文章后的操作

修改文章有两种操作，一是标注，为了避免别人重复翻译；二是翻译完成

**标注**

可以在文章开头署名以示文章正在由你翻译，之后需要提交到仓库

> 进入source目录

	$ cd TranslateProject/sources/

> 添加要提交的或已改变的文章


	$ git add filename 

> 提交

	$ git commit -m "translating"  #"translating"可以是其他表示你正在翻译的说明，如"翻译中"
	$ git push origin master

**翻译完成**

> 翻译完成需要将文章从source目录移动到translated目录

	$ cd TranslateProject/
	$ mv sources/filename translated/
	或
	$ cp source/filename translated/
	$ rm -fr sources/filename

这里有两种提交方式可选

> 分别提交

	$ cd TranslateProject/sources/
	$ git add filename   #使用tab补全即可
	$ git commit -m "delete"
	$ git push origin master
	$ cd TranslateProject/translated/
	$ git add filename
	$ git commit -m "translated"
	$ git push origin master

> 合并提交  

	$ cd TranslateProject/
	$ git add -A  #add -A 表示添加所有已改变的
	$ git commit -m "translated"
	$ git push origin master

到此命令行的操作结束，接下来去网页上pull request吧！

欢迎收看！

后期我会整理一些git命令发上来，敬请期待！

初稿：[Vito][2]

[1]:https://github.com/LCTT/TranslateProject/wiki/07-%E5%A6%82%E4%BD%95%E4%BD%BF%E7%94%A8Fork---Pull-Request%E5%90%8C%E6%AD%A5LCTT%E7%9A%84%E6%9B%B4%E6%96%B0%E5%92%8C%E7%BF%BB%E8%AF%91%E5%90%8E%E7%9A%84%E6%8F%90%E4%BA%A4
[2]:http://vitoinworld.farbox.com/