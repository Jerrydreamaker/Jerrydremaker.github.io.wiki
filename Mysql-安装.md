//下载mysql5.5的安装包。这里下载的是：
1.	MySQL-5.5.39-2.el6.x86_64.rpm-bundle.tar
//解压mysql5.5的安装包
2.	tar –xvf MySQL-5.5.39-2.el6.x86_64.rpm-bundle.tar
注意的是要切换的root用户，使用su root切换用户，解压之后就是出现了好多的rpm文件，在这些文件中我们要安装的就是下面的3个：
3.	MySQL-client-5.5.39-2.el6.x86_64.rpm
4.	MySQL-devel-5.5.39-2.el6.x86_64.rpm
5.	MySQL-server-5.5.39-2.el6.x86_64.rpm
//使用命令：
6.	rpm –ivh MySQL-client-5.5.39-2.el6.x86_64.rpm
7.	rpm –ivh MySQL-devel-5.5.39-2.el6.x86_64.rpm
8.	rpm –ivh MySQL-server-5.5.39-2.el6.x86_64.rpm
//接着是初始化数据库：
9.	/usr/bin/mysql_install_db
//启动mysql服务
10.	# service mysql start
//修改mysql中root的初始化密码
11.	# /usr/bin/mysqladmin -u root password ‘rootadmin’
12.	格式：mysqladmin -u用户名 -p旧密码 password 新密码
//例子
13.	# /usr/bin/mysqladmin -u root password ‘rootadmin’
14.	注：因为开始时root没有密码，所以-p旧密码一项就可以省略了
//用新的密码进行登录：
15.	mysql –u root –p
//赋予远程登录权限
16.	mysql>GRANT ALL PRIVILEGES ON *.* TO 'root'@'%'WITH GRANT OPTION
//赋予任何主机访问数据的权限
17.	mysql>FLUSH PRIVILEGES
//修改生效，退出MySQL服务器
18.	mysql>EXIT
