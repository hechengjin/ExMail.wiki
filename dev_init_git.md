1.安装 Git-1.9.5-preview20150319.exe
2.账户初始化设置：
$ git config --global user.name "Your Name"
$ git config --global user.email "email@example.com"

3.创建SSH Key
右键git Bash
$ cd ~/.ssh
$ ssh-keygen -t rsa -C "youremail@example.com"
输入
id_rsa
然后输入新密码，确认即可。

4.登陆GitHub，打开"Account settings"，"SSH Keys"页面：

然后，点"Add SSH Key"，填上任意Title，在Key文本框里粘贴 

id_rsa.pub