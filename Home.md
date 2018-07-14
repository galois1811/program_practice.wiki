# Welcome to the program_practice wiki!

## 该库用于记录平日里编程练习的点点滴滴。  
## 安装git指南：  
>1、由于GitHub desktop在国内网络环境下，在线安装基本都会超时。使用替代方案，直接在git官网 http://www.git-scm.com/ 下载git工具（建议使用迅雷等下载工具下载，否则下载速度也很慢），并安装；  
>2、打开第1步中安装的git中的git bash，参考[Setting up Git](https://help.github.com/articles/set-up-git/),通过git bash配置git中的用户名和邮件地址；  
>>[Set your username in Git.](https://help.github.com/articles/setting-your-username-in-git/)  
>>[Set your commit email address in Git.](https://help.github.com/articles/setting-your-commit-email-address-in-git/)  

>3、参考[Generating a new SSH key and adding it to the ssh-agent](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/)，通过git bash在本地生成SSH KEY，并添加到本地ssh agent；  
>4、参考[Adding a new SSH key to your GitHub account](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/),将SSH KEY添加到你的github账户。现在就可以在git bash通过git clone等命令clone github远端仓库的代码到本地。对于windows用户，如果不习惯使用命令行，则可以参考如下步骤安装tortoiseGit的图形界面。  
>5、从tortoise官网 https://tortoisegit.org/ 下载tortoise git，并安装；__对于tortoise git来说，在安装过程中，ssh选择使用openssh，或者在安装完成后，在tortoise git-->settings-->network-->SSH中，设置ssh client的路径为git安装路径下的usr\bin\ssh.exe，例如：C:\Program Files\Git\usr\bin\ssh.exe)__  
>6、安装完后，通过tortoise git右键的git clone 下载代码到本地。  
## git参考： 
>[ProGit](https://github.com/galois1811/program_practice/blob/master/ProGit.md)  
>[Git工作流](http://blog.jobbole.com/76843/)  
>[Git工作流](http://www.ruanyifeng.com/blog/2015/12/git-workflow.html)  