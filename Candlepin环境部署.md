###### （1）安装centos6.5
###### （2）配置网络/主机名等网路参数（主机名必须配置）：
	IP：192.168.2.234
	DNS:8.8.8.8
	Hostname:candlepin.eayun.com
###### （3）修改hosts文件，提供域名解析（一定要配正确）
	# vi /etc/hosts
	192.168.2.234	candlepin.eayun.com
###### （4）配置YUM源
        配置内网的 yum 源镜像： http://192.168.2.56/eayunVirt/misc/candlepin-el6.repo
        或者配置互联网上的 yum 源：
	  a、centos6源（可挂载iso镜像或使用互联网上的源）
	  b、candlepin源
		# wget -O /etc/yum.repos.d/epel-candlepin.repo http://repos.fedorapeople.org/repos/candlepin/candlepin/epel-candlepin.repo
	  c、epel源
		# rpm -Uvh http://dl.fedoraproject.org/pub/epel/6/x86_64/epel-release-6-8.noarch.rpm
###### （5）安装部署PostgreSQL数据库
	a、安装
		# yum -y install postgresql-server postgresql
	b、初始化postgresql
		# service postgresql initdb
	c、修改/var/lib/pgsql/data/pg_hba.conf文件
		# vi /var/lib/pgsql/data/pg_hba.conf
		# TYPE  DATABASE    USER        CIDR-ADDRESS          METHOD
		local   all         all                               trust
		host    all         all         127.0.0.1/32          trust
	d、启动服务，并设置服务随系统启动
		# service postgresql start
		# chkconfig postgresql on
	e、创建candlepin用户
		# su - postgres -c 'createuser -dls candlepin'
###### （6）安装candlepin
	# yum -y install candlepin-tomcat6
###### （7）确认openjdk1.6为系统默认的java平台
	a、查看当前java平台
		# java -version
	b、如果当前java平台不是openjdk1.6，可使用下面的命令修改
		# update-alternatives --config java
###### （8）配置candlepin
	# /usr/share/candlepin/cpsetup
	如果配置成功，可以看到如下信息
	Dropping candlepin database
	Creating candlepin database
	Loading candlepin schema
	Writing configuration file
	Creating CA private key password
	Creating CA private key
	Creating CA public key
	Creating CA certificate
	Waiting for tomcat to restart...
	Candlepin has been configured.
###### （9）验证candlepin是否正常运行，执行如下命令，如果能够正常返回json格式的status信息，则说明candlepin可以正常运行
	# curl -u admin:admin http://localhost:8080/candlepin/status