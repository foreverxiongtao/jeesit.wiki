		
# mobo项目运行步骤 #


## 一.准备工作 ##

1.  appache-maven 

2.  respository.zip 

3.  appache-tomcat

4.  idea

5.  jdk1.7

6.  mysql

工具截图如下:
![](http://i.imgur.com/39gt5iF.png)

###**重要的事说三遍:尽量使用上面配套的软件开发工具，避免软件版本不同造成的不兼容，导致项目无法运行，本人深有体会 **###

##二.环境搭建，软件安装##

###2.1 jdk安装###
如果有高版本的jdk,比如1.8,建议卸载后再安装上面的1.7，直接下一步，安装完成后，在环境变量中配置JAVA_HOME：jdk的安装路径，然后在path中配置%JAVA_HOME%\bin
如图
![](http://i.imgur.com/JXtxb3g.png)


![](http://i.imgur.com/KUcYMVg.png)

配置完成后，可以打开命令行，输入java -version 命令，查看当前的jdk是否安装正确，并且可以查看jdk当前的版本，如果显示的版本号大于1.7.0_88，证明当前的电脑安装了高版本的，最好卸载掉高版本再测试

![](http://i.imgur.com/RqmUjSJ.png)


###2.2 maven安装###
将压缩包app_maven_3.3.9 和repository.zip解压缩到非中文同级目录下，

注:respository.zip是项目的一些maven依赖包，

![](http://i.imgur.com/CJhcFfR.png)

然后在maven-conf-setting.xml中
让localRepository指向刚我们解压缩的依赖包集合
具体的修改如下:

![](http://i.imgur.com/h9Tqv8F.png)

注意文件路径\\的转义，修改完成后保存

接下来，同样在环境变量中配置MAVEN_HOME,指向maven的安装路径
，并在path中设置%MAVEN_HOME%\bin;
具体如下:

![](http://i.imgur.com/3259lZ7.png)



![](http://i.imgur.com/0ks3zfc.png)

配置成功后就打开命令行，输入 mvn -v 来测试我们maven的环境变量是否配置正确，正确的情况会如下:

![](http://i.imgur.com/RSESQuJ.png)


###2.3 appache-tomcat安装###
直接解压缩到非中文目录下就可以了，然后双击tomcat\bin目录下面的startup.bat，


![](http://i.imgur.com/yRyzkIr.png)

出现对话框，最后显示Server startup 并且在浏览器上输入localhost:8080出现下面界面，标明tomcat安装成功了:

![](http://i.imgur.com/dRPHfv6.png)

###2.4 mysql安装###
傻瓜式的下一步，安装mysql服务和mysql workbench图形化工具就行了
需要其他的工具可以再安装器旁边选择add功能项，然后选择对应的功能项就行了
![](http://i.imgur.com/HtMpkZh.png)
然后在workbench中输入我们刚给root设置的密码就可以登录了

![](http://i.imgur.com/JrGoB2P.png)
然后就是创建数据库，步骤如下


![](http://i.imgur.com/ANVURW1.png)

接下面就是将工具包中的jessite.sql脚本导入到workbench中执行，生成对应的表结构

![](http://i.imgur.com/jbUHaxI.png)


###2.4 idea的安装和mobo项目的导入###

idea的安装傻瓜式的安装，安装成功后导入解压后的mobo工程，导入后，

####2.4.1 jdk的配置####
在ideal的project Structure中配置工程所需的jdk环境变量

![](http://i.imgur.com/dqetlp3.png)

####2.4.2 maven的配置####
然后在idea的setting中设置maven对应的环境，将idea内置的maven替换成我们本地刚安装的maven,安装过程如下

![](http://i.imgur.com/RfRvAin.png)

####2.4.3 tomcat的配置####
这也是项目最关键的一步，现在要将项目放到tomcat这个容器中去运行，所以，接下来就来配置tomcat
xua
![](http://i.imgur.com/Lwx40Zg.png)



![](http://i.imgur.com/7gu7zAc.png)

接下来，默认是没有为deployment设置artifacts,需要我们手动设置
如图

![](http://i.imgur.com/Jw7WvwE.png)


然后新增artifacts![](http://i.imgur.com/14NciNk.png)


![](http://i.imgur.com/kJADVt4.png)
然后保存
如果tomcat配置成功的话，显示下面的标志:
![](http://i.imgur.com/S4s7Isb.png)

最后一步，修改mobo.properties文件中的mysql数据库名和密码

![](http://i.imgur.com/mR7cmoE.png)


保存中，直接运行，点击项目运行，如果运行成功的话，会出现如下页面，表示，整个项目已经编译运行成功了


![](http://i.imgur.com/sQBhavb.png)

额，按照流程一步一步来，应该问题不大，主要就是开发软件的兼容性问题，导致的问题，比较x疼，所以，尽量采用上面的成套的开发软件少走很多弯路，我就是其中受害的一个，最后项目的登录用户名和密码为 thinkgem, admin,
