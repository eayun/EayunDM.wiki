### EayunDM离线用户更新管理

图：

![](https://cloud.githubusercontent.com/assets/7271300/12348611/e3620b54-bba3-11e5-8bb5-25a1a355c03c.png)

* 其中绿线为在线用户更新的方式
* 黑线和黑虚线为离线用户更新的方式
* 只把 EayunOS 管理平台作为 eayundm 客户端，对于宿主机的更新，需要在 EayunOS 管理平台中搭建 yum mirror，宿主机通过 yum mirror 更新
* 需要在web服务端创建一个离线更新包生成服务，根据具体客户和客户机器的信息（candlepin 提供）加密更新内容（pulp 提供）提供客户在公网下载，客户下载过后传入 EayunOS 管理平台，之后再解密更新内容至 yum mirror

基于此，在线更新的流程为：
* 研发更新内容至 yum 源
* eayunos 作为 dm client，可直接更新管理平台的组件
* eayunos 更新本地的 yum mirror，为 host 的更新作准备
* host 更新

离线更新的流程为：
* 研发更新内容至 yum 源
* eayundm 接受客户的更新请求，发送更新请求给离线更新包服务
* 离线更新包服务根据用户信息加密更新包，并放在公网供客户的某一临时客户端下载更新包文件，然后通过 eayunos 管理界面上传至管理平台中的 yum mirror，并根据用户信息解密更新包
* eayunos 管理平台和 host 从 yum mirror 中进行更新