subscription-manager支持修改/自定义用户主机的facts信息，方法如下：

###### （1）在/etc/rhsm/facts目录下新建一个以“.facts”结尾的文件，文件内容需要使用JSON格式
* `# vim /etc/rhsm/facts/custom.facts`
 
   ```json
    {
      "physical_location":"Tian Ya Hai Jiao",                #新建自定义属性
      "network.hostname":"custom hostname"                   #修改已存在属性
    }
    ```
###### （2）修改完成后执行命令，将修改的信息更新到candlepin服务器
* `# subscription-manager facts --update`