# 对接Shadowsocks (已废弃)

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

                ](https://xrayr-project.github.io/XrayR-doc/)







  -

                [


                    对接 Custom Config

                ](https://xrayr-project.github.io/XrayR-doc/sspanel_custom_config.html)






  -

                [


                    对接V2ray (已废弃)

                ](https://xrayr-project.github.io/XrayR-doc/v2ray.html)






  -

                [


                    对接Trojan (已废弃)

                ](https://xrayr-project.github.io/XrayR-doc/trojan.html)






  -

                [


                    对接Shadowsocks (已废弃)

                ](https://xrayr-project.github.io/XrayR-doc/shadowsocks.html)















- 对接V2board




-

                [


                    基本对接配置

                ](https://xrayr-project.github.io/dui-jie-v2board/v2board.html)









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

                ](../../za-xiang/memopt.html)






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
        [对接Shadowsocks (已废弃)](https://xrayr-project.github.io/)











# 对接Shadowsocks (已废弃)

**
在SSPanel-UIM 2022.12.1 版本之后的新订阅系统中，使用节点地址配置的方法已经被弃用，必须使用 [Custom Config 配置方法](https://xrayr-project.github.io/XrayR-doc/sspanel_custom_config.html)。

| 协议 | 支持情况 | 加密方法 |
| --- | --- | --- |
| ShadowsocksAEAD | √ | aes-128-gcm, aes-256-gcm, chacha20-ietf-poly1305 |

## SSpanel-uim 节点地址格式

- 请注意，节点类型请选择：`Shadowsocks`

- 单端口多用户承载用户加密方式请选择：`aes-128-gcm`, `aes-256-gcm`, `chacha20-ietf-poly1305`三者之一。

-
XrayR目前只支持一个单端口多用户承载用户，有多个承载用户时只使用第一个。

域名或IP;port=监听端口#连接端口;server=xx

```

## Shadowsocks 示例

示例：gz.aaa.com;port=80#1234;server=gz.aaa.com

```









#  results matching ""








# No results matching ""












                [
                    **
                ](https://xrayr-project.github.io/XrayR-doc/trojan.html)


                [
                    **
                ](https://xrayr-project.github.io/dui-jie-v2board/v2board.html)






        var gitbook = gitbook || [];
        gitbook.push(function() {
            gitbook.page.hasChanged({"page":{"title":"对接Shadowsocks (已废弃)","level":"4.1.4","depth":2,"next":{"title":"基本对接配置","level":"5.1","depth":1,"path":"dui-jie-v2board/v2board.md","ref":"dui-jie-v2board/v2board.md","articles":[]},"previous":{"title":"对接Trojan (已废弃)","level":"4.1.3","depth":2,"path":"dui-jie-sspanel/sspanel/trojan.md","ref":"dui-jie-sspanel/sspanel/trojan.md","articles":[]},"dir":"ltr"},"config":{"gitbook":"*","theme":"default","variables":{},"plugins":["hints"],"pluginsConfig":{"hints":{"danger":"fa fa-exclamation-circle","info":"fa fa-info-circle","tip":"fa fa-mortar-board","working":"fa fa-wrench"},"highlight":{},"search":{},"lunr":{"maxIndexSize":1000000,"ignoreSpecialCharacters":false},"sharing":{"facebook":true,"twitter":true,"google":false,"weibo":false,"instapaper":false,"vk":false,"all":["facebook","google","twitter","weibo","instapaper"]},"fontsettings":{"theme":"white","family":"sans","size":2},"theme-default":{"styles":{"website":"styles/website.css","pdf":"styles/pdf.css","epub":"styles/epub.css","mobi":"styles/mobi.css","ebook":"styles/ebook.css","print":"styles/print.css"},"showLevel":false}},"structure":{"langs":"LANGS.md","readme":"README.md","glossary":"GLOSSARY.md","summary":"SUMMARY.md"},"pdf":{"pageNumbers":true,"fontSize":12,"fontFamily":"Arial","paperSize":"a4","chapterMark":"pagebreak","pageBreaksBefore":"/","margin":{"right":62,"left":62,"top":56,"bottom":56}},"styles":{"website":"styles/website.css","pdf":"styles/pdf.css","epub":"styles/epub.css","mobi":"styles/mobi.css","ebook":"styles/ebook.css","print":"styles/print.css"}},"file":{"path":"dui-jie-sspanel/sspanel/shadowsocks.md","mtime":"2024-06-16T16:44:04.834Z","type":"markdown"},"gitbook":{"version":"3.2.3","time":"2024-06-16T16:44:29.289Z"},"basePath":"../..","book":{"language":""}});
        });

---

*本文档来自 [XrayR 官方文档](https://xrayr-project.github.io/XrayR-doc/)*
