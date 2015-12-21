**本篇由于图床问题，导致图片不能显示，请有能力的同学重新制图补完。**

> 这是全新的操作指南，更方便大家阅读  
> 本指南将使用Msysgit来教大家在图形界面下操作

<pre>
为了防止直接修改LCTT出现误操作导致的种种问题，现在改为pull request推送（以下及日常Q群中简称PR）
</pre>

###Fork

要PR推送，首先，我们需要去[LCTT项目][2]把仓库Fork到自己的仓库里。  

![](http://f.hiphotos.bdimg.com/album/s%3D1100%3Bq%3D90/sign=c30853f43887e9504617f76d20086832/d1160924ab18972ba10f5cfde4cd7b899e510acb.jpg)

如上图所示，我们点击 **"Fork"** 按钮，接下来会让你选择Fork到哪。

![](http://g.hiphotos.bdimg.com/album/s%3D1100%3Bq%3D90/sign=f8702231aeaf2eddd0f14de8bd203a98/79f0f736afc37931842cda1ee9c4b74543a91144.jpg)

在这里我们选择有自己名字的仓库，如果一切顺利（当然这里一般不会出什么错），会跳转到自己仓库页面，这就完成了Fork。

####重新Fork

当然如果出现一些暂时无法解决的问题（such as，push的时候要求先pull，然后又无法pull等等），这个时候有两个简单的解决方案：  
<pre>
1.重新clone  
2.重新fork
</pre>  

重新clone就不用多说了吧，无非就是把 **本地的TranslateProject删除** 然后再clone一份就好。但是不是每次重新clone都能解决问题，so，祭出大招，重新fork，步骤如下：

for example ，你要删除已经fork过的TranslateProject，那么操作如下：  
到自己fork过的仓库里选择 **settting** ，然后选择 **Options** ==> **delete this repository** ，如图：

![](http://d.hiphotos.bdimg.com/album/s%3D1600%3Bq%3D90/sign=5186912ce9c4b7453094b310ffcc2566/3801213fb80e7bec0f3414e42d2eb9389a506bcc.jpg)

![](http://a.hiphotos.bdimg.com/album/s%3D1600%3Bq%3D90/sign=dcab1598c9ef7609380b9d991eed98bd/faedab64034f78f027698bf67b310a55b3191c50.jpg)


![](http://d.hiphotos.bdimg.com/album/s%3D1600%3Bq%3D90/sign=81691eb2eb50352ab561210e6373c083/0824ab18972bd4078e60c2f879899e510fb3090b.jpg)

到这里你之前fork的仓库就会被删除，现在再去[LCTT][2] 重新fork一下就好。

-----
接下来是在的你的本地与Msysgit有关的操作，首先[点这里下载Msysgit][1]，如果下载链接被墙打不开，可以到QQ群共享中下载，目前（2015年1月）的最新版本为“Git-1.9.5-preview20141217.exe”。下载完后就是安装，安装过程很简单，这里略去。
<pre>
Msysgit是Git版本控制系统在Windows下的版本，在linux下也有个相同的工具，git gui。  
为什么使用Msysgit而不是官方的Git：  
1. 安装程序只有15M，下载速度快（比起官方的30M+要快很多）
2. 有图形和命令行两种方式供你选择
3. 简单易使用
</pre>

###克隆仓库

安装完成后，在开始菜单里打开 **Git GUI** ，你将会看到如图所示的界面：

![](http://g.hiphotos.bdimg.com/album/s%3D1100%3Bq%3D90/sign=2b628e37e7dde711e3d247f797dff56a/3812b31bb051f81978183d78d8b44aed2e73e7c7.jpg)

这里选择 **克隆已有版本库** 。单击后会出现如图所示的界面：
  
![](http://e.hiphotos.bdimg.com/album/s%3D1100%3Bq%3D90/sign=fecefed1552c11dfdad1bb22531759a1/9d82d158ccbf6c811c1d15dabe3eb13533fa40dd.jpg)

在这里我们需要把刚才克隆好的仓库地址填入 **source location** ，然后在 **target directory** 里填入本地存放路径。

在下图红圈处复制你的仓库地址。

![](http://a.hiphotos.bdimg.com/album/s%3D1100%3Bq%3D90/sign=3b5a6cc260d9f2d3241120ee99dcb162/d009b3de9c82d1588c110a92820a19d8bc3e4205.jpg)

* 注意1 - 再次提醒！上图中复制仓库地址时，**要复制自己刚刚fork的仓库地址**，很多人这里不注意会复制了LCTT的地址,导致下面的步骤进行不下去。这里建议再次确认下复制出来的地址是否是`https://github.com/你的ID/TranslateProject.git`，重点是**你的ID**。
* 注意2 - **本地存放路径里一定不要填入已存在的目录**，否则会报错,你可以这么写 `C:/User/Administrator/TranslateProject` ,TranslateProject前面可以是你喜欢的任意位置，不过建议存放在这里。

如果确认以上没有任何问题，点击克隆按钮，稍等片刻，克隆完成后，你就可以看到如下图所示的界面：  

![](http://g.hiphotos.bdimg.com/album/s%3D1100%3Bq%3D90/sign=6efd79c4a5efce1bee2bcccb9f61c8af/8718367adab44aedd06184d6b11c8701a18bfbd1.jpg)

###为LCTT仓库添加别名

打开Git GUI，点击 **“远端（remote）”** --> **“Add”** 。  

![](http://g.hiphotos.bdimg.com/album/s%3D1100%3Bq%3D90/sign=55b8e921cdfc1e17f9bf88307aa0cd72/55e736d12f2eb9388d4124c5d7628535e5dd6fdc.jpg)

点击后会打开如下界面，在里面填写你为LCTT仓库取的别名和LCTT仓库地址,其他的保持默认不变，然后点击 **Add** 。

![](http://g.hiphotos.bdimg.com/album/s%3D1100%3Bq%3D90/sign=769c9c31adc3793179688228dbf48c34/a2cc7cd98d1001e9376d4a38ba0e7bec54e797b7.jpg)

如果成功，将看到以下提示。

![](http://c.hiphotos.bdimg.com/album/s%3D1100%3Bq%3D90/sign=2d9a8223ba99a9013f355f372da5310a/35a85edf8db1cb137bfe6224df54564e92584b75.jpg)

<pre>
这一步骤，实际就是添加了LCTT的源，方便以后每次开始翻译或者提交你的改动前，随时同步LCTT的改动到你的本地。
</pre>
-----

至此，以上所有步骤，都是开始翻译前的准备工作，仅需做一次，下面的东西，就是你需要持久坚持的伟大工作了。

-----

现在，你可以开始在本地的sources目录里挑选你喜欢的文章进行申领或是开始正式翻译，翻译使用什么编辑器，在最底部有建议。

这里有两点提醒大家必须注意：  
* **翻译开始前，必须先进行申领**，即，在文章的标题上方署名，并完成本教程，以示正在翻译，避免其他人重复选择翻译，如何申领，请参照[wiki 03 翻译流程](https://github.com/LCTT/TranslateProject/wiki/03-%E7%BF%BB%E8%AF%91%E6%B5%81%E7%A8%8B)的第2、3步。
* 如果是正式翻译，**翻译完成后要把文章从sources目录移动到translated目录**

------

###提交

无论是申领或是翻译完成，当你完成修改后，如果打算提交，现在可以点击界面上的 **重新扫描** 。

使用 **Git GUI** 的重新扫描就能看到如下效果：

![](http://a.hiphotos.bdimg.com/album/s%3D1100%3Bq%3D90/sign=1cd9216236a85edffe8cfa2279643252/b999a9014c086e06bd7d777900087bf40ad1cb2f.jpg)

> 这在你修改文章或移动文章后都会出现

我们做的改动已经被识别出来了，接下来点击 **缓存改动** ，如图：  

![](http://f.hiphotos.bdimg.com/album/s%3D1100%3Bq%3D90/sign=1d9de334adc3793179688228dbf48c34/a2cc7cd98d1001e95c6c353dba0e7bec54e797ab.jpg)

这时候就要提交了，在提交描述中：
如果是申领可以写`翻译中 by某某某`；
如果是正式翻译完成，就可以写`翻译完成 by某某某`或者其他能表示你已经翻译完成的文字描述即可。  

点击 **提交** 后就能完成提交，如图：

![](http://g.hiphotos.bdimg.com/album/s%3D1600%3Bq%3D90/sign=3783d0c9a344ad342abf8381e0923785/ac4bd11373f08202fc0fe31b49fbfbedab641b70.jpg)

###上传到自己的仓库

点击Git GUI主界面里的 **“上传”** 。

![](http://a.hiphotos.bdimg.com/album/s%3D1100%3Bq%3D90/sign=2078bc07b8a1cd1101b676218922f38d/f31fbe096b63f624b3c461348544ebf81a4ca368.jpg)

然后在弹出的窗口里输入你的GitHub的用户名和密码。

![](http://a.hiphotos.bdimg.com/album/s%3D1100%3Bq%3D90/sign=355b2f33950a304e5622a4fbe1f89cf7/54fbb2fb43166d22870e4ea3442309f79052d288.jpg)  
![](http://a.hiphotos.bdimg.com/album/s%3D1100%3Bq%3D90/sign=096ed4a6cf11728b342d8823f8ccf8bf/bf096b63f6246b60d45de943e9f81a4c510fa2b2.jpg)

如果操作成功，会看到以下提示。

![](http://b.hiphotos.bdimg.com/album/s%3D1100%3Bq%3D90/sign=82cdf0560db30f24319ae802f8a5ea32/b17eca8065380cd76867f9daa344ad3459828188.jpg)

这样，你的本地修改就同步到GitHub服务器上你自己的仓库里了。

###获取LCTT的更新与合并

第一次添加别名后会自动获取，以后再次获取时的操作步骤如下：

<pre>
点击”远端(remote)“ --> 选择“从...获取(fetch)” --> 选择“LCTT”
</pre>

现在需要将Fetch后的合并到自己master。

点击 **合并（merge）** --> **“本地合并”** 。  

![](http://d.hiphotos.bdimg.com/album/s%3D1100%3Bq%3D90/sign=760939fcb0fb43161e1f7e7b10947d52/314e251f95cad1c8ece2a5107d3e6709c93d51af.jpg)

在下面的界面里的 **“版本表达式”** 里输入 **“LCTT/master”** ，点击 **“合并（merge）”** 。

![](http://h.hiphotos.bdimg.com/album/s%3D1100%3Bq%3D90/sign=be60edcc3bdbb6fd215be12739149069/d439b6003af33a8706ea592dc45c10385343b506.jpg)

成功后可以看到如下提示。

![](http://f.hiphotos.bdimg.com/album/s%3D1100%3Bq%3D90/sign=7e2124530b23dd542573a369e13988af/0b7b02087bf40ad1d7eb9fd4552c11dfa9eccefe.jpg)

合并成功后，依然要上传到自己的仓库，所以，这里操作和之前的操作一样，就不再赘述了。

###Pull Request

在之前，我们可以直接向LCTT提交翻译后的文章，但是现在已经没有权限了，只有将翻译后的文章先提交的自己的仓库里，然后再PR。

PR在GUI工具里是无法进行的，我们要回到网页上继续操作。

打开[GitHub][4]网站，点击自己的用户名。

![](http://c.hiphotos.bdimg.com/album/s%3D1100%3Bq%3D90/sign=7e9101011f950a7b71354ac53ae159a8/48540923dd54564ea0c1be0eb1de9c82d1584f64.jpg)

选择我们已Fork的LCTT的项目。

![](http://d.hiphotos.bdimg.com/album/s%3D1100%3Bq%3D90/sign=b2865615b11bb0518b24b729064ae1c5/e61190ef76c6a7efd5eaf211fffaaf51f3de663c.jpg)

然后点击这个 **“Compare&review”** 按钮，注意是绿色这个。

![](http://f.hiphotos.bdimg.com/album/s%3D1100%3Bq%3D90/sign=0d9c06c1a5efce1bee2bcccb9f61c8af/8718367adab44aedb300fbd3b11c8701a18bfbbf.jpg)

下面的截图中，有个重点不能错。

![](http://h.hiphotos.bdimg.com/album/s%3D1100%3Bq%3D90/sign=a633cc39b33533faf1b6972f98e3c66e/908fa0ec08fa513d997c29e93f6d55fbb2fbd937.jpg)

在截图中标记1的是不能错的，如果顺序不对，会导致LCTT收不到你PR，但是如果你之前的操作都是正确的，这里也会是正确的，若要修改，在这一行后面有个 **“Edit”** 按钮，点击进去即可。  

点击截图中的标记2，会要求你写提交原因或理由，一般在标题中写 **“翻译完成”** 或能描述这篇文章是你翻译完成的即可,最后点击 **“Send pull request”** 。

![](http://e.hiphotos.bdimg.com/album/s%3D1100%3Bq%3D90/sign=279e8af5b0119313c343fbb1550837a6/7a899e510fb30f24367aa834ca95d143ad4b0320.jpg)

如果想要查看是否成功PR，进入LCTT项目，点击侧边栏的 **“Pull Request”** ，点击进去后就能看到。

![](http://g.hiphotos.bdimg.com/album/s%3D1100%3Bq%3D90/sign=c974e388a2ec08fa220017a669de061c/32fa828ba61ea8d3c3683333950a304e251f58ba.jpg)  
![](http://h.hiphotos.bdimg.com/album/s%3D1100%3Bq%3D90/sign=64b0db703b12b31bc36cc928b6280d0b/e4dde71190ef76c6b0d2bc1c9f16fdfaaf516780.jpg)

教程到这里就结束了，如果大家有异议可以在群里讨论。

若发现文章中的错误或需要增添的内容，请在群里告知，以便修改。

md编辑器推荐：

Linux：vim，[mdcharm][4]，[Haroopad][5]，[Retext][6]，[Uberwriter][7]，[Sublimetext][8]  
Windows：[Markdownpad2][9]，[mdcharm][4]，[Sublimetext][8]，[Node-webkit][10]，[Haroopad][5]  
在线编辑器：[joncom][11]，[作业部落旗下Cmd - 在线 Markdown 编辑阅读器][12]，[Dillinger][13]，[爱写字的打印机][14]，[StackEdit][15]，[markable][16]

初稿：[Vito][3]
修改：[tinyeyeser][] , [coolpigs][] , [hongchuntang][]

[tinyeyeser]:https://github.com/tinyeyeser
[coolpigs]:https://github.com/coolpigs
[hongchuntang]:https://github.com/hongchuntang
[1]:https://github.com/msysgit/msysgit/releases/download/Git-1.9.5-preview20141217/Git-1.9.5-preview20141217.exe
[2]:https://github.com/LCTT/TranslateProject
[3]:http://vitoinworld.farbox.com/
[4]:http://www.mdcharm.com/
[5]:http://pad.haroopress.com/user.html
[6]:http://sourceforge.net/p/retext/home/ReText/
[7]:http://uberwriter.wolfvollprecht.de/
[8]:http://www.sublimetext.com/2
[9]:http://www.markdownpad.com/
[10]:http://cnodejs.org/topic/523a676d101e574521da7d14
[11]:http://joncom.be/experiments/markdown-editor/edit/
[12]:http://www.zybuluo.com/mdeditor
[13]:http://dillinger.io/
[14]:http://www.yushufang.me/writer/typewriter/
[15]:http://benweet.github.io/stackedit/
[16]:http://markable.in/editor/