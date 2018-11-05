
# 证书申请
免费申请的网站：
* https://getfreessl.net
* https://gethttpsforfree.com
* https://www.sslforfree.com

本篇将以www.sslforfree.com申请为例

***

1. 填写需要申请的域名，如有多个请以空格分开
![图1](https://github.com/schangwei/https-cert-free/blob/master/01.png)

2. 选择手动认证DNS服务
![](https://github.com/schangwei/https-cert-free/blob/master/02.png)

3. 获取需要设置的TXT记录的域名和值

域名:_acme-challenge.test.antiycloud.com

TXT:lwRBDnQornb9nxGJFKQNgGyYwm_5KmZC0aUAe76wRyA

# 证书认证
## 增加域名解析
登录域名解析管理后台增加域名解析(NS记录)，将 __acme-challenge.test.antiycloud.com_
域名解析到 **txt-verify.antiy.net.cn** 。 这里以godaddy为例

![](https://github.com/schangwei/https-cert-free/blob/master/03.png)

## 设置TXT值
访问设置URL:

http://txt-verify.antiy.net.cn/set-txt?key=[_password_]&txt=lwRBDnQornb9nxGJFKQNgGyYwm_5KmZC0aUAe76wRyA

成功返回 set ok
password 请联系管理员获取

## 申请认证
返回申请证书的界面，点击第三项: **Verify _acme-challenge.test.antiycloud.com** 完成认证。注意：一般由于TTL最小值的原因解析不能立即生效，请等待解析生效。
申请成功如下：

`TXT Record(s) Found. Make sure the value matches the value specified by the instruction for with the domain hostname: `

`HOST: _acme-challenge.test.antiycloud.com`
`WARNING - TTL is not 1 Second. Change the TTL to 1 second. Contact your DNS provider if unsure. If you cannot set the TTL to 1 second you must wait the TTL before the the records will get updated. For example if the TTL is set to 300 you must wait 300 seconds before the records will change to be able to verify. If you update the TTL now you will have to wait the previous TTL until the new TTL shows up.`

`TTL: 5`

`TXT: QnHolcvkLTEMl5-IBwwa3x5qawe_NroDtuCPFQkYQeo`

## 下载证书
点击下载证书，将证书设置到你的服务器上


