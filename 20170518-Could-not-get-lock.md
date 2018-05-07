1、通过终端安装程序sudo apt-get install xxx时出错：
 
E: Could not get lock /var/lib/dpkg/lock - open (11: Resource temporarily unavailable)
E: Unable to lock the administration directory (/var/lib/dpkg/), is another process using it

出现这个问题可能是有另外一个程序正在运行，导致资源被锁不可用。而导致资源被锁的原因可能是上次运行安装或更新时没有正常完成，进而出现此状况，解决的办法其实很简单：
 
在终端写入：
 
sudo rm /var/cache/apt/archives/lock
 
sudo rm /var/lib/dpkg/lock
 

sudo dpkg --configure -a
dpkg：错误：正在解析文件 '/var/lib/dpkg/updates/0012' 第 0 行附近:
 在字段名 #padding 中发现换行符

解决如下：

sudo rm /var/lib/dpkg/updates/*

sudo apt-get update

sudo apt-get upgrade
