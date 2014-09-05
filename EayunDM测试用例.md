## 用户管理者和超级用户
用户管理者的操作只有管理用户，能够操作的对象为用户、角色、操作，包括新建/查看/删除用户，对于角色和操作，只能进行查看，不能进行增删，而唯一对角色和操作具有增删权限的，在本系统中只有超级管理员。
* 用户管理者创建一个完整用户的流程如下：
    * 1) 创建用户角色：ROLE_ID、ROLE
    * 2) 创建操作：ACTION_ID、ACTION
    * 3) 操作与角色关联：ROLE_ID、ACTION_ID
    * 4) 创建用户：USER_ID、USER
    * 5) 用户与角色关联：GUID、ROLE_ID、USER_ID


    |编号|测试目的|测试步骤|预期结果|
    ---|---|---|---
    |1|创建用户角色|<ol><li>点击user management标签中的Roles </li><li>点击New role</li><li>输入name和description(可选)，点击create</li></ol>|<ol><li>创建成功，在侧栏中显示新建的角色名称</li></ol><br />非愉快路径：<ol><li>如果name为空，点击create，应有提示，且不能创建成功。</li><li>如果输入的name已经存在，提示重新创建</li><ol>|
    |2|创建操作|<ol><li>点击user management标签中的Operations</li><li>点击New operation</li><li>输入name，action name，resource class，description(可选)，点击create</li><ol>|<ol><li>创建成功，侧栏中显示新建的operation的名称</li></ol><br />非愉快路径：<ul><li>**name:**</li></ul><ol><li>如果name为空，点击create，应有提示，且不能创建成功。（数据库中name是否允许为空？）</li><li>如果输入的name已经存在，提示重新创建</li><li>输入非法字符如*？#等，应有提示，且不能创建成功</li><li>字符串长度的限制：如果超出限制，是否不允许输入，或有相关提示</li></ol><ul><li>**action name:***</ul></li><ol><li>action name为空，应有提示，且不能创建成功（如果action name允许为空，则没有这一项）</li></ol><ul><li>**resource class:**</ul></li><ol><li>resource class为空，应有提示，且不能创建成功（如果resource class允许为空，则没有这一项）</li><li>填写的resource不在现有列表中，应有提示，且不能创建成功</li></ol>|
    |3|为角色填加相应的操作|<ol><li>点击user management标签中的Roles，点击需要填加操作的角色名称</li><li>点击include operation</li><li>在下拉列表中选择需要填加的操作，点击include this operation</li><ol>|<ol><li>关联操作成功</li><li>页面转回Roles detail列表，显示新填加的操作</li></ol><br />非愉快路径：<ol><li>所选择的操作已经在该角色的Roles detail列表里（其实如果角色已经包含某个操作，这个操作就不应该列在下拉列表里），应有提示，让用户重新选择，或允许返回（提供返回按钮）</li><li>为了不允许角色权限的混乱，是否限制了角色所能包含的操作个数？或者权限等级？</li></ol>|
    |4|创建用户|<ol><li>点击user management标签中的User</li><li>点击New User</li><li>输入email，password，confirm password，点击create</li></ol>|<ol><li>创建成功，在侧栏中显示新建的用户</li></ol><br />非愉快路径：<ol><li>用户已经存在数据库中（使用了相同的email），应有提示，且不能创建成功</li><li>email或password为空，应有提示，并且不能创建</li><li>email为无效（包括非法字符和不存在的邮箱地址），应有相关提示，不能创建成功，允许用户修改或提供返回按钮放弃创建</li><li>密码过短，提示用户密码长度</li><li>两次密码输入不一致，应有相关提示</li></ol>|
    |5|为用户赋予角色|<ol><li>点击user management标签中的User，点击需要赋予的用户的email</li><li>进入User details页面，点击Add permission，在role的下拉列表中选择需要赋予的用户角色，点击New permission按钮</li></ol>|<ol><li>赋予角色成功</li><li>页面转回User details页面，显示新赋予的角色</li></ol><br />非愉快路径：<ol><li>所选择的角色已经被赋予给该用户（其实如果已经被赋予，这个角色就不应该列在下拉列表里），应有提示，让用户重新选择</li></ol>|

* 以上是创建用户的过程，修改相关信息的测试与创建类似，就不再赘述。
* 操作、角色、用户的删除：操作、角色、用户这三个对象只是通过关联，来使得某个用户具有某些权限，所以，它们的删除应该是相互独立的，即：删除其中的某一个对象，其他对象都不应该被删除。而操作、角色、用户之间的相互关联也是可以独立删除的。
    
    |编号|测试目的|测试步骤|预期结果|
    ---|---|---|---
    |1|删除users|<ol><li>点击User management标签下的users</li><li>在侧栏点击某个需要删除的owner，在显示信息处点击Delete this user</li></ol>|<ol><li>owner成功删除，在侧栏中不再显示用户的名称（邮箱）</li><li>在User management的roles和operations的标签中，原本该owner所关联的roles和operations依旧存在</li></ol>|
    |2|取消关联roles到users中|<ol><li>点击User management标签下的user</li><li>在侧栏中点击某个需要与roles取消关联的user，在显示信息处的permissions列表中，点击需要取消关联的roles后的delete按钮</li></ol>|<ol><li>取消关联成功，user的permission列表中不再显示该角色</li><li>该user不再具有这个roles的权限</li><li>在User management的roles标签中，该角色依旧存在于侧栏中，意味着它没有被删除</li></ol>|
    |3|删除roles|<ol><li>点击User management标签下的roles</li><li>在侧栏点击某个需要删除的roles，在显示信息处点击Delete this role</li></ol>|<ol><li>该role成功被删除，在侧栏中不再显示该角色</li><li>关联了该role的用户的permission列表中不再显示该role，即不再具有该role的权限</li><li>在User management的operations的标签中，原本与该roles关联的operations依旧存在</li></ol>|
    |4|取消关联operations到roles中|<ol><li>点击User management标签下的roles</li><li>在侧栏中点击某个需要与operation取消关联的roles，在显示信息处的Included operations列表中，点击需要取消关联的operations后的delete按钮</li></ol>|<ol><li>取消关联成功，roles的Included operations列表中不再显示该操作</li><li>包含这个角色的用户不再具有该操作的权限</li><li>在User management的operations标签中，该操作依旧存在于侧栏中，意味着它没有被删除</li></ol>|
    |5|删除operations|<ol><li>点击User management标签下的operations</li><li>在侧栏中点击需要删除的operations，在显示信息处点击Delete this operation</li></ol>|<ol><li>该operation被删除成功，在侧栏中不再显示该操作</li><li>关联了该operation的角色的Included operations列表中不再显示该operation，即不再具有进行该操作的权限</li></ol>|

## 产品经理
产品经理的任务是创建product

* 创建product

    |编号|测试目的|测试步骤|预期结果|
    ---|---|---|---
    |1|创建product|<ol><li>点击products标签</li><li>在新建框中填写name，multiplier，url，点击create</li></ol>|<ol><li>创建成功，侧栏中显示新建的product的name</li></ol><br />非愉快路径：<ol><li>name为空，创建不成功，应有相应的提示</li><li>multiplier允许为空，不填则取默认值1</li><li>url。。。</li></ol>
    |2|删除product|<ol><li>点击products标签</li><li>在侧栏选择某个需要删除的产品，点击delete this product按钮</li></ol>|<ol><li>如果没有任何owner订阅了这个产品，则能删除成功，侧栏中不会显示这个product的名称</li><li>如果有owner订阅了这个产品，则不能删除成功，应该有相关提示</li></ol>|

* 创建content

    |编号|测试目的|测试步骤|预期结果|
    ---|---|---|---
    |1|创建content|<ol><li>点击contents标签</li><li>在新建框中填写Name，Label，Contenturl，选择Type和Vendor，点击create按钮</li></ol>|<ol><li>创建content成功，new content收起，在侧栏显示新建的content的名称（Name）</li><li>在products标签中，选择某个产品，点击展开Attach content，下拉列表中可以显示刚才新建的content的名称，如果附加，能够附加成功</li></ol><br />非愉快路径：<ol><li>Name，Label中的其中一个为空，则不能成功创建，应有相关提示</li><li>Contenturl格式不正确，如：有非法字符？*#等，不能创建成功，应有相关提示</li><li>填写的Label如果是已有content的label，则不能创建成功（label应该是唯一的），应有相关提示</li><li>。。。</li></ol>|
    |2|删除content|<ol><li>点击顶部的contents标签</li><li>在侧栏中选择需要删除的content，点击delete this content</li></ol>|<ol><li>content成功删除</li><li>侧栏中不会示这个content</li></ol>|

* 给product附加content

    |编号|测试目的|测试步骤|预期结果|
    ---|---|---|---
    |1|给product附加content|<ol><li>点击products标签，在侧栏中点击将被附加的product，切换到content标签中</li><li>在Attach content的下拉列表中选择附加的content，点击attach</li></ol>|<ol><li>附加content成功，在页面列表中显示附加后的相关信息</li><li>Attach content的下拉列表中应该不出现已经被附加的content（为了避免被重复附加）</li></ol><br />非愉快路径：<ol><li>Attach content的下拉列表中为空时，点击附加，则附加不成功，应有相关提示（或可附加的content列表为空时，则不出现attach content的功能）</li></ol>|
    |2|分离content|<ol><li>点击products标签，在侧栏中点击将被附加的product，切换到content标签中</li><li>点击列表中的detach图标，弹框提示后点击确定</li></ol>|<ol><li>分离成功，该content在列表中显示</li><li>在Attach content的下拉列表中重新出现该content（如果原本没有attach content的功能显示，则此时应该显示attach content的功能）</li><li>弹框提示时，用户选择取消，则detach操作取消，不做任何操作</li></ol>|

* 产品经理的可操作项只有产品相关的操作，所以，对于产品经理来说，owner标签是不可用的，点击后会提示错误或转到403页面。

## 商务经理
商务经理主要负责创建owner，并为owner创建product的subscription。能够执行该操作的前提是：product已经创建好，即存在至少一个product。
* 创建owner

    |编号|测试目的|测试步骤|预期结果|
    ---|---|---|---
    |1|创建owner|<ol><li>点击owners标签中</li><li>在新建框中输入Key，Displayname，Contentprefix，点击create</li><ol>|<ol><li>创建成功，能在侧栏显示新创建的owner的信息</li></ol><br />非愉快路径：<ol><li>key为空，点击create，owner不能创建成功，应有提示，等待用户输入或提供返回按钮允许用户放弃创建（其中Displayname，Contentprefix在创建时允许为空，Displayname默认与key相同，Contentprefix默认为/owner/$key/）</li><li>输入非法字符（如*?#等），不允许创建，应有相关提示</li><li>输入长度问题，超过定义长度，应该不允许继续输入，或在点击create时有相应的提示，且不能创建成功</li></ol>|
    |2|删除owner（由于目前没有对owner加任何的限制，在删除owner后会将所有相关信息删除，**请务必谨慎**）|<ol><li>点击owners标签</li><li>在侧栏选择某个需要删除的owner，点击delete this owner</li></ol>|<ol><li>owner成功删除</li><li>侧栏中不再显示该owner，所以不能显示subscription和consumer的信息（实际上这些信息已经被删除）</li><li>（如果该owner注册了consumer的话）在subscription-manager使用命令subscription-manager list --available --all，提示这个组织已经被删除，不能显示相关信息</li><li>此时由于没有到刷新的时间，consumer上还注册着这个owner的信息，使用subscription-manager register命令，会提示这个系统已经被注册</li><li>使用subscription-manager unregister命令，会提示这个组织已经被删除，命令执行不成功</li><li>到了定期刷新的时间，则该consumer会自动被取消注册</li><li>如果未到刷新时间，使用命令subscription-manager clean会清除当前订阅的所有数据，此时系统可以恢复正常</li></ol>|

* 创建subscription

    |编号|测试目的|测试步骤|预期结果|
    ---|---|---|---
    |1|创建subscription|<ol><li>点击owners标签中的某个owner，切换到subscriptions标签中</li><li>点击展开new subscription（如果当前没有subscription，则该新建框是默认展开的），输入quantity，contract number，选择对应的product，validity日期，点击create</li></ol>|<ol><li>成功创建subscription， 创建成功后返回subscription的列表，显示新建的subscription</li><li>通常情况下quantity应该大于0，如果输入数字为0或-1，则表示该产品的使用为无限量</li></ol><br />非愉快路径：<ul><li>quantity:</li></ul><ol><li>quantity为空，不能创建成功，应有相应提示</li><li>quantity处填写非数字，不允许创建，必须为数字，应有相关提示</li><li>quantity填写的数字为-1以外的负数，则提示用户-1表示无限量，询问是否改为-1，否则允许创建（如果默认负数为无限量，则该测试可以通过）</li><li>quantity填写为小数，不能创建成功，应有提示</li></ol><ul><li>validity:</li></ul><ol><li>起始日期小于今天（即日期是过去时间），不允许创建（至少是今天）</li><li>结束日期小于或等于起始日期，应有相关提示，不能创建成功</li></ol>|
    |2|删除subscription|<ol><li>点击owners标签，在侧栏选择要删除subscription的owner</li><li>切换到subscription标签下，在subscription的表格末尾点击delete按钮</li></ol>|<ol><li>subscription被删除，在表格中不显示</li><li>consumer标签中（如果注册了consumer并且消费了entitlement的话）的entitlementCount减1</li><li>在consumer上使用命令subscription-manager list --available --all，不能显示可用的pool</li><li>subscription**到期刷新后**，在consumer上使用命令subscription-manager list --consumed，不能列出曾经消费过的entitlement</li></ol>|

* 商务经理的可写入的信息包括组织用户的信息和订阅信息，测试用例如上，但是可读取的信息除了以上列出的信息外，还能读取产品信息，测试用例如下：

    |编号|测试目的|测试步骤|预期结果|
    ---|---|---|---
    |1|商务经理查看产品信息|<ol><li>点击products标签</li><li>在侧栏选择某个需要查看的产品</li></ol>|<ol><li>product的新建框处于不可用的状态</li><li>product的标签处于overview处，能够查看该产品的信息</li><li>product标签下的content处于不可用的状态</li></ol>|

* 商务经理能够查看product的信息，但是不能查看content的信息，所以顶部的content标签也处于不可用的状态，点击会有相关提示或转到403页面。

## 技术支持
* 当用户出现问题时，技术支持可以查询相关信息，以做出相应的解决。
* 技术支持可以查询owner下的consumer，包括entitlement，已安装的产品等等，另外，还能查看产品信息。

    |编号|测试目的|测试步骤|预期结果|
    ---|---|---|---
    |1|查看owner信息|点击owners标签，在侧栏选择某个需要查看的owner|<ol><li>owner的新建框处于不可用的状态</li><li>owner下的标签处于overview处，能够查看到这个owner的详细信息</li></ol>|
    |2|查看subscription信息|<ol><li>点击owners标签，在侧栏选择某个需要查看的owner</li><li>点击subscriptions标签</li></ol>|<ol><li>subscription的新建框处于不可用的状态</li><li>能够看到该owner下的subcription的相关信息</li><li>delete按钮处于不可用状态</li></ol>|
    |3|查看consumer信息|<ol><li>点击owners标签，在侧栏选择某个需要查看的owner</li><li>点击consumer标签</li></ol>|<ol><li>可以查看consumer的id，名称，状态，已消费entitlement的数量等信息</li><li>点击entitlementCount的详情按钮，可以查看该consumer消费了哪个entitlement</li><li>点击详细中的按钮，可以查看该consumer的机器信息，包括已安装产品，cpu，系统，网络，虚拟机等信息</li></ol>|
    |4|查看product信息|点击product标签，在侧栏选择某个需要查看的product|<ol><li>product的新建框处于不可用的状态</li><li>product下的标签处于overview处，能够查看这个product的信息</li><li>product下的content标签处于不可用的状态</li></ol>|

* 技术支持不能查看content，所以顶部的content标签处于不可用的状态，点击会有相关提示或转到403页面。
    

## EayunDM客户端
EayunDM的客户端，实际上就是subscription-manager。该客户端的使用是由技术支持来完成的，与EayunDM结合来使用，流程如下：
* 1. 通过EayunDM新建一个owner（由商务经理完成）
* 2. 为这个owner创建一个订阅，即subscription（前提是产品经理已经创建了产品，能够订阅，该步骤由商务经理完成）
* 3. 使用subscription-manager注册这个owner，使用几台台客户机来注册这个owner，就相当于这个owner有几个consumer
* 4. 列出这个owner可用的所有订阅
* 5. 为客户机（即该consumer）附加一个订阅（通过列出可用订阅的pool的id来附加）
* 6. 附加成功，相当于消费一个entitlement


根据这个流程，测试用例如下：
* 使用subscription-manager

    |编号|测试目的|测试步骤|预期结果|
    ---|---|---|---
    |1|创建owner|上面已有相关测试用例||
    |2|创建subscription|上面已有相关测试用例||
    |3|注册到owner|在安装了subscription-manager的客户机上执行该命令：subscription-manager register --org=nonono --username=nonono|<ol><li>提示已使用$ID注册该系统</li><li>在EayunDM的owners标签中，nonono这个owner的consumer标签下列出一个consumer，该consumer就是这个客户机</li><li>由于当前未附加订阅（或者说未消费订阅），entitlementCount的值为0</li><li>点击EayunDM中的详情，可以看到这个客户机的CPU信息、系统信息和网络信息</li></ol>|
    |4|列出owner的可用订阅|在consumer上执行命令：subscription-manager list --available --all|<ol><li>列出为这个owner所创建的subscription的池的信息，且只列出没有被这个客户机消费过的池的信息</li><li>如果池中的quantity=0，说明已经没有可用订阅，不应该出现在列表中</li></ol>|
    |5|为客户机附加一个订阅|在consumer上执行命令：subscription-manager attach --pool=$pool_id|<ol><li>提示成功附加一个订阅：</li><li>EayunDM中owner的consumer标签中，这个consumer的entitlementCount的值增加1</li><li>执行命令subscription-manager list --available --all，不会再列出这个被消费过的订阅的信息</li></ol>|
    |6|查看subscription的信息是否正确|<ol><li>准备另一台安装了subscription-manager的客户机，注册这个owner（nonono）</li><li>执行命令subscription-manager list --available --all</li></ol>|<ol><li>能够成功注册，EayunDM中的consumer列表中多了一个consumer的信息</li><li>列出来的可用订阅中，由于被上一个consumer消费了一个entitlement，因此subscription-manager上的可用数值减少1</li></ol>|
    |7|当可用的subscription为0时|<ol><li>在测试环境中，可以创建一个quantity=1的订阅</li><li>为consumer1附加这个订阅</li><li>在consumer2上执行subscription-manager list --available --all</li></ol>|<ol><li>consumer1成功消费一个entitlement</li><li>consumer2列出的可用订阅中，没有这个订阅，因为quantity=0</li></ol>|

* 当consumer由于某些原因需要重装系统，如何再次连接到EayunDM中：

    |编号|测试目的|测试步骤|预期结果|
    ---|---|---|---
    |1|consumer重装后，再次连接到EayunDM中|<ol><li>重装consumer</li><li>按照以上步骤安装subscription-manager</li><li>使用命令subscription-manager register --consumerid=$consumerid，重新注册该consumer</li></ol>|<ol><li>注册成功</li><li>在EayunDM中会更新Last Checkin的时间</li><li>使用命令subscription-manager list --consumed，可以看到原先该consumer消费的entitlement，证明consumer已经成功重新连接</li></ol>|

* 是subscription去连接candlepin，而不是candlepin去连接subscription，所以rhsmcertd服务启动了才能与EayunDM进行连接，因此重装过程中，EayunDM中的信息不会发生改变，也不会更新。