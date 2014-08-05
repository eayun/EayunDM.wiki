subscription-manager支持修改/自定义用户主机的facts信息，方法如下：

###### 1. 在/etc/rhsm/facts目录下新建一个以“.facts”结尾的文件，文件内容需要使用JSON格式
* `# vim /etc/rhsm/facts/custom.facts`
 
   ```json
    {
      "physical_location":"Tian Ya Hai Jiao",                #新建自定义属性
      "network.hostname":"custom hostname"                   #修改已存在属性
    }
    ```

###### 2. 修改完成后执行命令，将修改的信息更新到candlepin服务器
* `# subscription-manager facts --update`

###### 3. 使用curl查看candlepin服务器上的信息
* `# curl -k -u admin:admin https://server2.candlepin.eayun:8443/candlepin/consumers/7c761f7e-4adb-4e1c-8a08-38024089fe35`

    ```json
    {
      "id" : "4028826a476bf40e0147a55c53820170",
      "uuid" : "7c761f7e-4adb-4e1c-8a08-38024089fe35",
      "name" : "consumer.candlepin.eayun",
      "username" : "admin",
      "entitlementStatus" : "valid",
      "serviceLevel" : "",
      "releaseVer" : {
        "releaseVer" : null
      },
      "idCert" : {
        "key" : "......",      #内容省略
        "cert" : "......",     #内容省略
        "id" : "4028826a476bf40e0147a55c54bd0173",
        "serial" : {
          "id" : 339449056256378867,
          "revoked" : false,
          "collected" : false,
          "expiration" : "2030-08-05T08:49:57.167+0000",
          "serial" : 339449056256378867,
          "created" : "2014-08-05T08:49:57.167+0000",
          "updated" : "2014-08-05T08:49:57.167+0000"
        },
        "created" : "2014-08-05T08:49:57.437+0000",
        "updated" : "2014-08-05T08:49:57.437+0000"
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
      "entitlementCount" : 1,
      "facts" : {
        "dmi.system.version" : "4.0-4",
        "virt.is_guest" : "true",
        "dmi.memory.total_width" : "64 bit",
        "memory.swaptotal" : "1572856",
        "net.interface.lo.ipv6_address.host" : "::1",
        "dmi.system.product_name" : "oVirt Node",
        "system.certificate_version" : "3.2",
        "physical_location" : "Tian Ya Hai Jiao",      #自定义属性
        "lscpu.numa_node0_cpu(s)" : "0,1",
        "uname.nodename" : "consumer.candlepin.eayun",
        "net.interface.eth0.mac_address" : "00:1A:4A:51:EF:EA",
        "lscpu.socket(s)" : "2",
        "network.hostname" : "custom hostname",      #修改的属性
        "network.ipv6_address" : "::1",
        "dmi.chassis.manufacturer" : "Red Hat",
        "net.interface.eth0.ipv4_broadcast" : "192.168.3.255",
        "lscpu.cpu_mhz" : "3300.030",
        "dmi.system.uuid" : "2876af91-c8b3-401b-ae41-97a2cab55c1e",
        "virt.uuid" : "2876af91-c8b3-401b-ae41-97a2cab55c1e",
        "lscpu.model" : "42",
        ......      #内容省略
      },
      "lastCheckin" : "2014-08-05T08:50:54.958+0000",
      "installedProducts" : [ {
        "id" : "4028826a476bf40e0147a55c53820171",
        "productId" : "1406267409895",
        "productName" : "product01",
        "version" : "1.0",
        "arch" : null,
        "status" : "green",
        "startDate" : "2014-07-01T00:00:00.000+0000",
        "endDate" : "2014-12-31T00:00:00.000+0000",
        "created" : "2014-08-05T08:49:57.122+0000",
        "updated" : "2014-08-05T08:49:57.122+0000"
      } ],
      "canActivate" : false,
      "guestIds" : [ ],
      "capabilities" : [ ],
      "hypervisorId" : null,
      "autoheal" : true,
      "href" : "/consumers/7c761f7e-4adb-4e1c-8a08-38024089fe35",
      "created" : "2014-08-05T08:49:57.122+0000",
      "updated" : "2014-08-05T09:25:37.557+0000"
    }