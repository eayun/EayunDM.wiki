# EayunDM 管理系统

本文打算采用画草图-->讨论-->总结-->敲定的方式来做原型设计，

## 登录界面
这个一定要给人不爽的感觉。采用开源的设计框架[Patternfly](https://www.patternfly.org/)

![login](http://img3.douban.com/view/status/raw/public/9d33fd3627aeb24.jpg)

## 关于用户角色及用户管理

  用户角色目前应区分为六类，分别是：超级用户、产品经理、商务经理、技术支持、最终用户、以及决策者，下面就其职责和权限一一说明：
  * 超级用户，拥有一切权限，有公司的CTO掌握密码，当然，其最主要的任务就是赋予和撤除下面用户。
  * 产品经理，可以定义产品，即添加有质量控制部门提供的仓库地址。
  * 商务经理，有添加最终用户，添加最终用户信息，为最终用户生成证书，查看最终用户的证书，以及批准来自技术支持和最终用户的申请的权限。
  * 技术支持，可以查看最终用户的信息，以及帮助最终用户申请证书，
  * 最终用户，可以查看自己的产品信息，购买的证书，服务有效期限，也可以提出申请。（/usr/sbin/nologin）
  * 决策者， 可以查看整个季度的产品卖出情况。
  
### 关于用户管理
  可以暂不支持用户注册，统一由超级用户分配。
  1. 新建用户，如下面草图：

![new user add](http://img5.douban.com/view/status/raw/public/9721b4d9c563a29.jpg)
  
  2. 用户角色详细信息(亦可作为用户的profile)

  ![user detail](http://img5.douban.com/view/status/raw/public/661f3800cfc9cd9.jpg)

  3. 为用户赋予角色

![role add](http://img3.douban.com/view/status/raw/public/a2c735e315316eb.jpg) 
 
### 关于产品经理可操作项
  1. 最终用户购买的是在线模式：
 
![online product](http://img5.douban.com/view/status/raw/public/bf39f1a9b322879.jpg)
     
 建立仓库的界面：

![create repoistries](http://img3.douban.com/view/status/raw/public/ec0c74a2ea9bc3a.jpg) 
  
  2. 最终用户购买的是离线模式：
     离线模式其实就是发布一个介质，通常是一个iso文件。

  ![offline new product](http://img3.douban.com/view/status/raw/public/6258efd813d6891.jpg)
 
 添加iso的界面：

 ![add iso url](http://img3.douban.com/view/status/raw/public/d793ccf21c8d2fa.jpg)

### 关于商务经理可操作项
  商务主要的其实是控制，颁发授权，以证书的形式：

![business create new customer](http://img3.douban.com/view/status/raw/public/ffccc1423edc36c.jpg)


### 关于技术支持可操作项
  这个可能更多的是用于以接口的方式抛出到技术支持那边的ticket系统，当然在这里查看也没有什么问题。

 ![support & service](http://img3.douban.com/view/status/raw/public/9550aa28cd9dd24.jpg)

### 决策者
  这个更多的是给公司的商务高层看的数据报表，由于candlepin的项目中有一个子项目[gutterball](https://github.com/candlepin/gutterball) 实现了类似的想法，在研究清楚这个项目的具体工作之后，我们再决定下一步，不负责任的推测的话，应该需要做一些数据可视化的东西。


***


# subscription manager 增强功能
  离线模式下，sm需要根据自身收集的信息，和拿到的证书做比较，然后搞一些小动作。。
 ## 离线模式下需要对用户的使用
 1. 过期
 2. cpu/mem和上报的不一致
 3. 切换到其它机器
