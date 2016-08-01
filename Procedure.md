#Develop Procedure

## 开发调试环境
微信开发调试必须具备外网域名的服务并且必须是80端口，所以首先需要准备相应的外网域名服务。
在不具备相应条件的情况下可以通过下面的办法解决：
* 微信提供的开发者工具[（微信开发者工具）](http://mp.weixin.qq.com/wiki/10/e5f772f4521da17fa0d7304f68b97d7e.html)
* ngrok 获取外网域名即可；直接用ngrok可能会存在翻墙的问题。所以可以用国内的natapp,也是基于grok免费的高速内网穿透服务[NATAPP](http://natapp.cn)

本次采用了ngrok方案，十分方便，如有时间可以研究下微信提供的开发者工具。

* ngrok 使用简单
由于SSL证书是直接编译进客户端的,所以务必在此下载的客户端才可使用
下载后,解压,运行
ngrok -config ngrok.cfg -subdomain myapp 80
myapp 自定义的域名, 80 为需要映射到的本机端口
使用http://myapp.ngrok.natapp.cn 访问

* **最终发现上面的natapp的server用了几天也不好使了，可以使用http://www.ngrok.cc； http://qydev.com/#**  

## 微信服务验证

## 接收微信消息及事件

## 微信授权OAuth2.0 认证