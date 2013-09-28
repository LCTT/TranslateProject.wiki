<pre>
由于防止在LCTT出现误操作导致的种种问题，现在改为pull request（以下简称PR）提交
</pre>

Fork和PR是GitHub上的经典用法，应该去了解和掌握。

这篇教程主要教大家如何用GUI工具来完成这些操作（这是对于初学者和不喜欢命令行的），也欢迎各位高手指正和改进，让更多的人更容易完成操作。

##Fork  

首先，我们去[LCTT项目][1]把仓库Fork到自己的仓库里。  

![](http://f.hiphotos.bdimg.com/album/s%3D1100%3Bq%3D90/sign=c30853f43887e9504617f76d20086832/d1160924ab18972ba10f5cfde4cd7b899e510acb.jpg)

如上图所示，我们点击 **"Fork"** 按钮，接下来会让你选择Fork到哪。

![](http://g.hiphotos.bdimg.com/album/s%3D1100%3Bq%3D90/sign=f8702231aeaf2eddd0f14de8bd203a98/79f0f736afc37931842cda1ee9c4b74543a91144.jpg)

在这里我们选择下方有自己名字的仓库，如果一切顺利（当然这里一般不会出什么错），会跳转到自己仓库页面，这就完成了Fork。

LCTT更新后，我们改如何同步？  
我们会用到wiki里提到过的Msysgit工具，不知道在哪下载或怎么使用的[看这里][2]。  

###为LCTT仓库添加别名

打开Git GUI，点击 **“远端（remote）”** --> **“Add”** 。  

![](http://g.hiphotos.bdimg.com/album/s%3D1100%3Bq%3D90/sign=55b8e921cdfc1e17f9bf88307aa0cd72/55e736d12f2eb9388d4124c5d7628535e5dd6fdc.jpg)

点击后会打开如下界面，在里面填写你为LCTT仓库取的别名和LCTT仓库地址,其他的保持默认不变，然后点击 **Add** 。

![](http://g.hiphotos.bdimg.com/album/s%3D1100%3Bq%3D90/sign=769c9c31adc3793179688228dbf48c34/a2cc7cd98d1001e9376d4a38ba0e7bec54e797b7.jpg)

如果成功，将看到以下提示。

![](http://c.hiphotos.bdimg.com/album/s%3D1100%3Bq%3D90/sign=2d9a8223ba99a9013f355f372da5310a/35a85edf8db1cb137bfe6224df54564e92584b75.jpg)

###将LCTT与本地master合并

因为我们保持的是默认设置，所以当我们点击Add后，会自动Fetch获取LCTT最新版到本地，现在需要将Fetch后的合并到自己master。

点击 **合并（merge）** --> **“本地合并”** 。  

![](http://d.hiphotos.bdimg.com/album/s%3D1100%3Bq%3D90/sign=760939fcb0fb43161e1f7e7b10947d52/314e251f95cad1c8ece2a5107d3e6709c93d51af.jpg)

在下面的界面里的 **“版本表达式”** 里输入 **“LCTT/master”** ，点击 **“合并（merge）”** 。

![](http://h.hiphotos.bdimg.com/album/s%3D1100%3Bq%3D90/sign=be60edcc3bdbb6fd215be12739149069/d439b6003af33a8706ea592dc45c10385343b506.jpg)

成功后可以看到如下提示。

![](http://f.hiphotos.bdimg.com/album/s%3D1100%3Bq%3D90/sign=7e2124530b23dd542573a369e13988af/0b7b02087bf40ad1d7eb9fd4552c11dfa9eccefe.jpg)

###上传到自己的Fork

接下来要做的就是把我们合并后的上传到自己的仓库里，这里的操作就跟上传翻译后的文章类似，点击Git GUI主界面里的 **“上传”** 。

![](http://a.hiphotos.bdimg.com/album/s%3D1100%3Bq%3D90/sign=2078bc07b8a1cd1101b676218922f38d/f31fbe096b63f624b3c461348544ebf81a4ca368.jpg)

在点击后出现的界面里保持默认设置不变再次点击 **“上传”** 。

![](http://c.hiphotos.bdimg.com/album/s%3D1100%3Bq%3D90/sign=861433d88fb1cb133a693812ed646d3f/4d086e061d950a7bb0b416f308d162d9f2d3c900.jpg)

然后在弹出的窗口里输入你的GitHub的用户名和密码。

![](http://a.hiphotos.bdimg.com/album/s%3D1100%3Bq%3D90/sign=355b2f33950a304e5622a4fbe1f89cf7/54fbb2fb43166d22870e4ea3442309f79052d288.jpg)  
![](http://a.hiphotos.bdimg.com/album/s%3D1100%3Bq%3D90/sign=096ed4a6cf11728b342d8823f8ccf8bf/bf096b63f6246b60d45de943e9f81a4c510fa2b2.jpg)

如果操作成功，还是会看到以下提示，尤其是熟悉的绿色。

![](http://b.hiphotos.bdimg.com/album/s%3D1100%3Bq%3D90/sign=82cdf0560db30f24319ae802f8a5ea32/b17eca8065380cd76867f9daa344ad3459828188.jpg)

你可以到网页里查看是否已经和LCTT同步。

现在你应该已经知道怎么去保持与LCTT的同步，那么再来看看如何PR。

##Pull Request

在之前，我们可以直接向LCTT提交翻译后的文章，但是现在已经没有权限了，只有将翻译后的文章先提交的自己的仓库里，然后再PR。

提交翻译后的文章与之前一样，只是这次我们提交的地方变了，我就不再赘述了，如果不会请详细阅读wiki里的[MsysGit 使用指南][3]。  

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


教程到这里就结束了，欢迎各位的指正和改进。

初稿：[Vito][]


[1]:https://github.com/LCTT/TranslateProject  
[2]:https://github.com/LCTT/TranslateProject/wiki/06-MsysGit-%E4%BD%BF%E7%94%A8%E6%8C%87%E5%8D%97  
[3]:https://github.com/LCTT/TranslateProject/wiki/06-MsysGit-%E4%BD%BF%E7%94%A8%E6%8C%87%E5%8D%97  
[4]:https://github.com/  
[Vito]:http://vitoinworld.farbox.com/