# <img src="https://raw.githubusercontent.com/wiki/LCTT/TranslateProject/resources/lctt_logo.gif" alt="LCTT Logo" height="32" width="32"><strong> 实战篇：LCTT 操作指南</strong>

### 第零步：准备和注意
在按照操作指南进行翻译之前，你需要：
* 有一定的英语基础
* 申请一个 GitHub 账号
* 一个 Debian 分支的 Linux 发行版（如 Deepin，Ubuntu, 或者Debian）
* 一个文本编辑器（尽量带 markdown 语法高亮）

注意：
* 命令实例中的`$ `为提示符，不用输入


### 第一步：安装和配置 git

安装 git 执行：
```bash
$ sudo update; sudo apt-get install git -y
```
输入密码后 git 将被安装至系统。

配置 git 执行：
```bash
$ git config --global user.name "NAME"
$ git config --global user.email "EMAIL"
```
`NAME` 为你的名字，建议英文
`EMAIL` 为你的 GitHub 注册邮箱


### 第二步：配置 SSH 密钥

生成 SSH 密钥对执行：
```bash
$ ssh-keygen -t rsa -N "" -f ~/.ssh/id_rsa
```
输出样例：
```
Generating public/private rsa key pair.
Created directory '/home/viz/.ssh'.
Your identification has been saved in /home/viz/.ssh/id_rsa.
Your public key has been saved in /home/viz/.ssh/id_rsa.pub.
The key fingerprint is:
9a:d4:c2:ac:2d:85:a3:22:2c:e4:a3:cd:33:26:25:85 viz@ThinkViz
The key's randomart image is:
+--[ RSA 2048]----+
|                 |
|           . .   |
|      .   . o .  |
|       + o o .   |
|   .    S +   .  |
|  o E. o o . .   |
| . .... + o .    |
|  . o.o. + o     |
|   o ...  +      |
+-----------------+
```

密钥生成后导出公钥执行：
```bash
$ cat ~/.ssh/id_rsa.pub
```
输出样例：
```
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQC4f6srXVUddtjZdZ9sXzsQWvuJDNvKCplnSYS6lJjkJrttYbspGB5VTBOZd4nQEOlhlpn6SjJVxZcwCZcBHIk6pHoXQMobE9FXPpPR37KouoT9upEI7/ce/KV4VQQr0t/iipkNVDeKJUaZjvKknHWl+YqL7QLZVwYjsD2ScmIdhkQdO6X2/OmQT6VMHdbBtDSJjNg9TBFUWfFr1vNx2K+CLKfUsq3xd496UreSFmBsALR5I9sC7XiphxJO0AhCSm4vImfxTKWAsloKaS6Nf/fmDilGe5B98b9tYMu2wgitCmWKbLrsk7WdMf8ge+NNoyHMaj1JGnTr+lZqwIILa8KZ viz@Think-Viz
```

将输出的公钥复制下来，接下来登陆GitHub界面，按下图步骤操作：
[![图2-1：公钥添加操作](https://raw.githubusercontent.com/wiki/LCTT/TranslateProject/resources/lctt-handbook-2-1.png)](https://raw.githubusercontent.com/wiki/LCTT/TranslateProject/resources/lctt-handbook-2-1.png)

完成后，公钥将被导入，如图：
[![图2-2：公钥添加完成](https://raw.githubusercontent.com/wiki/LCTT/TranslateProject/resources/lctt-handbook-2-2.png)](https://raw.githubusercontent.com/wiki/LCTT/TranslateProject/resources/lctt-handbook-2-2.png)

#### （未完，待续……）