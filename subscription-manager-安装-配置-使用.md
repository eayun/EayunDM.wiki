subscription-manager可以为用户提供一些程序和库，用来管理来自于Candlepin的订阅和YUM源仓库。
### 一、安装
##### （1）配置YUM源
* CentOS源（可挂载本地iso镜像到系统中或使用网络上的源）
* subscription-manager源：

   `# wget -O /etc/yum.repos.d/epel-rhsm.repo http://192.168.2.56/eayunVirt/misc/subscription-manager-el7.repo`

##### （2）安装软件包
* `# yum -y install subscription-manager`
* `# yum -y install subscription-manager-gui	#该包为sm的图形界面工具，如果不需要图形工具，该软件包可以不安装`

### 二、配置
##### （1）使用subscription-manager时，需要使用域名与candlepin服务器及软件源服务器（我们使用的pulp）建立连接，如果无法通过DNS服务器进行域名解析，我们可以通过在/etc/hosts文件中添加配置信息实现本地域名解析。
* `# vi /etc/hosts`

          192.168.2.233	candlepin.eayun.com			#candlepin服务器域名
          192.168.2.254	pulp.zhaochao.eayunos.eayun.com		#软件源服务器域名

##### （2）修改subscription-manager的配置文件
* `# vi /etc/rhsm/rhsm.conf`

          hostname = candlepin.eayun.com						#candlepin服务器域名
          prefix = /candlepin							#candlepin服务前缀
          port = 8443									#candlepin服务端口
          baseurl= https://pulp.zhaochao.eayunos.eayun.com/pulp/repos	#软件源URL
          repo_ca_cert = %(ca_cert_dir)scandlepin-eayun.pem			#生成YUM源配置时使用的证书

##### （3）下载candlepin服务器的证书candlepin-eayun.pem，存放到/etc/rhsm/ca目录下

### 三、使用
##### （1）查看某个用户可以用来注册的机构（owner）
* `# subscription-manager orgs --username=admin（本次测试用的是admin用户，生产环境中需要使用普通用户）`
* `密码：`

          +-------------------------------------------+
               admin 机构
          +-------------------------------------------+
          名称： First
          密钥： first

##### （2）注册到一个指定的机构
* `# subscription-manager register --org=first --username=admin`
* `密码：`

          已经使用 ID 21f7a6d6-6656-4a84-9333-e03f937725d3 注册该系统
注意：--org=[你在注册 owner 时填写的 key]
##### （3）列出所有可用的订阅信息
* `# subscription-manager list --all --available`

          +-------------------------------------------+
               可用订阅
          +-------------------------------------------+
          订阅名称： EayunOS
          提供：     
          SKU：      1406268596980
          合同：     100001
          池子 Id：  40288269476baff101476c2685da0004
          可用：     16
          推荐的：   1
          服务等级： 
          服务类型： 
          订阅类型： 标准
          结束：     2014年12月31日
          系统类型： 物理的

##### （4）附加指定订阅到本地系统（需要用到上一步信息中的“池子Id”）
* `# subscription-manager attach --pool=40288269476baff101476c2685da0004`

          成功附加一个订阅：EayunOS

* * *

* （1）--（4）步操作使用用户名/密码注册，手动附加订阅。我们还有另外一种方式来完成以上操作——通过activationkey进行注册，具体操作方法见第（17）步。

* * *

##### （5）列出这个系统消耗的订阅（可以查看上一步所附加的订阅的详细信息）
* `# subscription-manager list --consumed`

          +-------------------------------------------+
               消耗的订阅
          +-------------------------------------------+
          订阅名称：   EayunOS
          提供：       EayunOS
          SKU：        1406268596980
          合同：       100001
          帐户：       
          序列号：     4961474328944083605
          池子 Id：    40288269476baff101476c2685da0004
          活动：       True
          已使用的量： 1
          服务等级：   
          服务类型：   
          状态详情：   
          订阅类型：   标准
          开始：       2014年07月25日
          结束：       2014年12月31日
          系统类型：   物理的

##### （6）列出当前系统中已安装的产品（上一步只是附加了订阅，但还没有安装所订阅的产品，因此会显示“无安装的产品”）
* `# subscription-manager list --installed `

          无安装的产品

##### （7）列出为这个系统授权使用的库（从该信息中可以得到所附加的订阅的产品对应的YUM源信息）
* `# subscription-manager repos`

          +----------------------------------------------------------+
          /etc/yum.repos.d/redhat.repo 中的可用库
          +----------------------------------------------------------+
          库 ID:   test_pulp
          库名称： testPulp
          库 Url： https://pulp.zhaochao.eayunos.eayun.com/pulp/repos/first/EayunOS-Repo
          已启用： 1

##### （8）列出所附加的订阅的产品对应的YUM源中的软件列表
* `# yum list | grep test_pulp`

          eayunos-lic.noarch                     0.0.1-3                     test_pulp    
          eayunos-release.x86_64                 4-0.el6.2                   test_pulp    
          glusterfs.x86_64                       3.4.2-1.el6                 test_pulp    
          glusterfs-api.x86_64                   3.4.2-1.el6                 test_pulp    
          ...........
          virt-viewer-win.noarch                 0.0.1-4.el6                 test_pulp    
          virtio-win.noarch                      0.0.1-1.el6                 test_pulp

##### （9）修改YUM源配置文件，在安装软件包时不进行ssl验证
* `# subscription-manager repo-override --repo=test_pulp --add=sslverify:0`

##### （10）在前面列出的软件列表中选择所需要的软件包进行安装
* `# yum -y install virtio-win`

##### （11）再次列出当前系统中已安装的产品（此时可以看到上一步中已安装的软件包对应的产品的安装状态）
* `# subscription-manager list --installed`

          +-------------------------------------------+
               安装的产品状态
          +-------------------------------------------+
          产品名称： EayunOS
          产品 ID：  1406268596980
          版本：     
          构架：     ALL
          状态：     已订阅
          状态详情： 
          开始：     2014年07月25日
          结束：     2014年12月31日

* * *

##### **附加：**启动rhsmcertd服务,该服务用于entitlement证书的定期更新（该服务默认未启动，但是设置了服务随系统启动，因此不管是否执行该步骤，在系统下次重启时，该服务都会自动启动）
* `# service rhsmcertd start`

* * *

* 下面是一些subscription-manager命令的其它用法

##### （12）查看系统信息
* `# subscription-manager facts`

          cpu.core(s)_per_socket: 1
          cpu.cpu(s): 2
          cpu.cpu_socket(s): 2
          cpu.thread(s)_per_core: 1
          cpu.topology_source: kernel /sys cpu sibling lists
          distribution.id: Maipo
          distribution.name: Red Hat Enterprise Linux Server
          distribution.version: 7.0
          distribution.version.modifier: ga
          dmi.bios.address: 0xe8000
          dmi.bios.bios_revision: 1.0
          dmi.bios.relase_date: 01/01/2007
          ..........
          uname.machine: x86_64
          uname.nodename: localhost.localdomain
          uname.release: 3.10.0-123.el7.x86_64
          uname.sysname: Linux
          uname.version: #1 SMP Mon May 5 11:16:57 EDT 2014
          virt.host_type: kvm
          virt.is_guest: True
          virt.uuid: ab353755-7a4f-4236-bf7b-9e3176280a7d

##### （13）查看系统ID证书
* `# subscription-manager identity`

          系统身份：7a310c95-d5c8-47ef-b1c7-cf5988f9209c
          名称：URI:CN=localhost.localdomain
          机构名称：First
          机构 ID: first

##### （14）查看版本信息
* `# subscription-manager version`

          服务器类型：红帽订阅管理（Red Hat Subscription Management）
          订阅管理服务器：0.9.21-1
          subscription-manager: 1.10.14-7.el7
          python-rhsm: 1.10.12-2.el7

##### （15）从系统中删除订阅（此处的--serial指定的是所消耗的订阅的序列号，可使用第（5）步的命令获得。当用户取消订阅后，对应的池的consumed数量会减少）
* `# subscription-manager remove --serial=4961474328944083605`

          成功从该服务器中删除的序列号：
             4961474328944083605
          已删除 1 本地证书。

##### （16）在订阅管理服务（candlepin）中取消注册这个系统
* `# subscription-manager unregister`

          系统已经被取消注册。

* * *
##### （17）通过activationkey进行注册
* `# subscription-manager register --activationkey=test_activation_keys --org=testowner`

          已经使用 ID 686fb4b0-b756-43f4-bb7d-22d53d5a5957 注册该系统