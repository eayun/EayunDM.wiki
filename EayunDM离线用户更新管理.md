### EayunDM离线用户更新管理

图：

![](https://cloud.githubusercontent.com/assets/7271300/12348611/e3620b54-bba3-11e5-8bb5-25a1a355c03c.png)

* 其中绿线为在线用户更新的方式
* 黑线和黑虚线为离线用户更新的方式
* 只把 EayunOS 管理平台作为 eayundm 客户端，对于宿主机的更新，需要在 EayunOS 管理平台中搭建 yum mirror，宿主机通过 yum mirror 更新
* 需要在web服务端创建一个离线更新包生成服务，根据具体客户和客户机器的信息（candlepin 提供）加密更新内容（pulp 提供）提供客户在公网下载，客户下载过后传入 EayunOS 管理平台，之后再解密更新内容至 yum mirror