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
>7、对于windows用户来说，如果我们的库是多人共享，大家使用不同的OS，或者是在linux上进行编译、构建的话，**一定要记得进行“line ending”的配置**，配置脚本如下：
>>```bash
>>git config --global core.autocrlf false
>>```  
>>autocrlf的配置分为3个值：true/false/input，其含义如下：
>>* **true**: git对文本文件在checkout的时候会把LF转换成CRLF，在commit的时候，会把CRLF转换成LF。对于跨平台的项目来说，这是windows上的推荐设置。
>>* **false**: git在checkout或者commit时，不对文本文件做任何转换。虽然说git对于跨平台的项目不推荐这么设置，但如果开发团队在项目一开始就已经是这么规定并且执行的，那后续就需要都保持该配置，避免出现line ending导致的文本文件跨平台无法正确处理的问题。
>>* **input**: git对文本文件在checkout的时候不做任何转换，但在commit的时候把CRLF转换为LF。对于跨平台的项目，这是UNIX/LINUX上的推荐设置。

## git参考： 
>[ProGit](https://github.com/galois1811/program_practice/blob/master/ProGit.md)  
>[Git工作流](http://blog.jobbole.com/76843/)  
>[Git工作流](http://www.ruanyifeng.com/blog/2015/12/git-workflow.html)  