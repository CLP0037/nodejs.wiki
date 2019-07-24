
### 已经安装了node和npm，输入node -v 或 npm -v 未找到命令 ###

    输入nvm --version 发现还是有nvm版本的，不然都要以为刚配好的虚拟机又要重新安装。。。

    再输入 nvm use 8 （我用的node版本8.13.0） 显示当前使用的就是8.13.0版本

    此时再输入node -v  就会显示node版本号了

    然而每次重新打开虚拟机都要重新设置一下才能使用node，所以我们需要用命令默认node版本

    nvm alias default 8.13.0这样就设置好了！

### npm WARN saveError ENOENT: no such file or directory, open '/home/pi/package.json' ###

    输入npm init -f命令后再安装对应的node节点库（npm init -f 命令行的作用：一个模块不管是否安装过， npm 都要强制重新安装，可以使用 -f 或 --force 参数）