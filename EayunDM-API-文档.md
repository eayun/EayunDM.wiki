## EayunDM API 文档

### EayunDM 中的概念

**逻辑结构**

![](https://cloud.githubusercontent.com/assets/7271300/12220794/5d490dba-b7bb-11e5-892d-42bd96f3984a.png)

* **Owner:** 代表一个客户的信息，表示已经购买了产品（EayunOS）的客户组织
* **Consumer:** 代表客户安装的我们的产品（EayunOS）的系统环境
* **Content:** 代表提供产品软件的安装包或更新包的 yum 软件源的连接信息，yum 软件源会由公司内部开发人员提供并维护
* **Product:** 一组 yum 软件源的连接信息的集合，由我公司相关人员（待定）定义，通常可以作为一个单独的产品功能模块提供给客户（Owner）购买（订阅）和安装。
* **Subscription** 代表客户对产品的订阅，一个订阅包含客户可以安装什么产品，以及可以安装多少份该产品，还该产品的使用期限。一个订阅作用在该客户（Owner）下的所有 Consumer 中