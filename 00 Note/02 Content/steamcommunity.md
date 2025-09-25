tag: #steam

# steam error

## erro01

steamcommunity302加速steam过程中出现如下报错信息，原因猜测是steam采用自己内嵌的网页浏览社区和商店页面

> ```Invalid SSL Certificate The SSL certificate for https://store.steampowered.com/ is invalid and the page will not be loaded (error:-202 status:4).```

## 解决方式

由于一些证书策略变动,需要使用nss进行导入安装nss包之后使用certutil，浏览器是需要单独导入的，不做额外赘述。

以下第一个是检测是否导入了证书，观察是否显示steamcommnuity302

> certutil -L -d sql:/home/user/.pki/nssdb

显示如下，可见并没有输出

> Certificate Nickname                                         Trust Attributes
>                                                              SSL,S/MIME,JAR/XPI

进行导入证书，需定位pem后缀位置

>certutil -A -d sql:/home/user/.pki/nssdb -n "Steamcommunity302" -t C,, -i "/home/user/Public/git/Steamcommunity_302/steamcommunityCA.pem"

再次输出,不出意外是可以运行steam

> Certificate Nickname                                         Trust Attributes
>                                                              SSL,S/MIME,JAR/XPI
>
> Steamcommunity302                                            C,,