## candlepin 代码分析
* candlepin 采用了 tomcat 作为 web server，而 candlepin 本身则作为一个 war 包部署在 tomcat 下。
* candlepin 使用了 javax.ws(JAX-WS) 作为 REST API 框架，这样可以把一个 java 类映射成一个 REST API 资源，把类中的方法映射成 REST API 方法。例如 Environment 这个资源：
 * 当通过 REST API 访问 environment 资源，如 GET /environments 时，JAX-WS 找到代码中定义了标注

      ```java
      @Path("/environments")
      ```
      的地方，在这里即 EnvironmentResource.java 中， 且对应了
      ```java
      @GET
      ```
      标注的方法
      ```java
      public List<Environment> getEnvironments() {
          return envCurator.listAll();
      }
      ```
      此时，该方法被执行，envCurator 从数据库中获得所有 environment 数据，并返回给 REST API 的客户端。
* candlepin 使用了 javax.persistence(JPA) 来将一个表示资源的 java 类映射到一个数据库的表，以 Environment.java 为例。
 * 在 Environment.java 中，

      ```java
      @Table(name = "cp_environment", uniqueConstraints = {@UniqueConstraint(columnNames = {"owner_id", "name"})})
      ```
      表示该类所对应的数据库表为 cp_environment, 且定义了 “owner_id” 和 “name” 列数据不能重复。类中属性的注解详见文档。

## candlepin 的业务逻辑
* 首先对 candlepin 中的各种 REST API 资源大致概括一下：
 * owner，许多资源的所有者，如 entitlement， activation key， subscription。一般可以理解为一个组织机构，即katello里的organization
 * product，一个产品，会关联多个 content，是 subscription 订阅的对象.
 * content，包含了具体订阅的资源，如pulp提供的yum repo，一个 content可能被多个 product 关联。
 * consumer， 是消费者，可以是组织机构里的一台机器，消费对象是 entitlement
 * entitlement，对某一 content 的使用授权的单位，用于被 consumer 消费。其实重要的就是 entitlement 关联了 consumer 可以访问 pool 下的 content 的证书。
 * subscription，在组织机构范围内对某一个产品（product）的订阅（购买），包含了订阅的期限，数量。但 consumer 消费订阅时 candlepin 一般使用 pool 来跟踪。
 * pool，分为以下几种：
  * normal pool：在一定程度上就是 subscription，与 subscription 的不同之处之一是它的 quantity 可能被其他因素影响（TODO），该池被组织机构内的 consumer 消费。、
  * TODO
 * environment，关联了多个 consumer，便于管理多个 consumer 的 entitlement，在需要给某一群 consumer 发布 content 时很有用。
* 一些重要的过程
 * promote content to environment：对应的是```EnvironmentResource -> promoteContent(...)```，该动作会将该 environment 中所有已经存在的与要发布的 content 有关的 entitlement （environment -> entitlement -> product -> content == promote content） 重新生成一遍。该请求会在 candlepin 后台创建一个 quartz 任务用于重新生成 entitlement。
 * bind entitlement to owner：对应```ConsumerResource -> bind(...)```该动作会使 consumer 消费（entitle）pool 资源。消费的形式为消耗 pool 中的 quantity，具体的消费计算策略见后。如果 quantity 没有超过，消费所做的动作为消费者（consumer）在所提供的的 pool 资源下 (或根据所提供的 products 匹配一个有所有这些 products 的 pool) 生成一个 entitlement，并将该entitlement 赋予 consumer。

## candlepin 里用户模型的实现
* 在 candlepin 中有四个关于用户模型的表：
    * cp_user：用户
    * cp_role：不是 角色，相当于一个 用户模板
    * cp_role_users：关联 用户 和 用户模板
    * cp_permission：关联 用户模板， owner 和 权限类型（可理解为角色）和 访问级别（access_level）
* 在 candlepin 中有两个概念：access level（访问级别） 和 permission type（权限类型），这在 cp_permission 表中有体现，代表了用户模板关联了某个 权限类型 和某种 访问级别
    * 访问级别 从小到大分为 NONE(0)，READ_ONLY(1)，CREATE(2)，ALL(3)。如果用户有对某资源的某一级访问权限，则他有对该资源有所有低于该访问级别的权限。
    * 权限类型 指的是能对某一 owner 下的哪些子资源（如 consumer，subsription，也可以是owner）做操作，access level 定义能对这些资源做什么操作
* 这样的话，用户，角色，权限模型在 candlepin 中的实现为：cp_user表（最终用户） <--> cp_role表（用户模板） <--> cp_permissions表(permission_type + access_level 定义了角色） <--> owner（范围）。
* 例：实现 kitty 用户只能能够查看 owner “owner1” 的 pool 信息
    * 创建 kitty 用户
    * 创建 owner1PoolViewer 用户模板
    * 关联 kitty 用户与 owner1PoolViewer
    * 确保 owner1 以存在
    * 添加一 permission，内容为 owner=owner1，permission_type=OWNER_POOLS（OWNER_POOLS 只允许对某一 owner 的 pool 或 subscription 资源做操作），role=owner1PoolViewer，access_level=READ_ONLY
* 如果创建的用户表 cp_user 中 superadmin 为 true，则上面的验证过程失效，直接允许