## 需求分析
还是得先弄明白想干嘛，所以又来个需求分析，因为[EayunDM需求分析](../EayunDM需求分析)里面只见需求没见分析，或者没进行更深入的分析，就给了几幅图...

在[EayunDM需求分析](../EayunDM需求分析)中，提出了现阶段面临的问题有 6 个明显的弊端（底下还另外加了一些没有明白指出/分类的潜在问题，对于那些暂不讨论）。6 个弊端之中，1 和 2 虽然有一定关联，但却是两个不同的问题，应该分开讨论；3 和 5 是类似的问题暂时可以归类在一起，4 和 6 虽然看起来不那么一样，但是因为相关程度比较大，暂时也放到一起讨论。

### 见招拆招
顺序打乱，从小往大说

1. 哪怕是最微小的问题，也需要以光盘的介质交付给用户
    * 这是产品组织方式的问题，而不是一个订阅工具/系统应该解决的问题，而且显然影响到了升级等相关工作（下一条） -- 改变产品的组织方式

2. 不能为用户及时的升级补丁程序，比如安全漏洞等
    * 用户不想升级或者没有关于升级的意识 -- 抱歉，无解
    * 用户想升级但是没有及时得到通知或者提示 -- 有更新时如何通知用户，或者直接整合到系统的升级程序之中（如果有的话）
    * 用户想升级并且得到提示，但是升级非常麻烦（见上面第一点，关联在这） -- 升级能否简化

3. 用户的部署环境，除实施工程师之外，其他人/部分一概不知 & 用户出现问题，技术支持无法第一时间摸清楚状况
    * 对用户部署环境没有记录 -- 抱歉，无解
    * 对用户部署环境进行了记录，但却没有系统化的组织 -- 如何进行系统化的组织，平台或者方式
    * 对用户部署环境进行了记录并且有非常系统化的组织方式，但却不能有效率地共享给其它需要的人 -- 参见下一点关于“信息孤岛”的问题（不止是共享，而是需要**有效率地**共享）

4. 项目部以最原始的方式(excel)来管理，无法得知服务级别/支持年限等情况 & 公司的各部门之间，彼此成为各自的信息孤岛
    * 没有记录服务级别/支持年限等情况 -- 加上这方面的记录（所以这不是问题）
    * 用 excel 表格也不一定不系统化，但多数情况下那会是常用的一群人，甚至是一个人的系统化 -- 如何**有效**共享信息
    * 各自都是信息孤岛 -- 需要一个统一的平台，使用统一的方式来进行工作

### 分析的结论以及需要的东西
上面分析了 6 个弊端及其原因以及相应的处理方式，可以看到事实上需要解决的问题有两个部分：

1. 对应上面分析的前两点，需要提供一个更方便的更新方式来简化升级的操作，以及一个有效的更新通知手段

    “客户端”，或者称作“外部展现”，**大致**对应[EayunDM需求分析](../EayunDM需求分析)中图 2 和图 3 的右边部分

2. 对应上面分析的后两点，需要提供一个内部进行信息共享的平台，以了解用户的信息以及产品使用的情况

    “服务器端”，或者称作“内部管理”，**大致**对应[EayunDM需求分析](../EayunDM需求分析)中图 2 和图 3 的左边部分

这两个问题需要结合的地方，也就是“**大致**对应”而不是完全对应的原因。前者，用户处获取的更新，必须是从某个位置(URL)获得，而这个位置的提供，虽然可以手写，但是理想的情况下，是在内部的流程中进行配置的。后者服务器处获得的用户信息及产品使用情况，虽然也可以手动添加，但是理想的情况下，是在外部的流程中进行提供的。这两个问题，就在这两个地方完成了结合。

继续深入，每个产品的更新方式可能有很大差异，但是更新通知，以及需要从网络上某个位置获取更新的大方式不会有变化。这样子就可以把 1 分成两个部分：**一个是更新方式的改进，这个需要对具体的产品进行分析，通用的模式可能并不适合所有产品，因此在本 wiki 页面中不再进行讨论**；**另一个是更新通知的获取，以及更新所在位置的获得，这都可以看作是使用某个（非管理功能）账户，往平台请求某类信息**。这样子，两个问题就能够在一个平台中得到解决。

## 平台的大致设计
首先认为这是一个信息管理系统/信息交流平台，主要功能就是信息的交流与共享。包括内部对用户信息（人/组织、名称、介绍人）的管理、对订阅信息（服务等级、支持年限）的管理、对产品信息（版本控制等）的管理，以及外部的用户对产品信息（已安装、可安装、可升级）的管理、对订阅信息（有效、过期）的管理。把内外的分界线再模糊一些，总结起来就是不同用户对不同信息的管理。

关于用户角色的设计来源自[这里](../EayunDM原型设计#关于用户角色及用户管理)。

* 超级用户可以做**任何事**（如果有的话，因为在这个模型中不一定需要超级用户）
* 决策者是否需要获得详细的信息？

### 信息的写入
首先区分一下各种信息可能的来源，即谁(who or which role)会往这个系统/平台中里面提交（包括但不限于新建、更新、删除）信息：

1. **用户的信息**（包括用户名，角色或者操作权限等）来自：
    * 外部的目录服务（如果采用 out-of-band 用户控制方式）
    * 对用户信息进行管理的（特殊）用户
    * 可以提交信息并进行新用户申请的用户（匿名用户、任意人等，申请则由上一个角色负责审核并通过）

2. **用户组织的信息**来自：
    * 商务经理
    * 对该组织拥有管理权限的最终用户

3. **产品的信息**（包括产品名称、产品版本、产品获得路径等）来自：
    * 产品经理（产品的更新通知则由系统自动完成，或者直接集成在更新方式中）

4. **订阅的信息**来自：
    * 商务经理
    * 最终用户（更新订阅池信息）

5. **用户部署环境的信息**来自：
    * 技术支持
    * 最终用户
    * 上面两者使用的机器人或者程序

### 信息的读取
然后区分一下各种信息的目的地，即谁会从这个系统中读取信息。如果信息需要由系统自动生成，则额外进行说明：

1. **用户的信息**去往：
    * 对用户信息进行管理的（特殊）用户
    * 技术支持
    * 局部，用户本身

2. **用户组织的信息**去往：
    * 对用户信息进行管理的（特殊）用户，因其需要对用户所在的组织进行管理
    * 商务经理
    * 技术支持
    * 局部，从属于该组织中的最终用户

3. **产品的信息**去往：
    * 产品经理
    * 商务经理，需要从产品生成订阅信息
    * 技术支持
    * 局部，最终用户

4. **订阅的信息**去往：
    * 商务经理，查看订阅状态
    * 技术支持，服务等级和订阅有效性的判断
    * 局部，最终用户，判断订阅是否仍然有效

5. **用户部署环境的信息**去往：
    * 技术支持
    * 局部，最终用户

6. **以上种种**去往：
    * 决策者，需要生成报表？

### 角色的设计和对应的权限

根据上面信息的来源和目的地，下面是大概的用户角色及其拥有的权限或者可能的操作，为了体现信息管理系统/信息交流平台的概念，尽量将操作/权限描述为对某种信息的某种操作（操作也简单局限/抽象为CRUD）：

1. 超级用户
    * 读取：任意信息
    * 写入：任意信息

2. 决策者
    * 读取：任意信息/或者对任意信息进行统计后的报表

3. 用户管理者：
    * 读取：用户信息、用户组织的信息
    * 写入：用户信息

4. 商务经理
    * 读取：用户组织的信息、产品信息、订阅信息
    * 写入：用户组织的信息，订阅信息

5. 产品经理
    * 读取：产品信息
    * 写入：产品信息

6. 技术支持
    * 读取：用户信息、用户组织的信息、订阅信息、产品信息、用户部署环境的信息
    * 写入：用户部署环境的信息

7. 最终用户
    * 读取（局部的）：用户信息、用户组织的信息、产品信息、订阅信息、部署环境的信息
    * 写入（局部的）：部署环境的信息、订阅信息（更新订阅池）

8. 最终用户申请者？
    * 写入：用户信息

### 一个典型的订阅流程
省略掉用户创建相关的流程。

1. 产品经理新建产品（写入产品信息）
2. 商务经理新建一个用户组织（写入用户组织信息）
3. 商务经理从产品信息中为某个用户组织新建订阅信息（读取产品信息，读取用户组织信息，写入订阅信息）
4. 最终用户注册某个系统/环境到系统中，加入某个用户组织（读取用户组织信息，写入部署环境信息）
5. 最终用户消费某个订阅（读取订阅池信息，读取部署环境信息，更新订阅池信息）
6. 最终用户获得订阅信息（读取订阅权利(entitlement)信息/证书）
7. 最终用户更新部署环境信息（写入部署环境信息）

到这里，如果不需要与用户系统进行额外的交流的话（假设通过所有用户登录到界面上完成所有操作），订阅平台的工作已经全部完成。

**我们所看到的 subscription-manager 完成的操作，不过是把其中的 4、5、6、7 四步，用命令行工具取代了用户登录到界面完成而已。**

### 对用户使用产品的限制
订阅系统的存在主要并不是为了限制用户对产品的使用（包括但不限于安装、升级、启动、停止），而是能够让用户对其当前所使用的产品（一个或者多个）有一个全面的概括性的了解，同时更好的和支持服务/售后服务等进行结合。但我们同时没有消灭对产品添加任何形式限制的可能。

1. 对安装/升级的限制

    承接上面的几个步骤之后，用户获得的订阅信息（订阅权利证书/entitlement）中包含有访问升级服务资源的相关认证信息。系统中的（自动）升级程序/包管理器运行时，自动往升级服务器上请求产品内容，过期则认证信息失效，不能够再使用。

2. 对使用的限制

    承接上面几个步骤之后，用户获得的 entitlement 中包含有产品使用的限制信息。产品中的程序运行时，自动检查该限制信息，以确定是否能够正常使用某功能。

原理是一致的，都是在订阅权利证书中包含有某种限制信息，程序运行时自动检查该限制信息，再判断操作是否能够继续执行。**但是，这里已经不是订阅平台的主要部分，需要协调的是从平台读取的订阅权利证书中关于限制信息的定义，写入方与读取方需要进行约定。**

## 实现过程
大致分以下几个步骤：

1. 平台搭建
    * 根据和后端 API 的协调，定义不同信息的类型（哪些内容需要展现（过滤），哪些内容需要从用户处获得之后提交给后端（补充））
    * 提供写入与读取不同信息的 API（向后端转发）
    * 收到请求 -> 判断合法性 -> 执行操作 -> 返回结果

2. 权限控制实现
    * 实现用户权限的模型（某范围内对某对象执行某操作）
    * 往前一步实现的 API 上加上用户权限控制的功能，即变成为：
    * 收到请求 -> 判断权限 -> 判断合法性 -> 执行操作 -> 返回结果

3. web 化（界面的实现）
    * 把上面的请求来源，从不知名的任意 HTTP 客户端来源转变成来自统一的 web 界面
    * **至此主要功能部分已经完成**，对订阅提供者来说可以查看到最终用户信息，对最终用户来说可以查看到订阅与产品的信息
    * **最终用户的界面与其它支持方式的结合？**（比如咨询电话的显示根据服务等级而不同、提交 bug 的优先级根据服务等级而不同）

4. 去 web 化（客户端的实现）
    * 把最终用户操作中比较耗费人力以及需要定时执行的部分，使用命令行工具自动化

5. 限制实现（不同程序的 hooks）
    * 往订阅权利信息中增加限制内容，修改具体程序机制，使其检查此部分信息再继续执行操作，或者使用此信息执行操作看是否成功
    * 例如升级限制，即是升级管理程序的 hook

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

## candlepin 里用户模型的实现
* 见 [candlepin_code_analysis](https://github.com/eayun/EayunDM/wiki/candlepin_code_analysis#candlepin-%E9%87%8C%E7%94%A8%E6%88%B7%E6%A8%A1%E5%9E%8B%E7%9A%84%E5%AE%9E%E7%8E%B0)

## DM 的设计细节
* 基本流程(最小化调用 API 的请求数据)
    * 产品经理创建 product：

          ```POST /products {"name":"randomProduct","multiplier":"1","attributes":[]}```

          multiplier 在创建 pool 时需要，会将该值与 subscription 的 quantity 相乘作为 pool 的 quantity
    * 商务经理创建 owner：

          ```POST /owners {"key":"randomOwner","displayName":"randomName"}```
    * 商务经理为owner创建product的subscription：

          ```POST /owners/randomOwner/subscriptions {"product":{"id":"1407413186647"},"quantity":"-1","startDate": "2014-07-15","endDate": "2014-12-31"}```

          quantity 为 0 或 -1 时为无限量
    * 实施工程师创建 consumer

          ```POST /consumers?owner=randomOwner {"name":"randomConsumer","type":"system","facts":{}}```
    * DM 需定时刷新 subscription（1.首次时创建 subscription 的 pool  2.检测 pool 的 consumed 是否超过 quantity，如果超过的话，candlepin 会默认从最新的 entitlement 开始清除，直到不超过为止）

          ```PUT /owners/randomOwner/subscriptions```
    * 消费 subscription

          ```POST /consumers/[randomConsumer_uuid]/entitlements?pool=[the_created_pool_id]```

          可以另指定 quntity 参数来一次性消费多少 quantity
    * 另 rhsmcertd 需要定时从 candlepin 获取 entitlements 来获得最新的 entitlement 列表，这样清除 entitlement 机制才能生效
* 用户模型实现： 由于 candlepin 的用户角色是限制在 owner 层面，而且用户角色写死在了 java 代码里，已实现的角色粒度太粗，还不能满足我们的要求，且以后需要改的话很不灵活，所以需要 DM 自己实现一套用户权限机制。
    * 向 actions 表中添加如下

      |id|name|desc|
      ---|---|---
      |1|read consumer|right to read consumer|
      |2|write consumer|right to write consumer|
      |3|read owner|right to read owner|
      |4|write owner|right to write owner|
      |5|read entitlement|right to read entitlement|
      |6|write entitlement|right to write entitlement|
      |7|read user|right to read user|
      |8|write user|right to write user|
      |9|read product|right to read product|
      |10|write product|right to write product|
      |11|read subscription|right to read subscription|
      |12|write subscription|right to write subscription|
      |13|update pool|right to update a subscription pool|
    * 向 roles 表中添加如下

      |id|name|desc|
      ---|---|---
      |1|superuser|rw everything|
      |2|reporter|read everything|
      |3|product manager|rw product|
      |4|user manager|rw user|
      |5|business manager|rw owner and subscription & read product|
      |6|technical support|read user,owner,subscription,product,consumer & write consumer|
      |7|end user|read user,owner,product,subscription,consumer & write consumer & update subscription pool|
    * 向 roles_actions 表中添加如下(action_id 的内容写在一起了，是否得考虑 role 的继承？)

      |role_id|action_id|
      ---|---
      |1|for id in actions|
      |2|1,3,5,7,9,11|
      |3|9,10|
      |4|7,8|
      |5|3,4,9,11,12|
      |6|1,2,3,7,9,11|
      |7|1,2,3,7,9,11,13|
    * 假定在 permissions 表中，resource_id 的 uuid 值为全 0 时代表 system
* 判断权限
    * 输入：
        * 所要操作的对象 resource_id（owner，consumer，etc）
        * 操作类型 action(id)（read xxx，write xxx，update pool，etc）
        * 登录的用户 user(id)
    * 判断：
        * 从 permissions 表中查找 user（user_id） 在对象（resource_id）上的所有 role（role_id），并遍历
        * 根据 roles_actions 表，如果找到某一 role 中包含 输入的 action，则允许操作
        * 如果在所有的 role 中都找不到，则不允许操作

## 业务逻辑
* 设计的 UI 暂只关注内容，不关注样式，而且会经常改动
* 系统中最初将有 6 种角色：产品经理，商务经理，技术支持，实施工程师，研发部，超级用户
    * 产品经理可操作项
        * 当有新的产品发布时，向 candlepin 添加 product，用于记录产品商务层面的信息

          ![](https://github.com/walteryang47/walteryang47.github.io/blob/master/tmpimg/product.png)
        * 将所需的 content 关联到 product

          ![](https://github.com/walteryang47/walteryang47.github.io/blob/master/tmpimg/contentProduct.png)
    * 商务经理可操作项
        * 当有新的客户购买产品，则添加 owner(客户)

          ![](https://github.com/walteryang47/walteryang47.github.io/blob/master/tmpimg/owner.png)
          ![](https://github.com/walteryang47/walteryang47.github.io/blob/master/tmpimg/ownerDetail.png)
        * 根据客户购买产品（合同）的具体的量，向 owner 添加 product 的 subscription，并创建该 subscription 的 pool（DM 或 candlepin 自动创建，目前可以一个 subscription 对应一个 pool）

          ![](https://github.com/walteryang47/walteryang47.github.io/blob/master/tmpimg/subscription.png)
    * 技术支持可操作项
        * 当用户出现问题，技术支持能够查询出对应 owner 下的 consumer 信息，包括它的 entitlement，installed product，etc

          ![](https://github.com/walteryang47/walteryang47.github.io/blob/master/tmpimg/consumer.png)
    * 实施工程师可操作项
        * 能够查询出 pool 信息
        * 能够查询出对应 owner 的 activation key，以及每个 key 所绑定的 pool
        * 实施工程师利用 subscription-manager 和 所需的用户名密码，访问 candlepin 以注册 consumer
    * 研发部可操作项
        * 添加 content，以添加该产品所对应的软件实体信息

          ![](https://github.com/walteryang47/walteryang47.github.io/blob/master/tmpimg/content.png)
    * 超级用户可操作项
        * 任何操作