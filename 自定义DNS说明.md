# 自定义DNS说明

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

                ](https://xrayr-project.github.io/XrayR-doc/speedlimit.html)






-

                [


                    设备连接限制功能说明

                ](https://xrayr-project.github.io/XrayR-doc/devicelimit.html)






-

                [


                    自定义DNS说明

                ](https://xrayr-project.github.io/XrayR-doc/dns.html)






-

                [


                    自定义路由功能说明

                ](https://xrayr-project.github.io/XrayR-doc/zi-ding-yi-lu-you-gong-neng-shuo-ming.html)






-

                [


                    自定义入口功能说明

                ](https://xrayr-project.github.io/XrayR-doc/zi-ding-yi-ru-kou-gong-neng-shuo-ming.html)






-

                [


                    自定义出口功能说明

                ](https://xrayr-project.github.io/XrayR-doc/zi-ding-yi-chu-kou-gong-neng-shuo-ming.html)






-

                [


                    审计功能说明

                ](https://xrayr-project.github.io/XrayR-doc/rule.html)






-

                [


                    自动申请证书说明

                ](https://xrayr-project.github.io/XrayR-doc/cert.html)






-

                [


                    Fallback 功能说明

                ](https://xrayr-project.github.io/XrayR-doc/fallback.html)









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
        [自定义DNS说明](https://xrayr-project.github.io/)











# 自定义DNS说明

XrayR支持为不同节点设置不同的DNS策略，具体方法如下：

- 编写dns.json文件，此配置与Xray DNS配置完全相同，请查看：[https://xtls.github.io/config/dns.html](https://xtls.github.io/config/dns.html) 获取帮助。

- 在`config.yml`中配置`DnsConfigPath`为dns.json的路径。

- 在所需要启用自定义DNS的节点中，将`EnableDNS`设为true。如设为false或者不填则是使用本机DNS。

- 如果要启用geoip相关配置，请确保`geoip.dat`和`geosite.dat`处于和`config.yml`同一目录。

## DNS解锁样例配置

{
    "servers": [
      "8.8.8.8",
      {
        "address": "1.1.2.2", // 购买的 DNS 解锁提供的 IP
        "port": 53,
        "domains": [
          "geosite:netflix"
        ]
      }
    ]
  }

```

## 设置IPV6优先

- 请先确保主机有ipv6地址，如无，请考虑使用[warp](https://github.com/P3TERX/warp.sh)获取ipv6。

- 在所需要设置IPV6优先的节点中，将`EnableDNS`设为true。

- 在所需要设置IPV6优先的节点中，将`SendIP`设为`"::"`。

- 在所需要设置IPV6优先的节点中，将`DNSType`设为`UseIP`。

至此，XrayR将会优先使用目标网站的ipv6地址进行访问，不会影响默认ipv4站点的访问。可以用于解锁Netflix等需求

## 设置IPV4优先

- 在所需要设置IPV4优先的节点中，将`EnableDNS`设为true。

- 在所需要设置IPV4优先的节点中，将`SendIP`设为`"0.0.0.0"`。

- 在所需要设置IPV4优先的节点中，将`DNSType`设为`UseIP`。









#  results matching ""








# No results matching ""












                [
                    **
                ](https://xrayr-project.github.io/XrayR-doc/devicelimit.html)


                [
                    **
                ](https://xrayr-project.github.io/XrayR-doc/zi-ding-yi-lu-you-gong-neng-shuo-ming.html)






        var gitbook = gitbook || [];
        gitbook.push(function() {
            gitbook.page.hasChanged({"page":{"title":"自定义DNS说明","level":"9.3","depth":1,"next":{"title":"自定义路由功能说明","level":"9.4","depth":1,"path":"gong-neng-shuo-ming/zi-ding-yi-lu-you-gong-neng-shuo-ming.md","ref":"gong-neng-shuo-ming/zi-ding-yi-lu-you-gong-neng-shuo-ming.md","articles":[]},"previous":{"title":"设备连接限制功能说明","level":"9.2","depth":1,"path":"gong-neng-shuo-ming/devicelimit.md","ref":"gong-neng-shuo-ming/devicelimit.md","articles":[]},"dir":"ltr"},"config":{"gitbook":"*","theme":"default","variables":{},"plugins":["hints"],"pluginsConfig":{"hints":{"danger":"fa fa-exclamation-circle","info":"fa fa-info-circle","tip":"fa fa-mortar-board","working":"fa fa-wrench"},"highlight":{},"search":{},"lunr":{"maxIndexSize":1000000,"ignoreSpecialCharacters":false},"sharing":{"facebook":true,"twitter":true,"google":false,"weibo":false,"instapaper":false,"vk":false,"all":["facebook","google","twitter","weibo","instapaper"]},"fontsettings":{"theme":"white","family":"sans","size":2},"theme-default":{"styles":{"website":"styles/website.css","pdf":"styles/pdf.css","epub":"styles/epub.css","mobi":"styles/mobi.css","ebook":"styles/ebook.css","print":"styles/print.css"},"showLevel":false}},"structure":{"langs":"LANGS.md","readme":"README.md","glossary":"GLOSSARY.md","summary":"SUMMARY.md"},"pdf":{"pageNumbers":true,"fontSize":12,"fontFamily":"Arial","paperSize":"a4","chapterMark":"pagebreak","pageBreaksBefore":"/","margin":{"right":62,"left":62,"top":56,"bottom":56}},"styles":{"website":"styles/website.css","pdf":"styles/pdf.css","epub":"styles/epub.css","mobi":"styles/mobi.css","ebook":"styles/ebook.css","print":"styles/print.css"}},"file":{"path":"gong-neng-shuo-ming/dns.md","mtime":"2024-06-16T16:44:04.834Z","type":"markdown"},"gitbook":{"version":"3.2.3","time":"2024-06-16T16:44:29.289Z"},"basePath":"..","book":{"language":""}});
        });

---

*本文档来自 [XrayR 官方文档](https://xrayr-project.github.io/XrayR-doc/)*
