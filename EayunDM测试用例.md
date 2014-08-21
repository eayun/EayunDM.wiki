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
    |1|创建用户角色|<ol><li>点击user management标签中的Roles </li><li>点击New role</li><li>输入name和description(可选)，点击create</li></ol>|<ol><li>创建成功</li><li>页面转回角色列表，显示新填加的用户</li></ol><br />非愉快路径：<ol><li>如果name为空，点击create，应有提示，且不能创建成功。（数据库中name是否允许为空？）</li><li>如果输入的name已经存在，提示重新创建，应提供返回按钮，允许用户放弃新建</li><li>如果输入的邮箱不存在，应有相关的验证</li><ol>|
    |2|创建操作|<ol><li>点击user management标签中的Operations</li><li>点击New operation</li><li>输入name，action name，resource class，description(可选)，点击create</li><ol>|<ol><li>创建成功</li><li>页面转回操作列表，显示新填加的操作</li></ol><br />非愉快路径：<ul><li>name:</li></ul><ol><li>如果name为空，点击create，应有提示，且不能创建成功。（数据库中name是否允许为空？）</li><li>如果输入的name已经存在，提示重新创建，并提供返回按钮，允许用户放弃新建</li><li>输入非法字符如*？#等，应有提示，且不能创建成功</li><li>字符串长度的限制：如果超出限制，是否不允许输入，或有相关提示</li></ol><ul><li>action name:</ul></li><ol><li>action name为空，应有提示，且不能创建成功（如果action name允许为空，则没有这一项）</li></ol><ul><li>resource class</ul></li><ol><li>resource class为空，应有提示，且不能创建成功（如果resource class允许为空，则没有这一项）</li><li>填写的resource不在现有列表中，应有提示，且不能创建成功</li></ol>|
    |3|为角色填加相应的操作|<ol><li>点击user management标签中的Roles，点击需要填加操作的角色名称</li><li>点击include operation</li><li>在下拉列表中选择需要填加的操作，点击include this operation</li><ol>|<ol><li>关联操作成功</li><li>页面转回Roles detail列表，显示新填加的操作</li></ol><br />非愉快路径：<ol><li>所选择的操作已经在该角色的Roles detail列表里（其实如果角色已经包含某个操作，这个操作就不应该列在下拉列表里），应有提示，让用户重新选择，或允许返回（提供返回按钮）</li><li>为了不允许角色权限的混乱，是否限制了角色所能包含的操作个数？或者权限等级？</li></ol>|
    |4|创建用户|<ol><li>点击user management标签中的User</li><li>点击New User</li><li>输入email，password，confirm password，点击create</li></ol>|<ol><li>创建成功</li><li>页面转回用户列表，显示新建的用户</li></ol><br />非愉快路径：<ol><li>用户已经存在数据库中（使用了相同的email），应有提示，且不能创建成功</li><li>email或password为空，应有提示，并且不能创建</li></ol>|
    |5|为用户赋予角色|<ol><li>点击user management标签中的User，点击需要赋予的用户的email</li><li>进入User details页面，点击Add permission，在role的下拉列表中选择需要赋予的用户角色，点击New permission按钮</li></ol>|<ol><li>赋予角色成功</li><li>页面转回User details页面，显示新赋予的角色</li></ol><br />非愉快路径：<ol><li>所选择的角色已经被赋予给该用户（其实如果已经被赋予，这个角色就不应该列在下拉列表里），应有提示，让用户重新选择，或允许返回（提供返回按钮）</ol></li>|

* 以上是创建用户的过程，修改相关信息的测试与创建类似，就不再赘述。






