### Pulp Protected Repositories 基本配置过程
要想实现对 Pulp 所管理的 YUM Repo 进行访问控制，需要对 YUM Repo 配置访问验证，主要的配置过程如下：

#### 1. 修改配置文件
* `/etc/pulp/server.conf`
    
    将 `ssl_ca_certificate` 的值修改为 Pulp httpd 服务的 SSL 证书文件的全路径，默认为 `/etc/pki/pulp/ssl_ca.cert` 。httpd 进程的属主（一般为 apache ）应对该文件有可读的权限。<br />
    **说明：** mod_ssl 软件包安装时会生成一个自签名的证书，这是 httpd 服务默认的的证书文件，在**_测试环境_**下，可以直接给 Pulp 服务使用，该证书的路径是： `/etc/pki/tls/certs/localhost.crt` 或者 `/etc/pki/tls/certs/<hostname>.crt` 。

* `/etc/pulp/repo_auth.conf`

    将 `enable` 配置项的值改为 `true` 。

#### 2. 配置 Repo 验证
配置 Repo 验证有2种方式：**全局验证** 和 **Repo 独立验证**，下面分别说明：
* 全局验证：

    使用全局验证，所有的 Repo 都使用相同 CA 证书及相关配置对客户端进行验证，要使用全局验证，只要在 `/etc/pki/pulp/content/` 目录下生成下列证书文件即可：
    * `pulp-global-repo.ca`

        CA 证书，如果客户端的证书不能通过该 CA 证书的验证，所有的访问请求会被拒绝。

    * `pulp-global-repo.cert`
    
        提供给客户端的证书，该文件不是必须的。如果该文件不存在，客户端访问 Repo 时需要提供有效的证书。

    * `pulp-global-repo.key`
    
        对应于 `pulp-global-repo.cert` 的私钥文件，和 `pulp-global-repo.cert` 一样，一般由客户端访问 Repo 时自行提供。


* Repo 独立验证：

    使用独立验证的优势是比较灵活，对于开放的 Repo 可以不进行 SSL 验证，而需要保护的 Repo 则单独进行配置。和全局验证的3个证书文件相对应，repo 的 create 和 update 命令有3个参数：
    * `--feed-ca-cert`
    * `--feed-cert`
    * `--feed-key`

### Pulp Protected Repositories 证书验证过程
1. wsgi程序，`plugins/srv/pulp/repo_auth.wsgi`

    主要调用了 `pulp_rpm.repo` 中2个模块—— `auth_enabled_validation` 和 `oid_validation` ——的 `authenticate` 方法。

2. `pulp_rpm.repo.auth_enabled_validation.autenticate`

    这一步很简单，只是检查 pulp repo auth 的配置文件（默认是 `/etc/pulp/repo_auth.conf` ），其中 `main` 段中 `enabled` 配置项的值是否为 `true` 。 

    如果 `enabled = true`，则返回 `False`，继续下一项验证；否则，直接返回 `True`，跳过其他所有验证。

3. `pulp_rpm.repo.oid_validation.authenticate`

    主要的证书验证集中在这一步，包括2个部分：
    * 客户端证书是否可以通过 Pulp Repo CA 证书的验证；
    * 通过 CA 证书验证之后，检查客户端访问的 url 地址是否可以匹配客户端所使用证书中包含的允许访问路径**`check_path`**（通过 `X509` 证书 的 `extensions` 属性实现）。

### Pulp Protected Repositories 证书格式分析

关于证书格式和验证的代码分离成了一个单独的项目—— `python-rhsm` ，相关的源文件包括：
* `src/rhsm/certificate.py`
* `src/rhsm/certificate2.py`
* `src/rhsm/pathtree.py`

1. 证书分为 `v1` 和 `v3` 两种种格式，其中 `v1` 格式的证书有3种类型：
    * 订阅证书（ ENTITLEMENT_CERT ），对应类 `EntitlementCertificate`
    * 产品证书（ PRODUCT_CERT ），对应类 `ProductCertificate`
    * 普通证书（ IDENTITY_CERT ），对应类 `IdentityCertificate`

    而 `v3` 格式的证书目前支持**订阅证书（ ENTITLEMENT_CERT ）**。

2. `v1` 和 `v3` 通过以下方法区分：
    * 默认的证书格式为 `v1` （ `cert_version_str = "1.0"` ）；
    * 读取客户端证书（文件或者字符串）之后，分析 `X509` 的 `extensions` 属性，生成字典（以 `OID` 为 key，`OID` 对应的值为 value ）；
    * 对字典中每一个 `key` 进行处理，从其中删去**红帽公司对应的OID（1.3.6.1.4.1.2312.9）**，对应的值保持不变，生成新的字典；
    * 如果新的字典的 `key` 有 `6` （即 1.3.6.1.4.1.2312.9.6 对应证书版本），则 `cert_version_str` 的值直接取字典中该 `key` 对应的value；
    * 最终根据 `cert_version_str` 的值（小数点的前面的数字为 `major` ，后面的数字为 `minor`）确定证书格式，`major` 为 `1` 则证书的格式是 `v1`； `major` 为 `3`，则证书的格式为 `v3`。

3. `v1` 格式证书的类型通过以下方法区分：
    * 根据上面提到的从 `key` 中删去**红帽公司对应的OID（1.3.6.1.4.1.2312.9）**后生成的新的字典，如果 `key` 有 `4.1` （ EXT_ORDER_NAME ），则证书类型为订阅证书（ ENTITLEMENT_CERT ）；
    * 否则，如果在字典的 `key` 中可以匹配到 `1.*.1`，则证书类型为产品证书（ PRODUCT_CERT ）；
    * 其他情况，证书类型为普通证书（ IDENTITY_CERT ）。

4. **只有订阅证书（ ENTITLEMENT_CERT ）才有上文提到的 `check_path` 方法，也才能通过验证对 Pulp Repo 进行访问。**

5. 创建 `v1` 格式的 `EntitlementCertificate` 实例时，会从 `X509` 证书的 `extensions` 属性中解析以下内容：
    * 产品信息，`_parse_v1_products`，（删去**红帽公司对应的OID**之后的，下面提到的 `OID` 也遵循相同约定） `OID` 匹配 `1.*.1`，该命名空间下的子节点对应产品的不同信息；
    * 订单信息，`_parse_v1_order`，`OID` 匹配 `4`，该命名空间下的子节点对应订单的不同信息；
    * 订阅内容信息，`_parse_v1_content`，`OID` 匹配 `2.*.*.1`，该命名空间下的子节点对应订阅内容的不同信息。

    **注意**：对于 `v1` 格式的证书来说，`content_type` 是必须的，而 `content_type` 是在 `_parse_v1_content` 匹配 `2.*.*.1` 后，将找到的 `OID` 去掉最后一位数字，重新从 `extensions` 列表中获取的。

6. 创建 `v3` 格式的 `EntitlementCertificate` 实例时，会从 `X509` 证书中解析（**注意**，和 `v1` 格式的证书不同，不是从 `extensions` 属性中取出的）订阅的相关属性。`v3` 格式的证书中有单独的“ENTITLEMENT DATA” payload，其中的实际数据，是 `json` 数据经过 `zlib` 压缩后生成的 `base64` 编码。解析之后可以直接生成字典，相关属性包括：
    * 产品信息，对应的字典 `key` 为 `products`；
    * 订单信息，需要从2个地方获取，对应的字典 `key` 为 `subscription` 和 `order`；
    * 订阅内容信息，需要从2个地方获取，对应的字典 `key` 为 `product` 和 `content`；
    * pool信息，对应的字典 `key` 为 `pool`。

7. `v1` 格式证书对应的 `check_path` 的验证过程如下：
    * 从 `x509` 证书 `extensions` 属性中，获取允许客户端访问相对 url 地址的值（匹配两次，`2.` 和 `.1.6` ）；
    * 允许客户端访问的相对 url 地址，应以`/`开头；
    * 将客户端访问的地址去掉默认的前缀和一些通用路径（如： /pulp/repos等），对客户端访问的相对 url 路径从前到后进行匹配；
    * 匹配成功，则验证通过，反之则否。

8. `v3` 格式证书对应的 `check_path` 的验证过程如下：
    * 从 `x509` 证书 `extensions` 属性中，获取允许客户端访问 url 地址的值（**注意：**和 `v1` 不同，获取的是 `7`，即 `1.3.6.1.4.1.2312.9.7` —— `extensions[EXT_ENT_PAYLOAD]` ）；
    * 取出来的数据是 url 地址经过 `zlib` 压缩后的二进制数据，解压缩之后生成 `Huffman` 编码；
    * 允许客户端访问的相对 url 地址，应以`/`开头；
    * 根据 `Huffman` 编码对客户端访问的 url 地址进行匹配；
    * 匹配成功，则验证通过，反之则否。

### 参考链接
* http://pulp-rpm-user-guide.readthedocs.org/en/latest/configuration.html#protected-repositories
