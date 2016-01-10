## EayunDM API 文档

### EayunDM 后台介绍

**EayunDM 后台的逻辑结构**

![](https://cloud.githubusercontent.com/assets/7271300/12220794/5d490dba-b7bb-11e5-892d-42bd96f3984a.png)

* **Owner:** 代表一个客户的信息，表示已经购买了产品（EayunOS）的客户组织
* **Consumer:** 代表客户安装的我们的产品（EayunOS）的系统环境
* **Content:** 代表提供产品软件的安装包或更新包的 yum 软件源的连接信息，yum 软件源会由公司内部开发人员提供并维护
* **Product:** 一组 yum 软件源的连接信息的集合，由我公司相关人员（待定）定义，通常可以作为一个单独的产品功能模块提供给客户（Owner）购买（订阅）和安装。
* **Subscription** 代表客户对产品的订阅，一个订阅包含客户可以安装什么产品，以及可以安装多少份该产品，还该产品的使用期限。对于一个客户（Owner）的一个订阅（Subscription），该客户下的所有 Consumer 均可使用该订阅，一直到该订阅被消耗完

**EayunDM 后台已经实现的功能**

* Owner & Consumer & Content & Product & Subscription 的增删改查的 REST API 实现

**EayunDM 前端需要实现的功能**

* Owner & Consumer & Content & Product & Subscription 的增删改查的用户界面（UI）实现
* 用户、角色以及权限的数据库和逻辑功能实现

### EayunDM 后台的 REST API 使用方法

以下均以 curl 示例使用方法，且

* API 入口 url 为 http://127.0.0.1:8080/candlepin
* 用户名 & 密码为 admin admin
* 发送以及接收的数据均为 json 格式

**Owner**

* 增： 由以下几个 API 请求组成
  * ```curl -X POST -H "Content-type: application/json" -u admin:admin http://127.0.0.1:8080/candlepin/owners -d '{"key": "first", "displayName": "First", "contentPrefix": "/first"}'```

    |属性名|释义|
    |---|---|
    |key|客户的产品环境（Consumer）注册 Owner 所使用的标识 id（该过程由 EayunDM 客户端实现，不在 EayunDM 前端，但需要在前端输入该值）|
    |displayName|界面显示名称|
    |contentPrefix|默认在 key 前加 '/' 即可|