



### Node.js安装 ###

（1）在Node.js的官网 （ https://nodejs.org/ ） 下载安装包，根据自己的操作系统安装合适的版本，并按照说明安装Node.js。

（2）确认安装结果（启动Mac的Terminal或Windows的cmd执行命令）：

node –v确认Node的版本

npm –v确认npm的版本

### node-red安装 ###

在linux环境安装（源码安装）

    （1）到github（ https://github.com/node-red/node-red ）上下载最新的node-red的代码

    （2）路径切换至下载的node-red的目录（Mac的Terminal）

    （3）安装node-red的依赖包：npm install

    （4）编译node-red的code：npm run build

    （5）启动node-red：node red.js

window下安装

    （1）右键windows的Home键，选择powerShell运行

    （2）输入 node --version 和 npm --version查看是否安装（无安装先安装node.js）

    （3）输入命令 npm install -g --unsafe-perm node-red 安装node-red

    （4）输入命令node-red（成功运行如下）
        ---------------------------------------------------------------------
        23 Jul 11:45:55 - [info] Server now running at http://127.0.0.1:1880/
        23 Jul 11:45:55 - [info] Starting flows
        23 Jul 11:45:55 - [info] Started flows

    （5）打开浏览器，输入 http://127.0.0.1:1880/ 即可进入控制器编辑
    
    （6）在浏览器中打开（http://127.0.0.1:1880/）就可以启动Node-Red



