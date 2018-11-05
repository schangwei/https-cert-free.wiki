
# 证书申请
免费申请的网站：
* https://getfreessl.net
* https://gethttpsforfree.com
* https://www.sslforfree.com

本篇将以www.sslforfree.com申请为例

***

1. 填写需要申请的域名，如有多个请以空格分开
![](https://github.com/schangwei/https-cert-free/blob/master/01.png)

2. 选择手动认证DNS服务
![](https://github.com/schangwei/https-cert-free/blob/master/02.png)

3. 获取需要设置的TXT记录的域名和值

域名:_acme-challenge.test.antiycloud.com

TXT:lwRBDnQornb9nxGJFKQNgGyYwm_5KmZC0aUAe76wRyA

# 证书认证
## 增加域名解析
登录域名解析管理后台增加域名解析(NS记录)，将 __acme-challenge.test.antiycloud.com_
域名解析到 **txt-verify.antiy.net.cn** 。 这里以godaddy为例



