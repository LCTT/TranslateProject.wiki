# <img src="https://raw.githubusercontent.com/wiki/LCTT/TranslateProject/resources/lctt_logo.gif" alt="LCTT Logo" height="32" width="32"><strong> LCTT 操作实战手册</strong>

### 第零步：准备和注意
在参考本实战手册进行翻译之前，你需要：
* 有一定的英语基础
* 申请一个 GitHub 账号
* 一个 Debian 分支的 Linux 发行版 
* 一个文本编辑器（尽量带 markdown 语法高亮）

注意：
* 命令实例中的`$ `为提示符，不用输入


### 第一步：安装和配置 git

安装 git 执行：
```bash
$ sudo update; sudo apt-get install git -y
```
输入密码后 git 将被安装至系统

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
f0:ec:e7:99:60:45:c7:ed:8a:94:a8:f8:36:68:42:79 viz@ThinkViz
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