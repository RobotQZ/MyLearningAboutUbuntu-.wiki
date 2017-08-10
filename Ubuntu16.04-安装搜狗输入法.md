1 sudo apt-get install fcitx libssh2-1
2 接下来我们从搜狗官方下载deb包
下载地址在 http://pinyin.sogou.com/linux/ 根据你的系统选择32位或者64位
也可直接使用命令：
下载32位
wget “http://pinyin.sogou.com/linux/download.php?f=linux&bit=32” -O “sougou_32.deb”
下载64位
wget “http://pinyin.sogou.com/linux/download.php?f=linux&bit=64” -O “sougou_64.deb”
3 安装下载好的安装包命令
sudo dpkg -i sougou_64.deb
4 系统设置>语言支持>键盘输入方式系统
然后选择 fcitx 项
5 重启系统