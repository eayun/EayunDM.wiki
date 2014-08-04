## 一些说明
* 使用 cURL 命令行，通过 -u 参数传递用户名密码
* 使用 HTTP 而不是 HTTPS
* candlepin 服务器 url 的统一前缀为 http://candlepin-IP:candlepin-PORT/candlepin，说明中访问的 API 需要加到这个 url 之后
* 通用的一个 HTTP 头部是 "Content-Type: application/json"，说明传递给服务器的数据是 json，cURL 用参数 -H 声明此头部
* cURL POST 数据的参数为 "-d DATA"，隐含了 -X POST。默认的 HTTP method 为 GET，其它操作用 -X 参数指定。
* 一些不重要的 GET 操作我省略掉了，只做文字说明

## API 例子分析
1. 新建一个 owner
    * POST /owners
    * DATA

        ```json
        {
          "key": "first", <-- owner 的 key，以后访问此 owner 使用 /owners/${key}/
          "displayName": "First",
          "contentPrefix": "/first" <-- 此 owner 下所有 content 的统一路径前缀
        }
        ```
    * Response

        ```json
        {
          "parentOwner" : null,
          "id" : "ff8080814719fc4d014739118246004b",
          "key" : "first",
          "displayName" : "First",
          "contentPrefix" : "/first",
          "defaultServiceLevel" : null,
          "upstreamConsumer" : null,
          "logLevel" : null,
          "href" : "/owners/first",
          "created" : "2014-07-15T08:09:14.566+0000",
          "updated" : "2014-07-15T08:09:14.566+0000"
        }
        ```
2. 在刚才建立的 owner 之下建立一个 environment
    * POST /owners/first/environments
    * DATA

        ```json
        {
          "id": "2", <-- 这个编号，是先通过 GET 到一个不存在的编号说明没被占用得到的
          "name": "Test",
          "description": null
        }
        ```
    * Response

        ```json
        {
          "owner" : {
            "id" : "ff8080814719fc4d014739118246004b",
            "key" : "first",
            "displayName" : "First",
            "href" : "/owners/first"
          },
          "name" : "Test",
          "description" : null,
          "id" : "2",
          "environmentContent" : [ ],
          "created" : "2014-07-15T08:10:54.595+0000",
          "updated" : "2014-07-15T08:10:54.595+0000"
        }
        ```
3. 新建一个 product
    * POST /products
    * DATA

        ```json
        {
          "name": "testProduct1",
          "multiplier": 1,
          "attributes": [ {
              "name": "arch",
              "value":"ALL"
          } ]
        }
        ```
    * Response

        ```json
        {
          "id" : "1405412115053",
          "name" : "testProduct1",
          "multiplier" : 1,
          "attributes" : [ {
            "name" : "arch",
            "value" : "ALL",
            "created" : "2014-07-15T08:15:15.053+0000",
            "updated" : "2014-07-15T08:15:15.053+0000"
          } ],
          "productContent" : null,
          "dependentProductIds" : null,
          "href" : "/products/1405412115053",
          "created" : "2014-07-15T08:15:15.053+0000",
          "updated" : "2014-07-15T08:15:15.053+0000"
        }
        ```
4. 新建 subscription
    * POST /owners/first/subscriptions
    * DATA

        ```json
        {
          "startDate": "2014-07-15", <-- 开始时间
          "endDate": "2014-12-31", <-- 结束时间
          "quantity": 3, <-- 数量
          "accountNumber": "",
          "product": {
            "id": "1405412115053" <-- 对应的产品
          },
          "providedProducts": [],
          "contractNumber": ""
        }
        ```
    * Response

        ```json
        {
          "id" : "ff8080814719fc4d0147391bf98d004e",
          "owner" : {
            "id" : "ff8080814719fc4d014739118246004b",
            "key" : "first",
            "displayName" : "First",
            "href" : "/owners/first"
          },
          "product" : {
            "id" : "1405412115053",
            "name" : "testProduct1",
            "multiplier" : 1,
            "attributes" : [ {
              "name" : "arch",
              "value" : "ALL",
              "created" : "2014-07-15T08:15:15.053+0000",
              "updated" : "2014-07-15T08:15:15.053+0000"
            } ],
            "productContent" : [ ],
            "dependentProductIds" : [ ],
            "href" : "/products/1405412115053",
            "created" : "2014-07-15T08:15:15.053+0000",
            "updated" : "2014-07-15T08:15:15.053+0000"
          },
          "derivedProduct" : null,
          "providedProducts" : [ ],
          "derivedProvidedProducts" : [ ],
          "branding" : [ ],
          "quantity" : 3,
          "startDate" : "2014-07-15T00:00:00.000+0000",
          "endDate" : "2014-12-31T00:00:00.000+0000",
          "contractNumber" : null,
          "accountNumber" : null,
          "modified" : null,
          "orderNumber" : null,
          "upstreamPoolId" : null,
          "upstreamEntitlementId" : null,
          "upstreamConsumerId" : null,
          "cdn" : null,
          "certificate" : null,
          "stacked" : false,
          "stackId" : null,
          "created" : "2014-07-15T08:20:40.461+0000",
          "updated" : "2014-07-15T08:20:40.461+0000"
        }
        ```
5. 为该 owner 刷新 subscription pool
    * PUT /owners/first/subscriptions
    * DATA

        ```json
        {}
        ```
    * Response

        ```json
        {
          "id" : "refresh_pools_3b4e7780-0ec1-400c-bef0-e27bfbdcc1c1",
          "state" : "CREATED",
          "startTime" : null,
          "finishTime" : null,
          "result" : null,
          "principalName" : "admin",
          "targetType" : "owner",
          "targetId" : "first",
          "group" : "async group",
          "done" : false,
          "statusPath" : "/jobs/refresh_pools_3b4e7780-0ec1-400c-bef0-e27bfbdcc1c1", <-- 返回的是一个 job，异步任务，需要后面其它 API 来确认，看下面第 9 步
          "created" : "2014-07-15T08:21:31.701+0000",
          "updated" : "2014-07-15T08:21:31.701+0000"
        }
        ```
6. 新建 content
    * POST /content
    * DATA

        ```json
        {
          "name": "testPulp",
          "contentUrl": "/EayunOS-Repo", <-- content 路径，如果发布到某个 owner 中的 environment，前面还得再加上那个 owner 的 contentPrefix
          "type": "yum", <-- 类型，yum or puppet
          "label": "test_pulp",
          "vendor": "Eayun" <-- vendor
        }
        ```
    * Response

        ```json
        {
          "id" : "1405412656433",
          "type" : "yum",
          "label" : "test_pulp",
          "name" : "testPulp",
          "vendor" : "Eayun",
          "contentUrl" : "/EayunOS-Repo",
          "requiredTags" : null,
          "releaseVer" : null,
          "gpgUrl" : null,
          "metadataExpire" : null,
          "modifiedProductIds" : [ ],
          "arches" : null,
          "created" : "2014-07-15T08:24:16.433+0000",
          "updated" : "2014-07-15T08:24:16.433+0000"
        }
        ```
7. 将 product 和 content 联系在一起
    * POST /candlepin/products/1405412115053/content/1405412656433?enabled=true
    * DATA 为空('')
    * Response

        ```json
        {
          "id" : "1405412115053",
          "name" : "testProduct1",
          "multiplier" : 1,
          "attributes" : [ {
            "name" : "arch",
            "value" : "ALL",
            "created" : "2014-07-15T08:15:15.053+0000",
            "updated" : "2014-07-15T08:15:15.053+0000"
          } ],
          "productContent" : [ {
            "content" : {
            "id" : "1405412656433",
            "type" : "yum",
            "label" : "test_pulp",
            "name" : "testPulp",
            "vendor" : "Eayun",
            "contentUrl" : "/EayunOS-Repo",
            "requiredTags" : null,
            "releaseVer" : null,
            "gpgUrl" : "",
            "metadataExpire" : null,
            "modifiedProductIds" : [ ],
            "arches" : null,
            "created" : "2014-07-15T08:24:16.433+0000",
            "updated" : "2014-07-15T08:24:16.433+0000"
            },
            "enabled" : true
          } ],
          "dependentProductIds" : [ ],
          "href" : "/products/1405412115053",
          "created" : "2014-07-15T08:15:15.053+0000",
          "updated" : "2014-07-15T08:15:15.053+0000"
        }
        ```
8. 将 content 发布到 environment 中
    * POST /environments/2/content
    * DATA

        ```json
        [ {
          "contentId":"1405412656433"
        } ]
        ```
    * Response

        ```json
        {
          "id" : "regen_entitlement_cert_of_envc033ab47-5aa8-4114-b478-cf66bc5e996c",
          "state" : "CREATED",
          "startTime" : null,
          "finishTime" : null,
          "result" : null,
          "principalName" : "admin",
          "targetType" : null,
          "targetId" : null,
          "group" : "async group",
          "done" : false,
          "statusPath" : "/jobs/regen_entitlement_cert_of_envc033ab47-5aa8-4114-b478-cf66bc5e996c",
          "created" : "2014-07-15T08:28:53.923+0000",
          "updated" : "2014-07-15T08:28:53.923+0000"
        }
        ```
9. 查看 pools 信息
    * GET /owners/first/pools? 返回一个 json array，主要为了查看 pool 的 id
    * GET /pools/ff8080814719fc4d0147391cc1f0004f 这个 id 就是上面那个 GET 的返回里面取得的
    * Response，第 5 步中返回的任务执行的结果

        ```json
        {
          "id" : "ff8080814719fc4d0147391cc1f0004f",
          "owner" : {
            "id" : "ff8080814719fc4d014739118246004b",
            "key" : "first",
            "displayName" : "First",
            "href" : "/owners/first"
          },
          "activeSubscription" : true,
          "sourceEntitlement" : null,
          "quantity" : 3, <-- 数量
          "startDate" : "2014-07-15T00:00:00.000+0000",
          "endDate" : "2014-12-31T00:00:00.000+0000",
          "productId" : "1405412115053", <-- 对应的产品
          "derivedProductId" : null,
          "providedProducts" : [ ],
          "derivedProvidedProducts" : [ ],
          "attributes" : [ ],
          "productAttributes" : [ {
            "id" : "ff8080814719fc4d0147391cc1f10050",
            "name" : "arch",
            "value" : "ALL",
            "productId" : "1405412115053",
            "created" : "2014-07-15T08:21:31.760+0000",
            "updated" : "2014-07-15T08:21:31.760+0000"
          } ],
          "derivedProductAttributes" : [ ],
          "restrictedToUsername" : null,
          "contractNumber" : null,
          "accountNumber" : null,
          "orderNumber" : null,
          "consumed" : 0,
          "exported" : 0,
          "productName" : "testProduct1", <-- 对应产品名称
          "derivedProductName" : null,
          "branding" : [ ],
          "calculatedAttributes" : {
            "compliance_type" : "Standard"
          },
          "stacked" : false,
          "stackId" : null,
          "href" : "/pools/ff8080814719fc4d0147391cc1f0004f",
          "type" : "NORMAL",
          "created" : "2014-07-15T08:21:31.760+0000",
          "updated" : "2014-07-15T08:21:31.760+0000",
          "sourceStackId" : null,
          "subscriptionId" : "ff8080814719fc4d0147391bf98d004e",
          "sourceConsumer" : null,
          "subscriptionSubKey" : "master"
        }
        ```
10. 往 environment 中注册 consumer
    * POST /environments/2/consumers
    * DATA

        ```json
        {
          "name": "test.eayun.com",
          "type": "system",
          "facts": {...}, <-- 内容太长了，用 subscription-manager 辅助生成的一个表示机器属性的 json object
          "installedProducts": null,
          "autoheal": null,
          "releaseVer": null,
          "serviceLevel": null,
          "capabilities":null
        }
        ```
    * Response

        ```json
        {
          "id" : "ff8080814719fc4d014739425f170054",
          "uuid" : "79a6cdfb-4abf-4e09-8079-778938726de3",
          "name" : "test.eayun.com",
          "username" : "admin",
          "entitlementStatus" : "valid",
          "serviceLevel" : "",
          "releaseVer" : {
            "releaseVer" : null
          },
          "idCert" : {
            "key" : "...", <-- consumer key，用于 sm daemon 与 candlepin 服务器连接用，未确定
            "cert" : "...", <-- consumer cert，同上
            "id" : "ff8080814719fc4d0147394260c90056",
            "serial" : {
              "id" : 684617457967499501,
              "revoked" : false,
              "collected" : false,
              "expiration" : "2030-07-15T09:02:36.857+0000",
              "serial" : 684617457967499501,
              "created" : "2014-07-15T09:02:36.858+0000",
              "updated" : "2014-07-15T09:02:36.858+0000"
            },
            "created" : "2014-07-15T09:02:37.257+0000",
            "updated" : "2014-07-15T09:02:37.257+0000"
          },
          "type" : {
            "id" : "1000",
            "label" : "system",
            "manifest" : false
          },
          "owner" : {
            "id" : "ff8080814719fc4d014739118246004b",
            "key" : "first",
            "displayName" : "First",
            "href" : "/owners/first"
          },
          "environment" : { <-- 注册到的 environment
            "owner" : {
              "id" : "ff8080814719fc4d014739118246004b",
              "key" : "first",
              "displayName" : "First",
              "href" : "/owners/first"
            },
            "name" : "Test",
            "description" : null,
            "id" : "2",
            "environmentContent" : [ {
            "id" : "ff8080814719fc4d0147392381190053",
            "contentId" : "1405412656433",
            "enabled" : null,
            "created" : "2014-07-15T08:28:53.913+0000",
            "updated" : "2014-07-15T08:28:53.913+0000"
            } ],
            "created" : "2014-07-15T08:10:54.595+0000",
            "updated" : "2014-07-15T08:10:54.595+0000"
          },
          "entitlementCount" : 0,
          "facts" : {...},
          "lastCheckin" : null,
          "installedProducts" : null,
          "canActivate" : false,
          "guestIds" : null,
          "capabilities" : null,
          "hypervisorId" : null,
          "autoheal" : true,
          "href" : "/consumers/79a6cdfb-4abf-4e09-8079-778938726de3",
          "created" : "2014-07-15T09:02:36.823+0000",
          "updated" : "2014-07-15T09:02:37.412+0000"
        }
        ```
11. 获取 consumer 的一些信息
    * GET /consumers/79a6cdfb-4abf-4e09-8079-778938726de3/compliance
    * GET /consumers/79a6cdfb-4abf-4e09-8079-778938726de3/host
    * GET /consumers/79a6cdfb-4abf-4e09-8079-778938726de3/guests

12. 获得 consumer 的信息
    * GET /consumers/79a6cdfb-4abf-4e09-8079-778938726de3
    * 返回数据几乎和上面新建该 consumer 一样

13. 继续是 consumer 相关的操作，还未参透在这里的意思
    * GET /consumers/?uuid=79a6cdfb-4abf-4e09-8079-778938726de3

14. 列出所有能够给该 consumer 消费的 pool(疑似，不确定)
    * GET /pools/?consumer=79a6cdfb-4abf-4e09-8079-778938726de3&listall=true
    * Response

        ```json
        [ { <-- 一个 pool 列表
          "id" : "ff8080814719fc4d0147391cc1f0004f",
          "owner" : {
            "id" : "ff8080814719fc4d014739118246004b",
            "key" : "first",
            "displayName" : "First",
            "href" : "/owners/first"
          },
          "activeSubscription" : true,
          "sourceEntitlement" : null,
          "quantity" : 3,
          "startDate" : "2014-07-15T00:00:00.000+0000",
          "endDate" : "2014-12-31T00:00:00.000+0000",
          "productId" : "1405412115053",
          "derivedProductId" : null,
          "providedProducts" : [ ],
          "derivedProvidedProducts" : [ ],
          "attributes" : [ ],
          "productAttributes" : [ {
            "id" : "ff8080814719fc4d0147391cc1f10050",
            "name" : "arch",
            "value" : "ALL",
            "productId" : "1405412115053",
            "created" : "2014-07-15T08:21:31.760+0000",
            "updated" : "2014-07-15T08:21:31.760+0000"
          } ],
          "derivedProductAttributes" : [ ],
          "restrictedToUsername" : null,
          "contractNumber" : null,
          "accountNumber" : null,
          "orderNumber" : null,
          "consumed" : 0,
          "exported" : 0,
          "productName" : "testProduct1",
          "derivedProductName" : null,
          "branding" : [ ],
          "calculatedAttributes" : {
            "quantity_increment" : "1",
            "suggested_quantity" : "1", <-- 为该 consumer 建议的数量
            "compliance_type" : "Standard"
          },
          "stacked" : false,
          "stackId" : null,
          "href" : "/pools/ff8080814719fc4d0147391cc1f0004f",
          "type" : "NORMAL",
          "created" : "2014-07-15T08:21:31.760+0000",
          "updated" : "2014-07-15T08:21:31.760+0000",
          "sourceStackId" : null,
          "subscriptionId" : "ff8080814719fc4d0147391bf98d004e",
          "sourceConsumer" : null,
          "subscriptionSubKey" : "master"
        } ]
        ```
15. 为 consumer 从池中获得一个 entitlement
    * POST /consumers/79a6cdfb-4abf-4e09-8079-778938726de3/entitlements?pool=f80814719fc4d0147391cc1f0004f&quantity=1
    * DATA 为空('')
    * Response

        ```json
        [ {
          "id" : "ff8080814719fc4d0147394e5c910058",
          "consumer" : {
            "id" : "ff8080814719fc4d014739425f170054",
            "uuid" : "79a6cdfb-4abf-4e09-8079-778938726de3",
            "name" : "test.eayun.com",
            "href" : "/consumers/79a6cdfb-4abf-4e09-8079-778938726de3"
          },
          "pool" : {
            "id" : "ff8080814719fc4d0147391cc1f0004f",
            "owner" : {
              "id" : "ff8080814719fc4d014739118246004b",
              "key" : "first",
              "displayName" : "First",
              "href" : "/owners/first"
            },
            "activeSubscription" : true,
            "sourceEntitlement" : null,
            "quantity" : 3,
            "startDate" : "2014-07-15T00:00:00.000+0000",
            "endDate" : "2014-12-31T00:00:00.000+0000",
            "productId" : "1405412115053",
            "derivedProductId" : null,
            "providedProducts" : [ ],
            "derivedProvidedProducts" : [ ],
            "attributes" : [ ],
            "productAttributes" : [ {
              "id" : "ff8080814719fc4d0147391cc1f10050",
              "name" : "arch",
              "value" : "ALL",
              "productId" : "1405412115053",
              "created" : "2014-07-15T08:21:31.760+0000",
              "updated" : "2014-07-15T08:21:31.760+0000"
            } ],
            "derivedProductAttributes" : [ ],
            "restrictedToUsername" : null,
            "contractNumber" : null,
            "accountNumber" : null,
            "orderNumber" : null,
            "consumed" : 1,
            "exported" : 0,
            "productName" : "testProduct1",
            "derivedProductName" : null,
            "branding" : [ ],
            "calculatedAttributes" : null,
            "stacked" : false,
            "stackId" : null,
            "href" : "/pools/ff8080814719fc4d0147391cc1f0004f",
            "type" : "NORMAL",
            "created" : "2014-07-15T08:21:31.760+0000",
            "updated" : "2014-07-15T08:21:31.760+0000",
            "sourceStackId" : null,
            "subscriptionId" : "ff8080814719fc4d0147391bf98d004e",
            "sourceConsumer" : null,
            "subscriptionSubKey" : "master"
          },
          "certificates" : [ {
            "key" : "...", <-- 用以访问 content 的 key
            "cert" : "...", <-- 用以访问 content 的 cert
            "id" : "ff8080814719fc4d0147394e5cdb0059",
            "serial" : {
            "id" : 3870470498025327405,
            "revoked" : false,
            "collected" : false,
            "expiration" : "2014-12-31T00:00:00.000+0000",
            "serial" : 3870470498025327405,
            "created" : "2014-07-15T09:15:42.647+0000",
            "updated" : "2014-07-15T09:15:42.647+0000"
            },
            "created" : "2014-07-15T09:15:42.683+0000",
            "updated" : "2014-07-15T09:15:42.683+0000"
          } ],
          "quantity" : 1,
          "startDate" : "2014-07-15T00:00:00.000+0000",
          "endDate" : "2014-12-31T00:00:00.000+0000",
          "href" : "/entitlements/ff8080814719fc4d0147394e5c910058",
          "created" : "2014-07-15T09:15:42.609+0000",
          "updated" : "2014-07-15T09:15:42.609+0000"
        } ]
        ```
16. 获得该 consumer 的 entitlement
    * GET /consumers/79a6cdfb-4abf-4e09-8079-778938726de3/entitlements
    * 返回和上面一个几乎相同

17. 获得该 consumer 证书的 serial 编号，不懂是用来干嘛的
    * GET /consumers/79a6cdfb-4abf-4e09-8079-778938726de3/certificates/serials
    * Response

        ```json
        [ {
          "serial" : 3870470498025327405
        } ]
        ```
18. 使用上面的 serial 获得证书
    * GET /consumers/79a6cdfb-4abf-4e09-8079-778938726de3/certificates?serials=3870470498025327405
    * 额外的 HTTP 头部: "Accept: application/json", "Accept-Encoding: gzip, deflate"
    * Response:

        ```json
        [ {
          "key" : "...", <-- 用以访问 content 的 key
          "cert" : "...", <-- 用以访问 content 的 cert
          "id" : "ff8080814719fc4d0147394e5cdb0059",
          "serial" : {
            "id" : 3870470498025327405,
            "revoked" : false,
            "collected" : false,
            "expiration" : "2014-12-31T00:00:00.000+0000",
            "serial" : 3870470498025327405,
            "created" : "2014-07-15T09:15:42.647+0000",
            "updated" : "2014-07-15T09:15:42.647+0000"
          },
          "created" : "2014-07-15T09:15:42.683+0000",
          "updated" : "2014-07-15T09:15:42.683+0000"
        } ]
        ```
19. 创建一个用户
    * POST /users
    * DATA

        ```json
        {
          "username": "mazhe",
          "hashedPassword": "f7424d4cf596dab4082ea90bcfc4f53c3bb978f0", <- 经过处理的密码
          "superAdmin": false
        }
        ```
    * Response

        ```json
        {
          "id" : "ff8080814767b21d014767d455cd0006",
          "username" : "mazhe",
          "hashedPassword" : "f7424d4cf596dab4082ea90bcfc4f53c3bb978f0",
          "superAdmin" : false,
          "created" : "2014-07-24T10:04:34.637+0000",
          "updated" : "2014-07-24T10:04:34.637+0000"
        }
        ```
20. 创建一个角色
    * POST /roles
    * DATA

        ```json
        {"name": "roletest"}
        ```
    * Response

        ```json
        {
          "id" : "ff8080814767b21d014767d84c200007",
          "users" : [ ],
          "permissions" : [ ],
          "name" : "roletest",
          "href" : "/roles/ff8080814767b21d014767d84c200007",
          "created" : "2014-07-24T10:08:54.304+0000",
          "updated" : "2014-07-24T10:08:54.304+0000"
        }
        ```
21. 将用户加入角色中
    * POST /roles/ff8080814767b21d014767d84c200007/users/mazhe
    * DATA 为空("")
    * Response

        ```json
        {
          "id" : "ff8080814767b21d014767d84c200007",
          "users" : [ {
            "id" : "ff8080814767b21d014767d455cd0006",
            "username" : "mazhe",
            "hashedPassword" : "f7424d4cf596dab4082ea90bcfc4f53c3bb978f0",
            "superAdmin" : false,
            "created" : "2014-07-24T10:04:34.637+0000",
            "updated" : "2014-07-24T10:04:34.637+0000"
          } ],
          "permissions" : [ ],
          "name" : "roletest",
          "href" : "/roles/ff8080814767b21d014767d84c200007",
          "created" : "2014-07-24T10:08:54.304+0000",
          "updated" : "2014-07-24T10:08:54.304+0000"
        }
        ```
22. 加入 permission 到角色中
    * POST /roles/ff8080814767b21d014767d84c20007/permissions
    * DATA

        ```json
        {
          "owner": "third",  <- 对应的 owner
          "type": "OWNER", <- 类型
          "access": "ALL" <- 权限
        }
        ```
    * Response

        ```json
        {
          "id" : "ff8080814767b21d014767d84c200007",
          "users" : [ {
            "id" : "ff8080814767b21d014767d455cd0006",
            "username" : "mazhe",
            "hashedPassword" : "f7424d4cf596dab4082ea90bcfc4f53c3bb978f0",
            "superAdmin" : false,
            "created" : "2014-07-24T10:04:34.637+0000",
            "updated" : "2014-07-24T10:04:34.637+0000"
          } ],
          "permissions" : [ {
            "id" : "ff8080814767b21d014767ddd5f10008",
            "owner" : {
              "id" : "ff8080814719fc4d01473a44d1080074",
              "key" : "third",
              "displayName" : "Third",
              "href" : "/owners/third"
            },
            "access" : "ALL",
            "type" : "OWNER",
            "created" : "2014-07-24T10:14:57.265+0000",
            "updated" : "2014-07-24T10:14:57.265+0000"
          } ],
          "name" : "roletest",
          "href" : "/roles/ff8080814767b21d014767d84c200007",
          "created" : "2014-07-24T10:08:54.304+0000",
          "updated" : "2014-07-24T10:08:54.304+0000"
        }
        ```
23. 为owner创建一个activation_key
    * POST /owners/first/activation_keys
    * DATA

        ```json
        {
          "name": "test_activation_keys"
        }
        ```
    * Response

        ```json
        {
          "id" : "40288269476baff101479f0a22c80135",
          "name" : "test_activation_keys",
          "owner" : {
            "id" : "40288269476baff101476c22c33d0000",
            "key" : "first",
            "displayName" : "First",
            "href" : "/owners/first"
          },
          "pools" : [ ],
          "contentOverrides" : [ ],
          "releaseVer" : {
            "releaseVer" : null
          },
          "serviceLevel" : null,
          "created" : "2014-08-04T03:22:27.400+0000",
          "updated" : "2014-08-04T03:22:27.400+0000"
        }
        ```
24. 查询owner下可用的pool
    * GET /owners/testowner/pools
    * Response

        ```json
        [ {
          "id" : "40288269476baff101476c2685da0004",
          "owner" : {
            "id" : "40288269476baff101476c22c33d0000",
            "key" : "first",
            "displayName" : "First",
            "href" : "/owners/first"
          },
          "activeSubscription" : true,
          "sourceEntitlement" : null,
          "quantity" : 20,
          "startDate" : "2014-07-25T00:00:00.000+0000",
          "endDate" : "2014-12-31T00:00:00.000+0000",
          "productId" : "1406268596980",
          "derivedProductId" : null,
          "providedProducts" : [ ],
          "derivedProvidedProducts" : [ ],
          "attributes" : [ ],
          "productAttributes" : [ {
            "id" : "40288269476baff101476c2685db0005",
            "name" : "arch",
            "value" : "ALL",
            "productId" : "1406268596980",
            "created" : "2014-07-25T06:12:49.755+0000",
            "updated" : "2014-07-25T06:12:49.755+0000"
          } ],
          "derivedProductAttributes" : [ ],
          "restrictedToUsername" : null,
          "contractNumber" : "100001",
          "accountNumber" : null,
          "orderNumber" : null,
          "consumed" : 5,
          "exported" : 0,
          "productName" : "EayunOS",
          "derivedProductName" : null,
          "branding" : [ ],
          "calculatedAttributes" : null,
          "type" : "NORMAL",
          "stacked" : false,
          "stackId" : null,
          "href" : "/pools/40288269476baff101476c2685da0004",
          "created" : "2014-07-25T06:12:49.754+0000",
          "updated" : "2014-07-25T06:12:49.754+0000",
          "sourceStackId" : null,
          "subscriptionId" : "40288269476baff101476c260cae0003",
          "sourceConsumer" : null,
          "subscriptionSubKey" : "master"
        } ]
        ```
25. 添加一个池到activationkey中
    * POST /activation_keys/40288269476baff101479f0a22c80135/pools/40288269476baff101476c2685da0004
    * DATA 为空("")
    * Response

        ```json
        {
          "id" : "40288269476baff101476c2685da0004",
          "owner" : {
            "id" : "40288269476baff101476c22c33d0000",
            "key" : "first",
            "displayName" : "First",
            "href" : "/owners/first"
          },
          "activeSubscription" : true,
          "sourceEntitlement" : null,
          "quantity" : 20,
          "startDate" : "2014-07-25T00:00:00.000+0000",
          "endDate" : "2014-12-31T00:00:00.000+0000",
          "productId" : "1406268596980",
          "derivedProductId" : null,
          "providedProducts" : [ ],
          "derivedProvidedProducts" : [ ],
          "attributes" : [ ],
          "productAttributes" : [ {
            "id" : "40288269476baff101476c2685db0005",
            "name" : "arch",
            "value" : "ALL",
            "productId" : "1406268596980",
            "created" : "2014-07-25T06:12:49.755+0000",
            "updated" : "2014-07-25T06:12:49.755+0000"
          } ],
          "derivedProductAttributes" : [ ],
          "restrictedToUsername" : null,
          "contractNumber" : "100001",
          "accountNumber" : null,
          "orderNumber" : null,
          "consumed" : 5,
          "exported" : 0,
          "productName" : "EayunOS",
          "derivedProductName" : null,
          "branding" : [ ],
          "calculatedAttributes" : null,
          "type" : "NORMAL",
          "stacked" : false,
          "stackId" : null,
          "href" : "/pools/40288269476baff101476c2685da0004",
          "created" : "2014-07-25T06:12:49.754+0000",
          "updated" : "2014-07-25T06:12:49.754+0000",
          "sourceStackId" : null,
          "subscriptionId" : "40288269476baff101476c260cae0003",
          "sourceConsumer" : null,
          "subscriptionSubKey" : "master"
        }
        ```

## 分析说明
1. 类似创建 content 和 product 之类的操作都只需要做一次，就可以分配到不同的 owner 与 environment 中了
2. subscription/pool 中只有 product 信息，product 中包含 content，content 发布到 environment 中，consumer 也必须注册到某个 environment 中，是否是通过 consumer 所在的 environment 中所包含的  content 来确定哪个 pool 能给该 consumer 消费的呢
3. 客户端能做的事情其实就只有注册和获得证书，其它的都应该是管理员来完成的，我们需要这么一个工具