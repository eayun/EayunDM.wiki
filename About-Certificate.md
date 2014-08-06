* * *
Candlepin中一共用到四个证书：Identity Certificate、Subscription Certificate、Product Certificate、CA Certificate。下面简单介绍下这四个证书。
* * *

#### Identity Certificate:
* 描述：用于在订阅服务器上标示一个客户系统。它包含了一个当客户系统注册时分配给客户系统的唯一ID。这个证书是在注册时由订阅服务器生成的，同时被安装到客户系统中。
* 默认存放位置：/etc/pki/consumer
* 示例：

`# rct cat-cert /etc/pki/consumer/cert.pem `

	+-------------------------------------------+
		Identity Certificate
	+-------------------------------------------+

	Certificate:
		Path: /etc/pki/consumer/cert.pem
		Version: 1.0
		Serial: 3614352535916964396
		Start Date: 2014-07-25 06:20:07+00:00
		End Date: 2030-07-25 06:20:07+00:00
		Alt Name: URI:CN=fisrtorg-consumer1

	Subject:
		CN: 3dacaa97-e661-4ecd-a09d-1bb9155ecf73

	Issuer:
		C: US
		CN: candlepin.eayun.com
		L: Raleigh

#### Subscription Certificate:
* 描述：包含了客户系统可以安装的产品的列表，前提是客户系统已经附加了订阅。这个订阅证书定义了软件产品、内容交付的位置及有效期。如果客户系统中存在一个订阅证书，说明这个客户系统使用了订阅里的一个数量（quantities）。
* 默存放认位置：/etc/pki/entitlement
* 示例：

`# rct cat-cert /etc/pki/entitlement/1852727123438009723.pem `

	+-------------------------------------------+
		Entitlement Certificate
	+-------------------------------------------+

	Certificate:
		Path: /etc/pki/entitlement/1852727123438009723.pem
		Version: 3.2
		Serial: 1852727123438009723
		Start Date: 2014-07-25 00:00:00+00:00
		End Date: 2014-12-31 00:00:00+00:00
		Pool ID: 40288269476baff101476c2685da0004

	Subject:
		CN: 40288269476baff101476c301354000f

	Issuer:
		C: US
		CN: candlepin.eayun.com
		L: Raleigh

	Product:
		ID: 1406268596980
		Name: EayunOS
		Version: 
		Arch: ALL
		Tags: 
		Brand Type: 
		Brand Name: 

	Order:
		Name: EayunOS
		Number: 
		SKU: 1406268596980
		Contract: 100001
		Account: 
		Service Level: 
		Service Type: 
		Quantity: 20
		Quantity Used: 1
		Socket Limit: 
		RAM Limit: 
		Core Limit: 
		Virt Only: False
		Stacking ID: 
		Warning Period: 0
		Provides Management: False

	Content:
		Type: yum
		Name: testPulp
		Label: test_pulp
		Vendor: Eayun
		URL: /first/EayunOS-Repo
		GPG: 
		Enabled: True
		Expires: 
		Required Tags: 
		Arches: ALL

#### Product Certificate:
* 描述：包含了已经安装的产品的信息。这个证书是在安装产品时被安装到系统中的。
* 默认存放位置：/etc/pki/product
* 示例：

`# rct cat-cert /etc/pki/product/1406268596980.pem `

	+-------------------------------------------+
		Product Certificate
	+-------------------------------------------+

	Certificate:
		Path: /etc/pki/product/1406268596980.pem
		Version: 1.0
		Serial: 2020659146
		Start Date: 2014-07-25 06:30:23+00:00
		End Date: 2024-07-25 06:30:23+00:00

	Subject:
		CN: 1406268596980

	Issuer:
		C: US
		CN: candlepin.eayun.com
		L: Raleigh

	Product:
		ID: 1406268596980
		Name: EayunOS
		Version: 
		Arch: ALL
		Tags: 
		Brand Type: 
		Brand Name: 


#### CA Certificate:
* 描述：订阅服务器使用的由SSL服务器颁发的证书。这个证书必须安装到系统中，用于系统使用SSL与订阅服务器建立连接。
* 默认存放位置：/etc/rhsm/ca/
* 示例：

`# rct cat-cert /etc/rhsm/ca/candlepin-local.pem `

	+-------------------------------------------+
		Identity Certificate
	+-------------------------------------------+

	Certificate:
		Path: /etc/rhsm/ca/candlepin-local.pem
		Version: 1.0
		Serial: 9442889465634243599
		Start Date: 2014-07-25 03:58:20+00:00
		End Date: 2015-07-25 03:58:20+00:00
		Alt Name: None

	Subject:
		C: US
		CN: candlepin.eayun.com
		L: Raleigh

	Issuer:
		C: US
		CN: candlepin.eayun.com
		L: Raleigh

