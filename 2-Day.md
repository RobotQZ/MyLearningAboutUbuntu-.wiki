1、双系统Ubuntu无法进入Windows磁盘的解决方法
  Ctrl+Alt+T打开终端，输入命令检测ntfs-3g是否已经安装：locate ntfs-3g
  没有安装输入安装命令：sudo apt-get install ntfs-3g
  修复挂载错误的相应的分区如提示中的/dev/sda6，输入修复命令：sudo ntfsfix /dev/sda6

2、编译OpenCV程序：编译时需要加参数： `pkg-config opencv --libs --cflags opencv`

比如： g++ example.cpp `pkg-config opencv --libs --cflags opencv` -o example

3、将文件/etc/ld.so.conf中添加一行代码/usr/local/lib

 （在修改过程中有可能出现权限问题，如果出现权限问题输入下面命令：sudo su

  用来得到root权限，然后

  gedit /etc/ld.so.conf

  进行编辑文件）

  sudo /sbin/ldconfig -v
   然后是更改变量
  sudo gedit /etc/bash.bashrc也是在最后一行添加
  PKG_CONFIG_PATH=$PKG_CONFIG_PATH:/usr/local/lib/pkgconfig
  export PKG_CONFIG_PATH

4、 无法获得锁 /var/lib/dpkg/lock - open (11: 资源暂时不可用)
    无法锁定管理目录(/var/lib/dpkg/)，是否有其他进程正占用它？
 
  解决办法如下

  1。终端输入 ps  aux ，列出进程。找到含有apt-get的进程，直接sudo kill PID。

  2。强制解锁,命令

  sudo rm /var/cache/apt/archives/lock

 sudo rm /var/lib/dpkg/lock
