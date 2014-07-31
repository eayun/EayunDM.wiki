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

* 示例：需要一个用户，该用户有新建用户的权限
 * 首先需要在 actions 表里添加一行数据，如

      |[ACTION_ID]|CREATE_USER|action to create a new user|
      ---|---|---
   代表了新建用户这个操作
 * 然后将这个操作与某一角色相关联（前提是该角色 ROLE_ID 已存在），通过向 roles_actions 表添加一行数据：

      |[ROLE_ID]|[ACTION_ID]|
      ---|---
 * 然后将该角色与某一用户相关联（前提是该用户 USER_ID 已存在），通过向 permissions 表添加一行数据：

      |[GUID]|[ROLE_ID]|[USER_ID]|[SYSTEM_ID]|
      ---|---|---|---
   [SYSTEM_ID]代表整个系统，产生的效果就是该用户能在全局范围内新建用户。

## 业务逻辑

* 产品经理可操作项
 * 在线模式：
   * 向 candlepin 添加 product，content，然后将他们关联
 * 离线模式
* 商务经理可操作项
 * 添加 owner，向 owner 添加 product 的 subscription，为 consumer 添加 subscription（pool） 的 entitlement
* 技术支持可操作项
 * 能够查询出 owner，consumer，subscription