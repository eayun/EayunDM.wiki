## 关于用户与权限部分的详细设计

* 数据库结构如下：（设计参考了 ovirt 的用户权限的数据库设计思想）
 * users 表：包括了用户的信息

   |id|username|email|password|
   ---|---|---|---
 * roles 表：包括了系统内所有的角色

   |id|name|desc|
   ---|---|---
 * actions 表：定义了系统中所有的操作

   |id|name|desc|
   ---|---|---
 * roles_actions 表：描述了什么角色能够允许什么样的操作

   |role_id|action_id|
   ---|---
 * permissions 表：定义了给什么用户在什么资源下分配什么角色

   |id|role_id|user_id|resource_id|
   ---|---|---|---
   ||||代表了各种资源的id，如 consumer，owner，product|

## 业务逻辑

* 产品经理可操作项
 * 在线模式：
   * 向 candlepin 添加 product，content，然后将他们关联
 * 离线模式
* 商务经理可操作项
 * 添加 owner，向 owner 添加 product 的 subscription，为 consumer 添加 subscription（pool） 的 entitlement
* 技术支持可操作项
 * 能够查询出 owner，consumer，subscription