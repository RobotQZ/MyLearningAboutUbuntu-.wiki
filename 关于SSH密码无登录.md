无密码登录：思路是先产生密钥，再将公钥发到需要登录的主机client。命令如下：
$: ssh-keygen -t dsa  (ps:产生rsa密钥，安全性更高，原理相同，只需要将dsa换成rsa)
$: ssh-copy-id client (ps:传送过去的是id_rsa.pub,而不是名字为authouried_keys的文件）
$: eval `ssh-agent`   (ps:使用agent密钥管理器管理私钥）
$:ssh-add ~/.ssh/id_dsa