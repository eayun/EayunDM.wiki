## 在 centos 6.5 上部署

* 以下过程仅凭记忆写出，需要测试
* 准备将 andlepin 与 eayundm 安装在一个系统环境下，而 candlepin 目前官方只提供 centos 6 的 yum 源，所以选择在 centos 6 上部署
* 注意： gem 命令需要翻墙

1. 安装 rvm

   ```
   curl -L get.rvm.io | bash -s stable
   ```

2. 通过 rvm 安装 ruby

   ```
   rvm install ruby
   ```

3. 安装 rubygem

   ```
   yum install rubygems
   gem update --system
   ```

4. 安装 rails

   ```
   gem install rails
   ```

5. 下载源码

   ```
   git clone https://github.com/eayun/EayunDM.git
   ```

6. 安装 eayundm 依赖

   ```
   cd EayunDM
   bundle install
   ```

7. 初始化 eayundm 数据库

   ```
   bundle exec rake db:setup
   ```

8. [安装 candlepin](https://github.com/eayun/EayunDM/wiki/Candlepin%E7%8E%AF%E5%A2%83%E9%83%A8%E7%BD%B2)

9. 在 eayundm 中设置 candlepin 服务 url 以及 candlepin 的管理员用户登录信息

   ```
   cd EayunDM
   vi config/candlepin_auth.yml
   ```

10. 启动 eayundm

    ```
    cd EayunDM
    rails server
    ```