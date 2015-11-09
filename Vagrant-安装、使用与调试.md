### 介绍
Vagrant 提供连续的和可重复的开发环境。这对于每个贡献代码到SVN的程序员都是需要安装的。所有开发和测试都必须在Vagrant环境内部。所有的命令都用`vagrant`开头。

### 安装 Vagrant
#### Windows

1. 需要先安装[VirtualBox](ftp://192.168.1.6/dev/VirtualBox-4.3.16-95972-Win.exe), [Vagrant](ftp://192.168.1.6/dev/vagrant_1.6.5.msi)和[小乌龟SVN](ftp://192.168.1.6/dev/TortoiseSVN-1.8.8.25755-x64-svn-1.8.10.msi)。 然后还需安装SSH命令行客户端, 比如[Msysgit](ftp://192.168.1.6/dev/Git-1.9.4-preview20140929.exe). 在安装Msysgit时，到Adjusting your PATH environment时，选择第三项‘Use Git and optional Unix tools from the Windows Command Prompt’。 在shell里运行"ssh"来确定ssh是否安装好。
2. 使用小乌龟SVN客户端从SVN服务器克隆代码库(github.com)。
3.  使用SVN客户端时，如遇到问题，可参见[[TortoiseGit 问题调试|TortoiseGit 问题调试]]

### 安装vagrant-cachier插件

插件非必须安装, 但是推荐安装。在安装完Vagrant后, 从powershell运行`vagrant plugin install vagrant-cachier`. 此插件将加速`vagrant up`的过程，通过缓存本地安装包。

### 开启 Vagrant

1. open a powershell(推荐)或者cmd. 在shell里, 修改窗口属性把窗口的缓冲区加大。一般设置成宽120高9999。
2. cd /path/to/fangcheng
3. 运行 ```vagrant up``` 开始构建 Vagrant 虚拟机.
4. 运行 ```vagrant ssh``` 连接到 Vagrant 虚拟机. 
5. 运行 ```make run``` 开启 node.js 进程.

### 部分Windows系统无法运行VM

下载并安装VirtualBox 4.3.12。

### 更新 Vagrant Box(此部分只需管理员查看)

1. 运行```$ vagrant package --base the-name-or-UUID-of-the-machine-from-the-VirtualBox-GUI --output yourname.box``` 导出VM.
2. Update the box file on ftp server.
3. By default, it automatically check for updates during any vagrant up. but can easily be disabled with config.vm.box_check_update = false in your Vagrantfile.
4. Vagrant can not and does not automatically download the updated box and update the machine. You need to manually update the box by running ```vagrant box update```

### 问题调试

* 从develop更新代码后，vagrant无法启动，或虚拟机VM里出现500 Error:

    git clone一个新的代码库，然后运行`vagrant up`. 

* 端口被占用（port clashing）:

    查看VirtualBox里是否有多个虚拟机VM同时运行，手动关掉其他虚拟机。
### Suspending, resuming and reloading Vagrant

#### Suspending and resuming
If you wish to keep Vagrant running at all times, this is fine. If you wish to suspend it but save system state, use ```vagrant suspend```. Then, ```vagrant up``` will resume from where you left off, instead of bringing up a new VM.

#### Reloading
If changes to the environment require a refresh to Vagrant, then you can run ```vagrant reload --provision```.

#### Restarting
If you need to delete the current VM and start over, then execute ```vagrant destroy``` to delete the existing VM. After that ```vagrant up``` can be used again to bring up a fresh VM.

### Sharing Vagrant Machine

#### Overview
Sharing a vagrant machine allow other people to use your vagrant machine remotely, mostly to view web to view local vagrant web pages from another PC/mobile device.

#### Creating a vagrant could account
To share a vagrant instance you need a vagrant cloud account, it's free and you need to do it only once
simply visit https://vagrantcloud.com/account/new and create an account.

#### Linking your vagrant 
To link your vagrant cloud account to your vagrant machine, simply run
```sh
vagrant login
```
and enter your username and password
you only need to do this once

#### Sharing your machine
After creating a vagrant cloud account and linking it to your vagrant machine
to share a vagrant machine simply run
```sh
vagrant share --http 3000
```
`3000` being your node port, if you has changed it change `3000` to whatever your port is.
the sharing URL will show up on the console, if you are having a hard time finding/copying it, visit https://vagrantcloud.com/shares , it will show all vagrant instances currently being shared with an URL to them.
#### Stop Sharing
The `vagrant share` command will keep running as long as your instance shared, killing it (^+C) will stop the sharing process.