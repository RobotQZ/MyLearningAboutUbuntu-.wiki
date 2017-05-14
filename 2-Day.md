1、双系统Ubuntu无法进入Windows磁盘的解决方法
  Ctrl+Alt+T打开终端，输入命令检测ntfs-3g是否已经安装：locate ntfs-3g
  没有安装输入安装命令：sudo apt-get install ntfs-3g
  修复挂载错误的相应的分区如提示中的/dev/sda6，输入修复命令：sudo ntfsfix /dev/sda6

2、编译OpenCV程序：编译时需要加参数： `pkg-config opencv --libs --cflags opencv`

比如： g++ example.cpp `pkg-config opencv --libs --cflags opencv` -o example