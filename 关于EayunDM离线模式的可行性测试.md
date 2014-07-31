### 一、环境准备：
###### （1）将产品的软件包封装到一个ISO镜像中，本次测试中的ISO镜像已经提前封装完成，名为EayunOS-Repo.iso
###### （2）配置一台candlepin服务器（需要配置好owner/subscription/product/content等资源）

          IP：192.168.2.234
          Hostname：server2.candlepin.eayun

###### （3）准备一台YUM源主机（该主机中存放了YUM源软件仓库）

          IP：192.168.2.235
          Hostname：repo.candlepin.eayun

###### （3）准备一台客户主机（该主机不需要配置网络）

          Hostname：consumer.candlepin.eayun

###### （4）准备一台中转主机（没想到更好的名字，描述下它的功能：使用该主机为客户主机通过curl在candlepin服务器上代替客户主机注册/申请订阅。这些操作后续需要通过WEB管理平台完成）

          IP：192.168.2.235

### 二、流程描述：
###### （1）客户主机：安装subscription-manager==>在客户主机中执行“subscription-manager facts”命令获取客户主机的facts信息并将其保存到名为facts.txt的文件中==>将facts.txt文件拷贝到中转节点
###### （2）中转节点：将facts.txt内容转换成json格式==>使用curl在candlepin服务器上为客户主机注册一个consumer（需要用到客户主机facts信息）==>使用curl获取consumer的cert和key，并将其保存到文件中==>使用curl为consumer从subscription pool中获取一个entitlement，并将cert和key信息保存到文件中==>将consumer和entitlement的cert和key文件封装成到rpm包中==>将rpm包拷贝到客户主机
###### （3）客户主机：将从中转节点拷贝过来的rpm包安装到系统中（对应的cert和key文件被安装到正确位置）==>挂载产品iso镜像到系统中==>配置repo文件==>使用yum命令安装产品(安装完成后，/etc/pki/product目录下可见productid文件)
###### （4）YUM源主机：在YUM源软件仓库中添加一个高版本软件包，并更新YUM源仓库（createrepo --update _PATH_）
###### （5）客户主机：配置主机的网络参数，将该主机连接到网络中==>通过yum update命令更新软件包

### 三、操作步骤：
##### **客户主机：**
###### （1）安装subscription-manager（该步骤不再详细描述）
###### （2）在客户主机中执行“subscription-manager facts”命令获取客户主机的facts信息并将其保存到名为facts.txt的文件中
* `# subscription-manager facts > facts.txt`
* `#cat facts.txt`

          cpu.core(s)_per_socket: 1
          cpu.cpu(s): 2
          cpu.cpu_socket(s): 2
          cpu.thread(s)_per_core: 1
          cpu.topology_source: kernel /sys cpu sibling lists
          distribution.id: Final
          distribution.name: CentOS
          distribution.version: 6.5
          dmi.bios.address: 0xe8000
          dmi.bios.bios_revision: 1.0
          dmi.bios.relase_date: 01/01/2007
          ......
          dmi.system.serial_number: C3902500-2EB0-0706-0025-90C3B02E0E0F
          dmi.system.sku_number: Not Specified
          dmi.system.status: No errors detected
          dmi.system.uuid: 2876af91-c8b3-401b-ae41-97a2cab55c1e
          ......
          lscpu.core(s)_per_socket: 1
          lscpu.cpu(s): 2
          lscpu.cpu_family: 6
          ......
          memory.memtotal: 1922368
          memory.swaptotal: 1572856
          ......

###### （3）将facts.txt文件拷贝到中转节点
##### **中转节点：**
###### （1）将facts.txt内容转换成json格式（此处通过手工完成，后续可以通过WEB管理平台进行格式转换）
* `# cat facts.txt`

          {
          "cpu.core(s)_per_socket":"1",
          "cpu.cpu(s)":"2","cpu.cpu_socket(s)":"2",
          "cpu.thread(s)_per_core":"1",
          "cpu.topology_source":"kernel /sys cpu sibling lists",
          "distribution.id":"Final",
          "distribution.name":"CentOS",
          "distribution.version":"6.5",
          "dmi.bios.address":"0xe8000",
          "dmi.bios.bios_revision":"1.0",
          "dmi.bios.relase_date":"01/01/2007",
          "dmi.bios.rom_size":"64 KB",
          "dmi.bios.runtime_size":"96 KB",
          "dmi.bios.vendor":"Seabios",
          "dmi.bios.version":"0.5.1",
          "system.certificate_version":"3.2",
          "uname.machine":"x86_64",
          "uname.nodename":"consumer.candlepin.eayun",
          "uname.release":"2.6.32-431.el6.x86_64",
          "uname.sysname":"Linux","uname.version":"#1 SMP Fri Nov 22 03:15:09 UTC 2013",
          ......
          "virt.uuid":"2876af91-c8b3-401b-ae41-97a2cab55c1e"
          }
###### （2）使用curl在candlepin服务器上为客户主机注册一个consumer（需要用到客户主机facts信息）
* `# curl -k -u admin:admin -H "Content-Type: application/json" -X POST https://server2.candlepin.eayun:8443/candlepin/consumers?owner=testowner -d '{"type":"system","name":"offline-test","facts":{_上一步中的facts信息_}}'`

          {
            "id" : "4028826a476bf40e01478b251c8e009a",
            "uuid" : "12a340bc-4763-4402-9c34-019ed055852d",
            "name" : "offline-test",
            "username" : "admin",
            "entitlementStatus" : "valid",
            "serviceLevel" : "",
            "releaseVer" : {
              "releaseVer" : null
            },
            "idCert" : {
              "key" : "-----BEGIN RSA PRIVATE KEY-----......-----END RSA PRIVATE KEY-----\n",
              "cert" : "-----BEGIN CERTIFICATE-----......-----END CERTIFICATE-----\n",
              "id" : "4028826a476bf40e01478b251d69009c",
              "serial" : {
                "id" : 8230762468966282540,
                "revoked" : false,
                "collected" : false,
                "expiration" : "2030-07-31T06:39:30.992+0000",
                "serial" : 8230762468966282540,
                "created" : "2014-07-31T06:39:30.992+0000",
                "updated" : "2014-07-31T06:39:30.992+0000"
              },
              "created" : "2014-07-31T06:39:31.177+0000",
              "updated" : "2014-07-31T06:39:31.177+0000"
            },
            "type" : {
              "id" : "1000",
              "label" : "system",
              "manifest" : false
            },
            "owner" : {
              "id" : "4028826a476bae4e01476bf1b5150002",
              "key" : "testowner",
              "displayName" : "testowner",
              "href" : "/owners/testowner"
            },
            "environment" : null,
            "entitlementCount" : 0,
            "facts" : {
              "lscpu.vendor_id" : "GenuineIntel",
              "net.interface.eth0.ipv6_netmask.link" : "64",
              "dmi.chassis.power_supply_state" : "Safe",
              ......
            },
            "lastCheckin" : null,
            "installedProducts" : [ ],
            "canActivate" : false,
            "guestIds" : [ ],
            "capabilities" : [ ],
            "hypervisorId" : null,
            "autoheal" : true,
            "href" : "/consumers/12a340bc-4763-4402-9c34-019ed055852d",
            "created" : "2014-07-31T06:39:30.958+0000",
            "updated" : "2014-07-31T06:39:31.195+0000"
            }
###### （3）使用curl获取consumer的cert和key，并将其保存到文件中，将返回信息中的key/cert信息分别保存到key.pem/cert.pem文件中（此处为手工操作，后续需要WEB平台完成）
* `# curl -k -u admin:admin https://server2.candlepin.eayun:8443/candlepin/consumers=12a340bc-4763-4402-9c34-019ed055852d`

          返回的结果与上一步中内容相同，此处不再展示

* `# cat key.pem`

          -----BEGIN RSA PRIVATE KEY-----
          MIIEpQIBAAKCAQEApnRKQEEislHBgTpHNEGekLKr59AneNv86z5VOGeoFl7dwspj
          h+WH+iy5+Y+vIK/oJDw39+99lj40Vbs0tyPPNIYJEJtIzFSstDdCvPjZ7QjN0AT5
          5YQtbpsmiy3uSroBe8xz0tuyaYngZIwy7E9WCHPAwMWNaOoIQlo/jv8iJ1zYQBfT
          whHE4a2eSWVNQbEByyftzNjc214B60kNW/l9xgk5Nr+hfTf6KKuchppRmlN9qBkm
          shoAWSf76gl3YD6oOvIEQVIWUfMo2Tw5YoZ2CN81D0uyHmao/681TmeXsufF+CiE
          f8cAa0547dr8AMn5ZL/eH99fsf+CdzZm9CZW3wIDAQABAoIBAAjdNH8LeO+KDwX0
          ton/3JPUD/d+TDvRazyTyzH/wyG9141h/b7k6ELYUucJUcgp1fDoDAr2A/gWQ+80
          0u/VxlkDskPiIRRQhgnqz3EEx4Yp69viB/TC/zBersTGo2PzV9Th5GEcNfoMz5hL
          JwMSjoBQubkKTCeEHwB5kdzplUYHQ7I9o6/J0S6ElglfNU/uPDJV6hB7QlnG/v+G
          CUzUsLcmRZ0z79TdVtk9wnFcVRDlgLieChWzlYkuXA+pL4lBTGXKxCx86yfITBJj
          WEgy678peMq+++XUlxxNkQ8M0yNdc80Ml33J+IlmKcRVpNJA2SrkAHvrSEJd39jd
          mp/HfxECgYEA2F1i4KUHHZvIbCiBQh1Opk8eTBqIdW1NLdV92LCCzcl8emjby97u
          npEVTCI1zhx6f8BQ/oBGQaT9yogpaL2px4nFeiqrp/s6v1azhKMZvXZ982IQlMje
          pk6r0bIT+Jf804uOy6N/b9yP4UzJ3DWJMIWco3lIoCqhxVTn4h9ZCiUCgYEAxPJO
          aITx75LusOJzLWM1BCc77AwAGG07wY/sTPWM34fY1EL+T+lQRiFx9FN295d6sEoq
          QEXzMhq4HLIIBREixExNZ1/GleXMOl4MGr25AvHxLWpZlPxMhqkKn9xx+cE83pUP
          7TTIM3I7f9OTm1O2fAR2KckU5rmHiLTCKOR9k7MCgYEAooxmQIc69U+YH0m+8kC6
          Wc+O33X/ltjq5shBp43Ud24sCnrExkFR2+b7rRr2eUaD8X42Wz1biu29jW8GTR5Q
          cwxaRBHSrHzeAenNLJSsPd7LeRHvixftzdvE0eGLh3QICZYLTYojr5Jwtb7O2JWP
          39hBeb8ghNQCfRHws70BU9ECgYEAvuf99zS/bDJqa03mxZ0/29nILQRo50SjQvqm
          3Oa8+kStevvBlmab6I8s7eAmFtRgGhiaIhlsJypdQ3uTaI32vH8WHNlrHwxUzlMx
          uo4jk+ZAmXxYf6Gc8H9VjCZc2PNmdH/bo1yhn7TgVgUaNNuNrWOJwvFm8EvxRCOr
          fYYW8B8CgYEAsj9LenfOgkSJFsFS9Dv0p1bkxGwt3LgkoFtuYxv2joCTG/ee2DfM
          3Xem7k7l0JZfJ8pLuFBfNNkFPEojuZJqunOSBB4kxCnEUrK8PiiV/OnXvOVtpyLH
          D7vjB/rTZDRC4Is+pvf4+6Iqyl0z+zMXAsF7skYYBrzcVWp1aizzqgM=
          -----END RSA PRIVATE KEY-----

* `# cat cert.pem`

          -----BEGIN CERTIFICATE-----
          MIIDWDCCAsGgAwIBAgIIcjmK22laNSwwDQYJKoZIhvcNAQEFBQAwQTEgMB4GA1UE
          AwwXc2VydmVyMi5jYW5kbGVwaW4uZWF5dW4xCzAJBgNVBAYTAlVTMRAwDgYDVQQH
          DAdSYWxlaWdoMB4XDTE0MDczMTA2MzkzMFoXDTMwMDczMTA2MzkzMFowLzEtMCsG
          A1UEAxMkMTJhMzQwYmMtNDc2My00NDAyLTljMzQtMDE5ZWQwNTU4NTJkMIIBIjAN
          BgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEApnRKQEEislHBgTpHNEGekLKr59An
          eNv86z5VOGeoFl7dwspjh+WH+iy5+Y+vIK/oJDw39+99lj40Vbs0tyPPNIYJEJtI
          zFSstDdCvPjZ7QjN0AT55YQtbpsmiy3uSroBe8xz0tuyaYngZIwy7E9WCHPAwMWN
          aOoIQlo/jv8iJ1zYQBfTwhHE4a2eSWVNQbEByyftzNjc214B60kNW/l9xgk5Nr+h
          fTf6KKuchppRmlN9qBkmshoAWSf76gl3YD6oOvIEQVIWUfMo2Tw5YoZ2CN81D0uy
          Hmao/681TmeXsufF+CiEf8cAa0547dr8AMn5ZL/eH99fsf+CdzZm9CZW3wIDAQAB
          o4HmMIHjMBEGCWCGSAGG+EIBAQQEAwIFoDALBgNVHQ8EBAMCBLAwcQYDVR0jBGow
          aIAUSOfL7ttNXfTicL/0DiX/skrfke2hRaRDMEExIDAeBgNVBAMMF3NlcnZlcjIu
          Y2FuZGxlcGluLmVheXVuMQswCQYDVQQGEwJVUzEQMA4GA1UEBwwHUmFsZWlnaIIJ
          AOQFFZmKprKuMB0GA1UdDgQWBBSRcCem5qBIN0pwA6JRBAKtUXXhKzATBgNVHSUE
          DDAKBggrBgEFBQcDAjAaBgNVHREEEzARhg9DTj1vZmZsaW5lLXRlc3QwDQYJKoZI
          hvcNAQEFBQADgYEAFRw1bK0z8k7Q59qoxl6MFiDNRJbC5miRyrJJrxC0FEwL9xlM
          Krw86a6o9vGkZ6ehOapoq7WHnpavdJ8nKFBFyc0d0tf5PKx8pAIabYZ/GvVyi1S7
          rMajOb0pVOGxXRth2vlqeVQAbTP3fd4imZKldTBCxAkeGsF8XRAOvbUFBCE=
          -----END CERTIFICATE-----

###### （4）查询consumer可附加的订阅池
* `# curl -k -u admin:admin https://server2.candlepin.eayun:8443/candlepin/pools?consumers=12a340bc-4763-4402-9c34-019ed055852d`

          [ {
            "id" : "4028826a476bf40e01476c1cb9d90007",
            "owner" : {
              "id" : "4028826a476bae4e01476bf1b5150002",
              "key" : "testowner",
              "displayName" : "testowner",
              "href" : "/owners/testowner"
            },
            "activeSubscription" : true,
            "sourceEntitlement" : null,
            "quantity" : 10,
            "startDate" : "2014-07-01T00:00:00.000+0000",
            "endDate" : "2014-12-31T00:00:00.000+0000",
            "productId" : "1406267409895",
            "derivedProductId" : null,
            "providedProducts" : [ ],
            "derivedProvidedProducts" : [ ],
            "attributes" : [ ],
            "productAttributes" : [ {
              "id" : "4028826a476bf40e01476c1cb9db0008",
              "name" : "version",
              "value" : "1.0",
              "productId" : "1406267409895",
              "created" : "2014-07-25T06:02:07.707+0000",
              "updated" : "2014-07-25T06:02:07.707+0000"
            } ],
            "derivedProductAttributes" : [ ],
            "restrictedToUsername" : null,
            "contractNumber" : null,
            "accountNumber" : null,
            "orderNumber" : null,
            "consumed" : 3,
            "exported" : 0,
            "productName" : "product01",
            "derivedProductName" : null,
            "branding" : [ ],
            "calculatedAttributes" : null,
            "type" : "NORMAL",
            "stacked" : false,
            "stackId" : null,
            "href" : "/pools/4028826a476bf40e01476c1cb9d90007",
            "created" : "2014-07-25T06:02:07.705+0000",
            "updated" : "2014-07-25T06:02:07.705+0000",
            "sourceStackId" : null,
            "subscriptionId" : "4028826a476bf40e01476c16ad200006",
            "sourceConsumer" : null,
            "subscriptionSubKey" : "master"
          } ]

###### （5）为consumer从上一步查询到的订阅池中获取一个entitlement，从返回信息中即可获得entitlement的cert和key信息，将其保存到文件中（文件以证书的“serial”命名）
* `# curl -k -u admin:admin -H "Content-Type: application/json" -X POST https://server2.candlepin.eayun:8443/candlepin/consumers/12a340bc-4763-4402-9c34-019ed055852d/entitlements?pool=4028826a476bf40e01476c1cb9d90007 -d '{}'` 

          [ {
            "id" : "4028826a476bf40e01478b3cf2f0009e",
            "consumer" : {
              "id" : "4028826a476bf40e01478b251c8e009a",
              "uuid" : "12a340bc-4763-4402-9c34-019ed055852d",
              "name" : "offline-test",
              "href" : "/consumers/12a340bc-4763-4402-9c34-019ed055852d"
            },
            "pool" : {
              "id" : "4028826a476bf40e01476c1cb9d90007",
              "owner" : {
                "id" : "4028826a476bae4e01476bf1b5150002",
                "key" : "testowner",
                "displayName" : "testowner",
                "href" : "/owners/testowner"
              },
              "activeSubscription" : true,
              "sourceEntitlement" : null,
              "quantity" : 10,
              "startDate" : "2014-07-01T00:00:00.000+0000",
              "endDate" : "2014-12-31T00:00:00.000+0000",
              "productId" : "1406267409895",
              "derivedProductId" : null,
              "providedProducts" : [ ],
              "derivedProvidedProducts" : [ ],
              "attributes" : [ ],
              "productAttributes" : [ {
                "id" : "4028826a476bf40e01476c1cb9db0008",
                "name" : "version",
                "value" : "1.0",
                "productId" : "1406267409895",
                "created" : "2014-07-25T06:02:07.707+0000",
                "updated" : "2014-07-25T06:02:07.707+0000"
              } ],
              "derivedProductAttributes" : [ ],
              "restrictedToUsername" : null,
              "contractNumber" : null,
              "accountNumber" : null,
              "orderNumber" : null,
              "consumed" : 4,
              "exported" : 0,
              "productName" : "product01",
              "derivedProductName" : null,
              "branding" : [ ],
              "calculatedAttributes" : null,
              "type" : "NORMAL",
              "stacked" : false,
              "stackId" : null,
              "href" : "/pools/4028826a476bf40e01476c1cb9d90007",
              "created" : "2014-07-25T06:02:07.705+0000",
              "updated" : "2014-07-25T06:02:07.705+0000",
              "sourceStackId" : null,
              "subscriptionId" : "4028826a476bf40e01476c16ad200006",
              "sourceConsumer" : null,
              "subscriptionSubKey" : "master"
            },
            "certificates" : [ {
              "key" : "-----BEGIN RSA PRIVATE KEY-----......-----END RSA PRIVATE KEY-----\n",
              "cert" : "-----BEGIN CERTIFICATE-----......-----END RSA SIGNATURE-----\n",
              "id" : "4028826a476bf40e01478b3cf30e009f",
              "serial" : {
                "id" : 5399206088740396549,
                "revoked" : false,
                "collected" : false,
               "expiration" : "2014-12-31T00:00:00.000+0000",
                "serial" : 5399206088740396549,
                "created" : "2014-07-31T07:05:33.178+0000",
                "updated" : "2014-07-31T07:05:33.178+0000"
              },
              "created" : "2014-07-31T07:05:33.198+0000",
              "updated" : "2014-07-31T07:05:33.198+0000"
            } ],
            "quantity" : 1,
            "startDate" : "2014-07-01T00:00:00.000+0000",
            "endDate" : "2014-12-31T00:00:00.000+0000",
            "href" : "/entitlements/4028826a476bf40e01478b3cf2f0009e",
            "created" : "2014-07-31T07:05:33.168+0000",
            "updated" : "2014-07-31T07:05:33.168+0000"
          } ]

* `# cat 5399206088740396549-key.pem `

          -----BEGIN RSA PRIVATE KEY-----
          MIIEpQIBAAKCAQEApnRKQEEislHBgTpHNEGekLKr59AneNv86z5VOGeoFl7dwspj
          h+WH+iy5+Y+vIK/oJDw39+99lj40Vbs0tyPPNIYJEJtIzFSstDdCvPjZ7QjN0AT5
          5YQtbpsmiy3uSroBe8xz0tuyaYngZIwy7E9WCHPAwMWNaOoIQlo/jv8iJ1zYQBfT
          whHE4a2eSWVNQbEByyftzNjc214B60kNW/l9xgk5Nr+hfTf6KKuchppRmlN9qBkm
          shoAWSf76gl3YD6oOvIEQVIWUfMo2Tw5YoZ2CN81D0uyHmao/681TmeXsufF+CiE
          f8cAa0547dr8AMn5ZL/eH99fsf+CdzZm9CZW3wIDAQABAoIBAAjdNH8LeO+KDwX0
          ton/3JPUD/d+TDvRazyTyzH/wyG9141h/b7k6ELYUucJUcgp1fDoDAr2A/gWQ+80
          0u/VxlkDskPiIRRQhgnqz3EEx4Yp69viB/TC/zBersTGo2PzV9Th5GEcNfoMz5hL
          JwMSjoBQubkKTCeEHwB5kdzplUYHQ7I9o6/J0S6ElglfNU/uPDJV6hB7QlnG/v+G
          CUzUsLcmRZ0z79TdVtk9wnFcVRDlgLieChWzlYkuXA+pL4lBTGXKxCx86yfITBJj
          WEgy678peMq+++XUlxxNkQ8M0yNdc80Ml33J+IlmKcRVpNJA2SrkAHvrSEJd39jd
          mp/HfxECgYEA2F1i4KUHHZvIbCiBQh1Opk8eTBqIdW1NLdV92LCCzcl8emjby97u
          npEVTCI1zhx6f8BQ/oBGQaT9yogpaL2px4nFeiqrp/s6v1azhKMZvXZ982IQlMje
          pk6r0bIT+Jf804uOy6N/b9yP4UzJ3DWJMIWco3lIoCqhxVTn4h9ZCiUCgYEAxPJO
          aITx75LusOJzLWM1BCc77AwAGG07wY/sTPWM34fY1EL+T+lQRiFx9FN295d6sEoq
          QEXzMhq4HLIIBREixExNZ1/GleXMOl4MGr25AvHxLWpZlPxMhqkKn9xx+cE83pUP
          7TTIM3I7f9OTm1O2fAR2KckU5rmHiLTCKOR9k7MCgYEAooxmQIc69U+YH0m+8kC6
          Wc+O33X/ltjq5shBp43Ud24sCnrExkFR2+b7rRr2eUaD8X42Wz1biu29jW8GTR5Q
          cwxaRBHSrHzeAenNLJSsPd7LeRHvixftzdvE0eGLh3QICZYLTYojr5Jwtb7O2JWP
          39hBeb8ghNQCfRHws70BU9ECgYEAvuf99zS/bDJqa03mxZ0/29nILQRo50SjQvqm
          3Oa8+kStevvBlmab6I8s7eAmFtRgGhiaIhlsJypdQ3uTaI32vH8WHNlrHwxUzlMx
          uo4jk+ZAmXxYf6Gc8H9VjCZc2PNmdH/bo1yhn7TgVgUaNNuNrWOJwvFm8EvxRCOr
          fYYW8B8CgYEAsj9LenfOgkSJFsFS9Dv0p1bkxGwt3LgkoFtuYxv2joCTG/ee2DfM
          3Xem7k7l0JZfJ8pLuFBfNNkFPEojuZJqunOSBB4kxCnEUrK8PiiV/OnXvOVtpyLH
          D7vjB/rTZDRC4Is+pvf4+6Iqyl0z+zMXAsF7skYYBrzcVWp1aizzqgM=
          -----END RSA PRIVATE KEY-----

* `# cat 5399206088740396549.pem`

          -----BEGIN CERTIFICATE-----
          MIIDgTCCAuqgAwIBAgIISu3VVNx/XgUwDQYJKoZIhvcNAQEFBQAwQTEgMB4GA1UE
          AwwXc2VydmVyMi5jYW5kbGVwaW4uZWF5dW4xCzAJBgNVBAYTAlVTMRAwDgYDVQQH
          DAdSYWxlaWdoMB4XDTE0MDcwMTAwMDAwMFoXDTE0MTIzMTAwMDAwMFowKzEpMCcG
          A1UEAxMgNDAyODgyNmE0NzZiZjQwZTAxNDc4YjNjZjJmMDAwOWUwggEiMA0GCSqG
          SIb3DQEBAQUAA4IBDwAwggEKAoIBAQCmdEpAQSKyUcGBOkc0QZ6Qsqvn0Cd42/zr
          PlU4Z6gWXt3CymOH5Yf6LLn5j68gr+gkPDf3732WPjRVuzS3I880hgkQm0jMVKy0
          N0K8+NntCM3QBPnlhC1umyaLLe5KugF7zHPS27JpieBkjDLsT1YIc8DAxY1o6ghC
          Wj+O/yInXNhAF9PCEcThrZ5JZU1BsQHLJ+3M2NzbXgHrSQ1b+X3GCTk2v6F9N/oo
          q5yGmlGaU32oGSayGgBZJ/vqCXdgPqg68gRBUhZR8yjZPDlihnYI3zUPS7IeZqj/
          rzVOZ5ey58X4KIR/xwBrTnjt2vwAyflkv94f31+x/4J3Nmb0JlbfAgMBAAGjggES
          MIIBDjARBglghkgBhvhCAQEEBAMCBaAwCwYDVR0PBAQDAgSwMHEGA1UdIwRqMGiA
          FEjny+7bTV304nC/9A4l/7JK35HtoUWkQzBBMSAwHgYDVQQDDBdzZXJ2ZXIyLmNh
          bmRsZXBpbi5lYXl1bjELMAkGA1UEBhMCVVMxEDAOBgNVBAcMB1JhbGVpZ2iCCQDk
          BRWZiqayrjAdBgNVHQ4EFgQUkXAnpuagSDdKcAOiUQQCrVF14SswEwYDVR0lBAww
          CgYIKwYBBQUHAwIwEgYJKwYBBAGSCAkGBAUMAzMuMjAxBgkrBgEEAZIICQcEJAQi
          eNorSS0uyS/PSy1icE2sLM3zD9YNSi3IZwAAa24IUwOOADANBgkqhkiG9w0BAQUF
          AAOBgQB2a4yrADFXQ/q0Q+CJjklKDCkSQtO3yT7rQUD4NpEYKEsRHASc+DHclVQf
          4inb1oSbHgAfiyK2yHlq4k9EPsqWfsRDCgjLEDioQzSi9Kx1O8Rw5QXOFOjsgKF+
          3EzXCxvmhtlNDrgazlcm1CoaxgdO+G/yn9w8YkZHBxB0M44k6g==
          -----END CERTIFICATE-----
          -----BEGIN ENTITLEMENT DATA-----
          eJyNkc1OwzAQhN9lzwldJ87vnTMScAJVleOYNiK1jWMXRVHenXXUiooTki87u/5m
          vF5AGj2Fs3LQAstEzrGTKa/KPOUcs7SROU+RNarHoqiLrIcEvoLQfvAztCyBKXST
          dIP1g9HQLjB9hkjiWGZlxbGpm4KuaHFWJFtn+iA9MlgTMK6Prss9DwnohfM0myEj
          54rMXxHb7bwRSen+1mRZmt83iXk1mKB9X2Do/5MkgYty05Ye2ANSLZw8DV5JH5yK
          pH0Sl+SV9n+wVVk2WNUR62cbsXM4/3p4NXkbRkvKKDo1XqXDVbvQU0xc+6OYgybB
          Cn+icheHzLdWbrd1nl7SZ2XNNdgt0dEeD8FFJqz7lQRrzBi3ucWjr6vrrBT0kd0H
          R0XrqkrJZNf0DSJWsK4/PYiUVQ==
          -----END ENTITLEMENT DATA-----
          -----BEGIN RSA SIGNATURE-----
          mG45mvmc0qPUF9AqHCn4qtilXEC71yBIOk83+vbvutHfxflwXvYCf4+Btfb3hBwa
          kzWMYSq9gVZcFNMV8fVrbU/E1HVGkiZsB5cYmhello7nJHfYJ0mKO5uFagUuHaXh
          AiNcD/4gvIeTeENF/6haudlIdoplI6oH5OlKRiGpIuY=
          -----END RSA SIGNATURE-----

###### （6）将consumer和entitlement的cert和key文件封装成到rpm包中
* `# mkdir sm-cert-1.0`
* `# cp key.pem sm-cert-1.0`
* `# cp cert.pem sm-cert-1.0`
* `# cp 5399206088740396549-key.pem sm-cert-1.0`
* `# cp 5399206088740396549.pem sm-cert-1.0`
* `# tar -czf sm-cert-1.0.tar.gz sm-cert-1.0`
* `# cp sm-cert-1.0 rpmbuild/SOURCES`
* `# vim rpmbuild/SPECS/sm-cert-1.0.spec`

          Name:		sm-cert	
          Version:	1.0
          Release:	1%{?dist}
          Summary:	sm-cert	

          Group:		sm-cert
          License:	GPL
          URL:		http://www.eayun.com
          Source0:	sm-cert-1.0.tar.gz

          BuildRequires:	/bin/bash	
          Requires:	/bin/bash

          %description

          %prep
          %setup -q

          %build

          %install
          mkdir -p %{buildroot}/etc/pki/consumer
          mkdir -p %{buildroot}/etc/pki/entitlement
          cp cert.pem %{buildroot}/etc/pki/consumer
          cp key.pem %{buildroot}/etc/pki/consumer
          cp 5399206088740396549.pem %{buildroot}/etc/pki/entitlement
          cp 5399206088740396549-key.pem %{buildroot}/etc/pki/entitlement

          %files
          %doc
          %attr(0644,root,root)/etc/pki/consumer/*
          %attr(0644,root,root)/etc/pki/entitlement/*

          %changelog

* `# rpm -ba rpmbuild/SPECS/sm-cert-1.0.spec`

###### （7）将rpm包拷贝到客户主机中

##### **客户主机：**
###### （1）将从中转节点拷贝过来的rpm包安装到系统中（对应的cert和key文件被安装到正确位置）
* `# rpm -ivh sm-cert-1.0-1.el6.x86_64.rpm`
###### （2）挂载产品iso镜像到系统中
* `# mkdir /iso`
* `# mount -o loop EayunOS-Repo.iso /iso`
###### （3）配置repo文件（指向上一步中挂载的/iso目录）
* `# vi /etc/yum.repos.d/eayun.repo`

          [EayunOS]
          baseurl = file:///iso
          name = EayunOS
          gpgcheck = 0

###### （4）使用yum命令安装产品(安装完成后，/etc/pki/product目录下可见productid文件)
* `# yum -y install test`
* `# ls /etc/pki/product`

          1406267409895.pem

##### **YUM源主机：**
###### 在YUM源软件仓库中添加一个高版本软件包，并更新YUM源仓库（createrepo --update _PATH_）

##### **客户主机：**
###### （1）配置主机的网络参数，将该主机连接到网络中（需要在/etc/hosts文件中配置candlepin服务器和YUM源主机的域名解析）
###### （2）配置/etc/rhsm/rhsm.conf，下载candlepin的证书eayun-ca.pem到/etc/rhsm/ca中（后续安装我们自己封装的sm软件包时该步骤可以省略）
###### （3）通过yum update命令更新软件包
* `# yum -y update test`

* * *

OK，到此整个测试全部完成。结论：离线模式基本可行（一些细节还需要讨论）。本次测试客户主机只有一台，生产环境中客户主机肯定不止一台，当客户主机有多台时，证书的生成和分发这一块还需要仔细考虑下。文档写的有些仓促，有错误或不合理的地方，请大家一起讨论。