# 对接V2board

-

                [


                    关于XrayR

                ](https://xrayr-project.github.io/)









- XrayR下载和安装




-

                [


                    下载和安装

                ](https://xrayr-project.github.io/xrayr-xia-zai-he-an-zhuang/install/)







  -

                [


                    使用一键脚本安装

                ](https://xrayr-project.github.io/xrayr-xia-zai-he-an-zhuang/install/one-click.html)






  -

                [


                    使用docker安装

                ](https://xrayr-project.github.io/xrayr-xia-zai-he-an-zhuang/install/docker.html)






  -

                [


                    手动安装

                ](https://xrayr-project.github.io/xrayr-xia-zai-he-an-zhuang/install/manual.html)















- XrayR配置文件说明




-

                [


                    配置文件说明

                ](https://xrayr-project.github.io/xrayr-pei-zhi-wen-jian-shuo-ming/config.html)









- 对接SSPanel




-

                [


                    基本对接配置

                ](https://xrayr-project.github.io/dui-jie-sspanel/sspanel/)







  -

                [


                    对接 Custom Config

                ](https://xrayr-project.github.io/dui-jie-sspanel/sspanel/sspanel_custom_config.html)






  -

                [


                    对接V2ray (已废弃)

                ](https://xrayr-project.github.io/dui-jie-sspanel/sspanel/v2ray.html)






  -

                [


                    对接Trojan (已废弃)

                ](https://xrayr-project.github.io/dui-jie-sspanel/sspanel/trojan.html)






  -

                [


                    对接Shadowsocks (已废弃)

                ](https://xrayr-project.github.io/dui-jie-sspanel/sspanel/shadowsocks.html)















- 对接V2board




-

                [


                    基本对接配置

                ](https://xrayr-project.github.io/XrayR-doc/v2board.html)









- 对接PMPanel




-

                [


                    基本对接配置

                ](https://xrayr-project.github.io/dui-jie-pmpanel/ji-ben-dui-jie-pei-zhi.html)









- 对接ProxyPanel




-

                [


                    基本对接配置

                ](https://xrayr-project.github.io/dui-jie-proxypanel/ji-ben-dui-jie-pei-zhi.html)









- 对接WHMCS (V2RaySocks)




-

                [


                    基本对接配置

                ](https://xrayr-project.github.io/dui-jie-v2raysocks/v2raysocks.html)









- 功能说明




-

                [


                    限速功能说明

                ](https://xrayr-project.github.io/gong-neng-shuo-ming/speedlimit.html)






-

                [


                    设备连接限制功能说明

                ](https://xrayr-project.github.io/gong-neng-shuo-ming/devicelimit.html)






-

                [


                    自定义DNS说明

                ](https://xrayr-project.github.io/gong-neng-shuo-ming/dns.html)






-

                [


                    自定义路由功能说明

                ](https://xrayr-project.github.io/gong-neng-shuo-ming/zi-ding-yi-lu-you-gong-neng-shuo-ming.html)






-

                [


                    自定义入口功能说明

                ](https://xrayr-project.github.io/gong-neng-shuo-ming/zi-ding-yi-ru-kou-gong-neng-shuo-ming.html)






-

                [


                    自定义出口功能说明

                ](https://xrayr-project.github.io/gong-neng-shuo-ming/zi-ding-yi-chu-kou-gong-neng-shuo-ming.html)






-

                [


                    审计功能说明

                ](https://xrayr-project.github.io/gong-neng-shuo-ming/rule.html)






-

                [


                    自动申请证书说明

                ](https://xrayr-project.github.io/gong-neng-shuo-ming/cert.html)






-

                [


                    Fallback 功能说明

                ](https://xrayr-project.github.io/gong-neng-shuo-ming/fallback.html)









- 杂项




-

                [


                    内存优化相关

                ](https://xrayr-project.github.io/za-xiang/memopt.html)






-




                    为什么要引入Shadowsocks - V2Ray-Plugin

                ](../za-xiang/memopt.html)






-

                [


                    Nginx+Trojan暂时滴神！

                ](https://xrayr-project.github.io/za-xiang/nginx+trojan-zan-shi-di-shen.html)









-


-
        [
            Published with GitBook
        ](https://www.gitbook.com)

















#
        **
        [基本对接配置](https://xrayr-project.github.io/)











# 基本对接配置

- 在`config.yml`中配置`PanelType:`填写`"V2board"`或者`"NewV2board"`。

- V2board只有V2ray节点类型支持面板配置审计规则，其他协议请使用XrayR[本地审计功能](https://xrayr-project.github.io/gong-neng-shuo-ming/rule.html)。

- 启用vless和xtls，请在配置文件中手动启动，V2board不支持在线配置，同时V2board不支持vless和xtls下发，请手动修改客户端配置，或者自行寻找其他解决方案。

**
v2board 版本 >= [1.7.0](https://github.com/v2board/v2board/releases/tag/1.7.0)请选择 "NewV2board"

其他版本选择 "V2board"，注意老版本API将于 2023.6.1后移除。

配置文件详见：[配置文件说明](https://xrayr-project.github.io/xrayr-pei-zhi-wen-jian-shuo-ming/config.html)

### 对接shadowsocks2022

确保v2board 版本 >= [1.7.0](https://github.com/v2board/v2board/releases/tag/1.7.0)，XrayR 版本>= [v0.8.8](https://github.com/XrayR-project/XrayR/releases/tag/v0.8.8)，`PanelType:`请选择 "NewV2board"。

### 对接vmess+ws

v2board需要在传输协议配置中增加以下内容，配置ws的路径：

{
  "path": "/name",
}

```

其中`"name"`换成任意字符串，可用于nginx等反代分流。

### 对接vmess+ws+tls

v2board需要在传输协议配置中增加以下内容，配置ws的路径和tls的域名：

{
  "path": "/",
  "headers": {
    "Host": "v2ray.com"
  }
}

```

其中`"name"`换成任意字符串，可用于nginx等反代分流，`"Host"`后面的域名更改为自己的伪装域名。

### 对接vmess+grpc

为了成功支持clash连接，在对接vmess+grpc时，v2board需要在传输协议配置中增加如下内容：

{
  "serviceName": "name",
}

```

其中`"name"`换成任意字符串，可用于nginx等反代分流。

### 对接vmess+tcp+http

**
原生V2board不支持tcp+http订阅下发，请自行寻找解决方法，或手动配置客户端文件。

在对接vmess+tcp+http时，v2board需要在传输协议配置中增加如下内容：

{
  "header": {
    "type": "http",
    "request": {},
    "response": {}
  }
}

```

其中`request`和`response`中的内容请自行参照[Xray-core文档](https://xtls.github.io/config/transports/tcp.html#httpheaderobject)设置。









#  results matching ""








# No results matching ""












                [
                    **
                ](https://xrayr-project.github.io/dui-jie-sspanel/sspanel/shadowsocks.html)


                [
                    **
                ](https://xrayr-project.github.io/dui-jie-pmpanel/ji-ben-dui-jie-pei-zhi.html)






        var gitbook = gitbook || [];
        gitbook.push(function() {
            gitbook.page.hasChanged({"page":{"title":"基本对接配置","level":"5.1","depth":1,"next":{"title":"基本对接配置","level":"6.1","depth":1,"path":"dui-jie-pmpanel/ji-ben-dui-jie-pei-zhi.md","ref":"dui-jie-pmpanel/ji-ben-dui-jie-pei-zhi.md","articles":[]},"previous":{"title":"对接Shadowsocks (已废弃)","level":"4.1.4","depth":2,"path":"dui-jie-sspanel/sspanel/shadowsocks.md","ref":"dui-jie-sspanel/sspanel/shadowsocks.md","articles":[]},"dir":"ltr"},"config":{"gitbook":"*","theme":"default","variables":{},"plugins":["hints"],"pluginsConfig":{"hints":{"danger":"fa fa-exclamation-circle","info":"fa fa-info-circle","tip":"fa fa-mortar-board","working":"fa fa-wrench"},"highlight":{},"search":{},"lunr":{"maxIndexSize":1000000,"ignoreSpecialCharacters":false},"sharing":{"facebook":true,"twitter":true,"google":false,"weibo":false,"instapaper":false,"vk":false,"all":["facebook","google","twitter","weibo","instapaper"]},"fontsettings":{"theme":"white","family":"sans","size":2},"theme-default":{"styles":{"website":"styles/website.css","pdf":"styles/pdf.css","epub":"styles/epub.css","mobi":"styles/mobi.css","ebook":"styles/ebook.css","print":"styles/print.css"},"showLevel":false}},"structure":{"langs":"LANGS.md","readme":"README.md","glossary":"GLOSSARY.md","summary":"SUMMARY.md"},"pdf":{"pageNumbers":true,"fontSize":12,"fontFamily":"Arial","paperSize":"a4","chapterMark":"pagebreak","pageBreaksBefore":"/","margin":{"right":62,"left":62,"top":56,"bottom":56}},"styles":{"website":"styles/website.css","pdf":"styles/pdf.css","epub":"styles/epub.css","mobi":"styles/mobi.css","ebook":"styles/ebook.css","print":"styles/print.css"}},"file":{"path":"dui-jie-v2board/v2board.md","mtime":"2024-06-16T16:44:04.834Z","type":"markdown"},"gitbook":{"version":"3.2.3","time":"2024-06-16T16:44:29.289Z"},"basePath":"..","book":{"language":""}});
        });

---

*本文档来自 [XrayR 官方文档](https://xrayr-project.github.io/XrayR-doc/)*
