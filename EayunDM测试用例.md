## 用户管理者
用户管理者的操作只有管理用户，能够操作的对象为用户、角色、操作，能够做的操作包括：创建、修改、删除、查看。
* 用户管理者创建一个完整用户的流程如下：
    * 1) 创建用户角色：ROLE_ID、ROLE
    * 2) 创建操作：ACTION_ID、ACTION
    * 3) 操作与角色关联：ROLE_ID、ACTION_ID
    * 4) 创建用户：USER_ID、USER
    * 5) 用户与角色关联：GUID、ROLE_ID、USER_ID


    |编号|测是目的|测试步骤|预期结果|
    ---|---|---|---
    |1|创建用户角色|<ol><li>点击user management标签中的Roles </li><li>点击New role</li><li>输入name和description(可选)，点击create</li></ol>|1. 创建成功<br />2. 页面转回角色列表，显示新填加的用户<br /><br />非愉快路径：<br />1. 如果name为空，点击create，应有提示，且不能创建成功。（数据库中name是否允许为空？）<br />2. 如果输入的name已经存在，提示重新创建，应提供返回按钮，允许用户放弃新建|
    |2|创建操作|1. 点击user management标签中的Operations<br />2. 点击New operation<br />3. 输入name，action name，resource class，description(可选)，点击create|1. 创建成功<br />2. 页面转回操作列表，显示新填加的操作<br /><br />非愉快路径：<br />1. name:<br />1) 如果name为空，点击create，应有提示，且不能创建成功。（数据库中name是否允许为空？）<br />2) 如果输入的name已经存在，提示重新创建，并提供返回按钮，允许用户放弃新建<br />2. action name：action name为空，应有提示，且不能创建成功（如果action name允许未空，则没有这一项）<br />3. resource class：<br />1) resource class为空，应有提示，且不能创建成功（如果resource class允许为空，则没有这一项）<br />2) 填写的resource不在现有列表中，应有提示，且不能创建成功|
    |3|为角色填加相应的操作|1. 点击user management标签中的Roles，点击需要填加操作的角色名称<br />2. 点击include operation<br />3. 在下拉列表中选择需要填加的操作，点击include this operation|1. 关联操作成功<br />2. 页面转回Roles detail列表，显示新填加的操作<br /><br />非愉快路径：<br />1. 所选择的操作已经在该角色的Roles detail列表里（其实如果角色已经包含某个操作，这个操作就不应该列在下拉列表里），应有提示，让用户重新选择，或允许返回（提供返回按钮）<br />2. 为了不允许角色权限的混乱，是否限制了角色所能包含的操作个数？或者权限等级？|
    |4|创建用户|1. 点击user management标签中的User<br />2. 点击New User<br />3. 输入email，password，confirm password，点击create|1. 创建成功<br />2. 页面转回用户列表，显示新建的用户<br /><br />非愉快路径：<br />1. 用户已经存在数据库中（使用了相同的email），应有提示，且不能创建成功<br />2. email或password为空，应有提示，并且不能创建|
    |5|为用户赋予角色|1. 点击user management标签中的User，点击需要赋予的用户的email<br />2. 进入User details页面，点击Add permission，在role的下拉列表中选择需要赋予的用户角色，点击New permission按钮|1. 赋予角色成功<br />2. 页面转回User details页面，显示新赋予的角色<br /><br />非愉快路径：<br />1. 所选择的角色已经被赋予给该用户（其实如果已经被赋予，这个角色就不应该列在下拉列表里），应有提示，让用户重新选择，或允许返回（提供返回按钮）|

* 以上是创建用户的过程，修改相关信息的测试与创建类似，就不再赘述。






