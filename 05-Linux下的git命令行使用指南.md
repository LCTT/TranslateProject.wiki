命令行模式相对就会简单一些只要熟记那些命令就可以了。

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