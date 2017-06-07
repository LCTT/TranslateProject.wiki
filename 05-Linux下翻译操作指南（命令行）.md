> 本篇主要介绍在命令行(linux 或者 Git Bash)下如何使用 **git** 。
 
**目录：（由于指南的篇幅过长，所以添加此目录，方便您理清思路）**
<ol>
  <li>GIT的安装与配置
    <ul>
      <li>a.安装Git</li>
      <li>b.配置用户名和邮箱</li>
    </ul>
  </li>
  <li>Fork TranslateProject项目
    <ul>
      <li>a.进行Fork</li>
      <li>b.Clone你自己的仓库到本地</li>
    </ul>
  </li>
  <li>获取LCTT的更新
    <ul>
      <li>a.为LCTT添加别名</li>
      <li>b.获取LCTT的更新与合并</li>
    </ul>
  </li>
  <li>在自己的仓库中进行翻译工作
    <ul>
      <li>a.对你想要翻译的文章进行标注，避免重复翻译
        <ul>
          <li>1)进入TranslateProject目录</li>
          <li>2)在你想翻译的文章开头进行署名</li>
          <li>3)提交更改并推送到自己的仓库</li>
          <li>4)发起Pull Request</li>
        </ul>
      </li>
      <li>b.对你的文章进行翻译吧</li>
      <li>c.翻译完成
        <ul>
          <li>1)将文章从source目录移动到translated目录</li>
          <li>2)提交更改并推送到自己的仓库</li>
          <li>3)发起Pull Request</li>          
        </ul>
      </li>
    </ul>
  </li>
  <li>一些问题的解决
    <ul>
      <li>重新clone</li>
      <li>重新fork</li>
    </ul>
  </li>
</ol>

## 1. GIT的安装与配置
### a. 安装Git
基于RHEL/Centos/Fedora的使用以下命令：

	$su root
	# yum -y install git
    注：Fedora 22及以上版本使用#dnf -y install git

基于Debian/Ubuntu的使用以下命令：

	$ sudo apt-get install git

基于Arch的使用以下命令：

	$ sudo pacman -S git

### b. 配置用户名和邮箱

	$ git config --global user.name "yourname"
	$ git config --global user.email "youremail"

> --global是全局配置

> 最好与github注册邮箱保持一致

## 2. Fork TranslateProject项目
> 为什么要fork？

> 作为一个项目贡献者，你是不可以直接修改LCTT/TranslateProject这个仓库中的内容的。所以你要fork这个项目，从而拥有一个自己的独立的仓库。

> 之后，你可以对自己的仓库进行修改、提交更新。然后在自己仓库的Github页面上提交PR，从而完成对项目的贡献。

> （其中的相关词汇，你会在后续介绍中，逐渐明白）

### a. 进行Fork

要PR推送，首先，我们需要去[LCTT项目][6]把仓库Fork到自己的仓库里。  

如下图所示，我们点击 **"Fork"** 按钮，如果一切顺利（当然这里一般不会出什么错），接下来fork成功后将跳转到fork过来的项目，这就完成了fork

![](https://github.com/LCTT/wiki-images/blob/master/TranslateProject/06/001.png?raw=true)

![](https://github.com/LCTT/wiki-images/blob/master/TranslateProject/06/002.png?raw=true)

### b. Clone你自己的仓库到本地
ssh clone url:

	$ git clone git@github.com:yourname/TranslateProject.git

> ssh 比 http模式更加安全和快速，但ssh需要配置SSH-key

> [生成和配置SSH-key][3]

http clone url：

	$ git clone https://github.com/yourname/TranslateProject.git

> 你所需要的url 来自 "fork完成后，你自己的TranslateProject项目页面",具体位置就是下面有标记的地方
> ![](https://github.com/LCTT/wiki-images/blob/master/TranslateProject/06/003.png?raw=true)

## 3. 获取LCTT的更新
> 建议在每次进行翻译之前，都重新获取LCTT的更新

因为世界是不会因为我们的无知而停下脚步的，所以在你进行上述操作的时候，LCTT/TranslateProject这个主项目可能进行了更新。
所以在开始翻译之前，我们最好获取LCTT的更新，使自己的电脑中仓库内容是和LCTT/TranslateProject同步的。

### a. 为LCTT添加别名

> 这一步需要进入TranslateProject目录
> Git Bash提示将会变色，linux命令行下没有变化

	$ cd TranslateProject/
	$ git remote add LCTT https://github.com/LCTT/TranslateProject.git  

> 上述命令的LCTT部分是别名，别名可以任意填写
> 之后可以用将这个分支fetch到本地，然后可以通过branch命令查看改动，有更新的话再合并。

	$ git fetch LCTT
	$ git branch -av

### b.获取LCTT的更新与合并###

	$ git pull LCTT master

> PS：克隆完后，所使用的url，系统会自动别名为origin，所以origin就是你的克隆url

## 4. 在自己的仓库中进行翻译工作

### a. 对你想要翻译的文章进行标注，避免重复翻译
> 1) 进入TranslateProject目录

	$ cd TranslateProject/ #不管是对版本库做什么操作一定要先进入版本库的目录

> 2) 在你想翻译的文章开头(一般是第一行)进行署名，说明此文章正在由你翻译，一般的格式是“【某某翻译中】”（或者使用英文"Your Github ID Translating")

> 3) 提交更改并推送到自己的仓库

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

> 默认情况下，PR操作是无法使用CLI工具进行的，我们要回到网页上继续操作。

> （但是，如果你非要使用CLI工具进行PR操作，请访问 [Github command line tools](http://nodegh.io/)（网站的访问和工具的下载都需要翻墙）

> 打开GitHub网页，选择我们已Fork的LCTT的项目。

> ![](https://github.com/LCTT/wiki-images/blob/master/TranslateProject/06/004.png?raw=true)

> 然后点击这个 **“New pull request”** 按钮，注意是绿色这个。

> ![](https://github.com/LCTT/wiki-images/blob/master/TranslateProject/06/005.png?raw=true)

下面的截图中，有个重点不能错，在截图中标记1的是不能错的，如果顺序不对，会导致LCTT收不到你PR，但是如果你之前的操作都是正确的，这里也会是正确的，若要修改，点击即可。  

> ![](https://github.com/LCTT/wiki-images/blob/master/TranslateProject/06/006.png?raw=true)

> 进入下面截图所示网页，会要求你写提交原因或理由，一般在标题中写**“某某翻译中”** 或 **“翻译完成”** 等可描述你所做更改的文字加上文章名字,最后点击 **“Creat pull request”** ，如果成功则会自动跳转到相应页面

> ![](https://github.com/LCTT/wiki-images/blob/master/TranslateProject/06/007.png?raw=true)

### b. 对你的文章进行翻译吧。（喂，还不快去翻译？）
### c. 翻译完成
> 1) 翻译完成需要将文章从source目录移动到translated目录（source目录中不要保留文章的英文原始档案）

	$ cd TranslateProject/
	$ mv source/filename translated/
	或
	$ cp source/filename translated/
	$ rm -fr source/filename
> 2) 提交更改并推送到自己的仓库

    $ cd TranslateProject/  
    $ git add -A  # 或 git add filename
    $ git commit -am "translated"
    $ git push origin master

> 3) 发起Pull Request（简称PR）

> PR的发起步骤，和之前的介绍是相同的。

## 5. 一些问题的解决:
当然如果出现一些暂时无法解决的问题（比如：push的时候要求先pull，然后又无法pull；等等），这个时候有两个简单的解决方案：  
<pre>
1.重新clone  
2.重新fork
</pre>  

重新clone，就是把 **本地的TranslateProject删除** ，然后再clone一次。但是不是每次重新clone都能解决问题。

所以就有了重新fork，步骤如下：

例如 ，你要删除已经fork过的TranslateProject，那么操作如下：  

到自己fork过的仓库里选择 **settting** ，然后选择 **Options** ==> **delete this repository** ，如图：

![](https://github.com/LCTT/wiki-images/blob/master/TranslateProject/06/008.png?raw=true)

![](https://github.com/LCTT/wiki-images/blob/master/TranslateProject/06/009.png?raw=true)

![](https://github.com/LCTT/wiki-images/blob/master/TranslateProject/06/010.png?raw=true)

到这里你之前fork的仓库就会被删除，现在再去[LCTT][6] 重新fork一下就好。

关于Git命令行工具使用的说明就到这里，感谢阅读！

之后我会整理一些git命令发上来，敬请期待！（这是Vito说的哦）

初稿：[Vito][2] 

修改：[Vic___][4] , [hongchuntang][5], [intermerlin][7]，[itsang](http://github.com/itsang)

[1]:https://github.com/LCTT/TranslateProject/wiki/05-Windows%E4%B8%8B%E7%9A%84Git%EF%BC%9AMsysgit%E6%93%8D%E4%BD%9C%E6%8C%87%E5%8D%97
[2]:http://vitoinworld.farbox.com/
[3]:https://help.github.com/articles/generating-ssh-keys
[4]:http://www.vicyu.net/
[5]:https://github.com/hongchuntang
[6]:https://github.com/LCTT/TranslateProject
[7]:https://github.com/intermerlin