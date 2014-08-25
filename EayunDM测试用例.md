## 用户管理者
用户管理者的操作只有管理用户，能够操作的对象为用户、角色、操作，能够做的操作包括：创建、修改、删除、查看。
* 用户管理者创建一个完整用户的流程如下：
    * 1) 创建用户角色：ROLE_ID、ROLE
    * 2) 创建操作：ACTION_ID、ACTION
    * 3) 操作与角色关联：ROLE_ID、ACTION_ID
    * 4) 创建用户：USER_ID、USER
    * 5) 用户与角色关联：GUID、ROLE_ID、USER_ID


    |编号|测试目的|测试步骤|预期结果|
    ---|---|---|---
    |1|创建用户角色|<ol><li>点击user management标签中的Roles </li><li>点击New role</li><li>输入name和description(可选)，点击create</li></ol>|<ol><li>创建成功，在侧栏中显示新建的角色名称</li></ol><br />非愉快路径：<ol><li>如果name为空，点击create，应有提示，且不能创建成功。</li><li>如果输入的name已经存在，提示重新创建，应提供返回按钮，允许用户放弃新建</li><ol>|
    |2|创建操作|<ol><li>点击user management标签中的Operations</li><li>点击New operation</li><li>输入name，action name，resource class，description(可选)，点击create</li><ol>|<ol><li>创建成功，侧栏中显示新建的operation的名称</li></ol><br />非愉快路径：<ul><li>**name:**</li></ul><ol><li>如果name为空，点击create，应有提示，且不能创建成功。（数据库中name是否允许为空？）</li><li>如果输入的name已经存在，提示重新创建，并提供返回按钮，允许用户放弃新建</li><li>输入非法字符如*？#等，应有提示，且不能创建成功</li><li>字符串长度的限制：如果超出限制，是否不允许输入，或有相关提示</li></ol><ul><li>**action name:***</ul></li><ol><li>action name为空，应有提示，且不能创建成功（如果action name允许为空，则没有这一项）</li></ol><ul><li>**resource class:**</ul></li><ol><li>resource class为空，应有提示，且不能创建成功（如果resource class允许为空，则没有这一项）</li><li>填写的resource不在现有列表中，应有提示，且不能创建成功</li></ol>|
    |3|为角色填加相应的操作|<ol><li>点击user management标签中的Roles，点击需要填加操作的角色名称</li><li>点击include operation</li><li>在下拉列表中选择需要填加的操作，点击include this operation</li><ol>|<ol><li>关联操作成功</li><li>页面转回Roles detail列表，显示新填加的操作</li></ol><br />非愉快路径：<ol><li>所选择的操作已经在该角色的Roles detail列表里（其实如果角色已经包含某个操作，这个操作就不应该列在下拉列表里），应有提示，让用户重新选择，或允许返回（提供返回按钮）</li><li>为了不允许角色权限的混乱，是否限制了角色所能包含的操作个数？或者权限等级？</li></ol>|
    |4|创建用户|<ol><li>点击user management标签中的User</li><li>点击New User</li><li>输入email，password，confirm password，点击create</li></ol>|<ol><li>创建成功，在侧栏中显示新建的用户</li></ol><br />非愉快路径：<ol><li>用户已经存在数据库中（使用了相同的email），应有提示，且不能创建成功</li><li>email或password为空，应有提示，并且不能创建</li><li>email为无效（包括非法字符和不存在的邮箱地址），应有相关提示，不能创建成功，允许用户修改或提供返回按钮放弃创建</li><li>密码过短，提示用户密码长度</li><li>两次密码输入不一致，应有相关提示</li></ol>|
    |5|为用户赋予角色|<ol><li>点击user management标签中的User，点击需要赋予的用户的email</li><li>进入User details页面，点击Add permission，在role的下拉列表中选择需要赋予的用户角色，点击New permission按钮</li></ol>|<ol><li>赋予角色成功</li><li>页面转回User details页面，显示新赋予的角色</li></ol><br />非愉快路径：<ol><li>所选择的角色已经被赋予给该用户（其实如果已经被赋予，这个角色就不应该列在下拉列表里），应有提示，让用户重新选择，或允许返回（提供返回按钮）</li></ol>|

* 以上是创建用户的过程，修改相关信息的测试与创建类似，就不再赘述。

## 产品经理
产品经理的任务是创建product

* 创建product

    |编号|测试目的|测试步骤|预期结果|
    ---|---|---|---
    |1|创建product|<ol><li>点击product标签中的new product</li><li>填写name，multiplier，url，点击create</li></ol>|<ol><li>创建成功，侧栏中显示新建的product的name</li></ol><br />非愉快路径：<ol><li>name为空，创建不成功，应有相应的提示</li><li>multiplier允许为空，不填则取默认值1</li><li>url。。。</li></ol>
    |2|删除product|||

* 创建content

* 给product附加content

    |编号|测试目的|测试步骤|预期结果|
    ---|---|---|---
    |1|给product附加content|<ol><li>点击product标签，在侧栏中点击将被附加的product，切换到content标签中</li><li>在Attach content的下拉列表中选择附加的content，点击attach</li></ol>|<ol><li>附加content成功，在页面列表中显示附加后的相关信息</li><li>Attach content的下拉列表中应该不出现已经被附加的content（为了避免被重复附加）</li></ol><br />非愉快路径：<ol><li>Attach content的下拉列表中为空时，点击附加，则附加不成功，应有相关提示（或可附加的content列表为空时，则不出现attach content的功能）</li></ol>|
    |2|分离content|<ol><li>点击product标签，在侧栏中点击将被附加的product，切换到content标签中</li><li>点击列表中的detach图标，弹框提示后点击确定</li></ol>|<ol><li>分离成功，该content在列表中显示</li><li>在Attach content的下拉列表中重新出现该content（如果原本没有attach content的功能显示，则此时应该显示attach content的功能）</li><li>弹框提示时，用户选择取消，则detach操作取消，不做任何操作</li></ol>|

## 商务经理
商务经理主要负责创建owner，并为owner创建product的subscription。能够执行该操作的前提是：product已经创建好，即存在至少一个product。
* 创建owner

    |编号|测试目的|测试步骤|预期结果|
    ---|---|---|---
    |1|创建owner|<ol><li>点击owner标签中的new owner</li><li>输入Key，Displayname，Contentprefix，点击create</li><ol>|<ol><li>创建成功，能再侧边栏显示新创建的owner的信息</li></ol><br />非愉快路径：<ol><li>key为空，点击create owner，不能创建成功，应有提示，等待用户输入或提供返回按钮允许用户放弃创建（其中Displayname，Contentprefix在创建时允许为空，Displayname默认与key相同，Contentprefix默认为/owner/$key/）</li><li>输入非法字符（如*?#等），不允许创建，应有相关提示</li><li>输入长度问题，超过定义长度，应该不允许继续输入，或在点击create时有相应的提示，且不能创建成功</li></ol>|
    |2|删除owner|||

* 创建subscription

    |编号|测试目的|测试步骤|预期结果|
    ---|---|---|---
    |1|创建subscription|<ol><li>点击owner标签中的某个owner，切换到subscription标签中</li><li>点击new subscription，输入quantity，contract number，选择对应的product，validity日期，点击create</li></ol>|<ol><li>成功创建subscription， 创建成功后返回subscription的列表，显示新建的subscription</li><li>通常情况下quantity应该大于0，如果输入数字为0或-1，则表示该产品的使用为无限量</li></ol><br />非愉快路径：<ul><li>quantity:</li></ul><ol><li>quantity为空，不能创建成功，应有相应提示</li><li>quantity处填写非数字，不允许创建，必须为数字，应有相关提示</li><li>quantity填写的数字为-1以外的负数，则提示用户-1表示无限量，询问是否改为-1，否则允许创建（如果默认负数为无限量，则该测试可以通过）</li><li>quantity填写为小数，不能创建成功，应有提示</li></ol><ul><li>validity:</li></ul><ol><li>起始日期小于今天（即日期是过去时间），不允许创建（至少是今天）</li><li>结束日期小于或等于起始日期，应有相关提示，不能创建成功</li></ol>|
    |2|删除subscription|||


