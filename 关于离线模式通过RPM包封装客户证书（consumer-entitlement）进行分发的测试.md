##### 一、需求描述：
######  离线模式下，客户主机无法连接到互联网，也就意味着无法连接到我们架设在互联网上的candlepin服务器和YUM源服务器，客户主机无法通过互联网完成注册/订阅/升级软件包，我们也就无法获取到客户主机的facts信息，同时也无法通过WEB管理平台看到客户主机的信息。为了能够在WEB管理平台看到客户主机信息，我们需要技术支持在现场收集客户主机信息，然后转交给商务经理，由商务经理在WEB管理平台替客户注册并从订阅池中申请订阅，此时，我们就可以在管理平台看到客户主机的信息了。但是我们又要考虑到另外一个问题，客户主机不是永远不连接到互联网，当有一天客户将主机连接到互联网，希望通过互联网升级一下某些软件包，此时客户主机需要访问我们互联网上的candlepin服务器和YUM源服务器，在访问这些服务器时需要用到一些证书（consumer/entitlement）进行验证，客户主机中有没有这些证书呢？没有，因为客户主机并没有连接到互联网并附加订阅，因此客户主机中不存在这些证书，如何解决这个问题呢？这就需要商务经理在WEB管理平台替客户注册并申请订阅后，为客户生成证书文件，将证书文件交给技术支持，由技术支持安装到客户主机中。这种方式有些麻烦？也许你会想到另外一种方式，我们不需要为客户生成证书文件并分发到客户主机，客户主机连接到互联网时，再注册并附加订阅不就行了。不可以！如果这样操作，同一台客户主机会注册两个consumer（商务经理申请一个，客户自己申请一个），两个consumer分别附加订阅，会申请两个entitlement（商务经理操作时产生一个，客户自己操作时产生一个），此时就会造成同一台主机消耗两份订阅，这不是我们所希望的！此外，一个客户如果有多台主机，每台主机都会生成一套证书，那么我们就需要为多台主机分发证书，证书与主机必须是一一对应的，如何更加简单、快速、正确的将证书分发到客户主机？我们可以将多套证书封装到一个RPM包中，然后通过安装RPM包的方式将证书分发到客户主机中。
##### 二、业务流程：
###### 技术支持在客户主机中提取facts信息，将收集到的所有facts信息保存到一个文件中（如facts.txt）==>技术支持将facts.txt文件提交给商务经理==>商务经理将facts.txt上传到WEB管理平台==>WEB管理平台批量生成多套证书（每台客户主机一套证书）==>WEB管理平台将生成的多套证书封装到一个RPM包中（如eayun-cert-1.0-1-el6-x86_64.rpm）==>商务经理将eayun-cert-1.0-1-el6-x86_64.rpm交付给技术支持==>技术支持将eayun-cert-1.0-1-el6-x86_64.rpm安装到客户主机中（安装时会提取主机信息来确定应该安装哪套证书到系统中）==>完成证书分发
##### 三、具体实现：
###### 关于如何收集证书及商务经理如何通过WEB管理平台生成证书，不在此讨论，这里只研究如何将证书封装到RPM包的问题。
###### 假如客户主机有三台，那么WEB管理平台需要分别为三台主机生成一套证书，为了区别三套证书，我们需要将证书分开存放。为了唯一标示每一套证书，我们可以分别以每套证书对应主机的facts信息中的"dmi.system.uuid"命名（小写字母需转换成大写）创建一个目录，目录下分别创建consumer/entitlement两个子目录，用于存放对应证书文件。然后创建一个名为eayun-cert-1.0的目录，将三个以客户主机UUID命名的目录拷贝到该目录下。例如：
* `# tree eayun-cert-1.0`

          eayun-cert-1.0
          ├── 0625A62E-C425-4E74-A54E-B31A1D448591
          │   ├── consumer
          │   │   ├── cert.pem
          │   │   └── key.pem
          │   └── entitlement
          │       ├── 6103947899018512165-key.pem
          │       └── 6103947899018512165.pem
          ├── 2876AF91-C8B3-401B-AE41-97A2CAB55C1E
          │   ├── consumer
          │   │   ├── cert.pem
          │   │   └── key.pem
          │   └── entitlement
          │       ├── 3947899018512610165-key.pem
          │       └── 3947899018512610165.pem
          └── AB353755-7A4F-4236-BF7B-9E3176280A7D
              ├── consumer
              │   ├── cert.pem
              │   └── key.pem
              └── entitlement
                  ├── 5399206088740396549-key.pem
                  └── 5399206088740396549.pem

###### 然后我们需要将这个目录封装成一个RPM包，封装时需要配置SPEC文件，配置RPM包在安装时提取客户主机的UUID编号，然后将三套证书中UUID对应目录下的那一套安装到系统中。
* `# tar -czf eayun-cert-1.0.tar.gz eayun-cert-1.0`
* `# cp eayun-cert-1.0.tar.gz rpmbuild/SOURCES`
* `# vim rpmbuild/SPECS/eayun-cert-1.0.spec`

          Name:		eayun-cert
          Version:	1.0
          Release:	1%{?dist}
          Summary:	Eayun DM Client Host Certs.
          
          Group:	Eayun DM
          License:	Eayun
          URL:		http://www.eayun.com
          Source0:	eayun-cert-1.0.tar.gz
          BuildRoot:	%(mktemp -ud %{_tmppath}/%{name}-%{version}-%{release}-XXXXXX)
          
          BuildRequires:	/bin/bash
          Requires:	/bin/bash
          
          %description
                    
          %prep
          %setup -q          
          
          %build
                    
          %install
          rm -rf %{buildroot}
          mkdir -p %{buildroot}/tmp/eayun-cert
          cp -r * %{buildroot}/tmp/eayun-cert 
          mkdir -p %{buildroot}/etc/pki/consumer
          mkdir -p %{buildroot}/etc/pki/entitlement
                    
          %post
          HOSTUUID=`dmidecode | grep UUID | awk '{print $2}'`               #安装后提取主机信息
          cp /tmp/eayun-cert/$HOSTUUID/consumer/* /etc/pki/consumer         #将跟主机匹配的证书安装到系统中
          cp /tmp/eayun-cert/$HOSTUUID/entitlement/* /etc/pki/entitlement
          rm -rf /tmp/eayun-cert
          
          %clean
          rm -rf %{buildroot}
                  
          %files
          %defattr(-,root,root,-)
          %doc
          %attr(0644,root,root)/tmp/eayun-cert
          %attr(0644,root,root)/etc/pki/consumer
          %attr(0644,root,root)/etc/pki/entitlement
          
          %changelog

* `# rpmbuild -ba rpmbuild/SPECS/eayun-cert-1.0.spec`

###### 技术支持使用一个RPM包即可完成多台客户主机的证书的分发。