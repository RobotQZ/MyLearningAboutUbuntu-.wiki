1、Q:远程登录遇到的问题：
   Permissions 0775 for '/home/lgq/.ssh/id_rsa' are too open.
   A:修id_rsa权限即可（降低权限）
     chmod 0600 id_rsa
