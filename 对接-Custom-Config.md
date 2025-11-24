# 对接 Custom Config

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
        [对接 Custom Config](https://xrayr-project.github.io/)











# 对接SSPanel Custom Config

对于SSPanel-UIM >= 2021.11的版本中自动启用Custom_config的配置方法，请查看以下配置，正确配置节点信息。或者查看SSPanel相关文档：[https://wiki.sspanel.org/#/custom-config](https://wiki.sspanel.org/#/custom-config)。

# Shadowsocks

{
    "offset_port_user": "12345", //前端/订阅中下发的端口
    "offset_port_node": "12345", //节点服务器下发的端口
    "server_user": "hk.domain.com", //前端/订阅中下发的服务器地址
    "method": "chacha20-ietf-poly1305" // `aes-128-gcm`, `aes-256-gcm`,`chacha20-ietf-poly1305`, `2022-blake3-aes-128-gcm`, `2022-blake3-aes-256-gcm`之一
}

```

# V2ray

alterId设为0，则自动启用VMessAEAD。

**
 注意：VMESS AEAD 将在 2022 年 1 月 1 日强制启用 请注意更新服务端配置，设置alterId = 0

## tcp示例

{
    "offset_port_node": "12345",
    "server_sub": "hk.domain.com",
    "alter_id": "0",
    "network": "tcp",
    "security": "none"
}

```

## tcp+http示例

{
    "offset_port_node": "12345",
    "server_sub": "hk.domain.com",
    "alter_id": "0",
    "network": "tcp",
    "security": "none",
    "header": {
        "type": "http",
        "request": {
            "path": ["/"],
              "headers": {
                "Host": ["www.baidu.com"]
            }
        },
        "response": {}
    }
}

```

## tcp+tls示例

{
    "offset_port_node": "443",
    "server_sub": "hk.domain.com",
    "host": "hk.domain.com",
    "alter_id": "0",
    "network": "tcp",
    "security": "tls"
}

```

## ws示例

{
    "offset_port_node": "80",
    "server_sub": "hk.domain.com",
    "host": "hk.domain.com",
    "alter_id": "0",
    "network": "ws",
    "security": "none",
    "path": "/v2ray"
}

```

## ws+tls示例

{
    "offset_port_node": "443",
    "server_sub": "hk.domain.com",
    "host": "hk.domain.com",
    "alter_id": "0",
    "network": "ws",
    "security": "tls",
    "path": "/v2ray"
}

```

## grpc+tls示例

{
    "offset_port_node": "443",
    "server_sub": "hk.domain.com",
    "host": "hk.domain.com",
    "alter_id": "0",
    "network": "grpc",
    "security": "tls",
    "servicename": "some_name"
}

```

## 中转端口示例

在任一配置中设置`offset_port_user`为用户连接端口

{
    "offset_port_user": "8888",
    "offset_port_node": "12345",
    "server_sub": "hk.domain.com",
    "alter_id": "0",
    "network": "tcp",
    "security": "none"
}

```

此时用户连接端口为8888，节点监听端口为12345

## 启用vless

在任一配置中设置 `enable_vless: "1"` 为用户连接端口

{
    "offset_port_node": "443",
    "server_sub": "hk.domain.com",
    "host": "hk.domain.com",
    "alter_id": "0",
    "network": "tcp",
    "security": "tls",
    "enable_vless": "1"
}

```

请开启vless同时务必使用tls或者xtls。

## 启用xtls

在任一配置中设置`security: xtls`。

{
    "offset_port_node": "443",
    "server_sub": "hk.domain.com",
    "host": "hk.domain.com",
    "alter_id": "0",
    "network": "tcp",
    "security": "xtls",
    "enable_vless": "1"
}

```

# Trojan

## tcp示例

{
    "offset_port_node": "443",
    "server_sub": "hk.domain.com",
    "host": "hk.domain.com"
}

```

## grpc示例

{
    "offset_port_node": "443",
    "server_sub": "hk.domain.com",
    "host": "hk.domain.com",
    "grpc": "1",
    "servicename": "some_name"
}

```

## Trojan-go ws示例

{
    "offset_port_node": "443",
    "server_sub": "hk.domain.com",
    "host": "hk.domain.com",
    "network": "ws",
    "path": "/path"
}

```

## 中转示例

在任一配置中设置`offset_port_user`为用户连接端口

{
    "offset_port_user": "443",
    "offset_port_node": "12345",
    "server_sub": "hk.domain.com",
    "host": "hk.domain.com"
}

```

此时用户连接443，节点监听12345

## 启用xtls

在任一配置中设置`enable_xtls: 1`。

{
    "offset_port_node": "443",
    "server_sub": "hk.domain.com",
    "host": "hk.domain.com",
    "enable_xtls": "1"
}

```









#  results matching ""








# No results matching ""












                [
                    **
                ](https://xrayr-project.github.io/XrayR-doc/)


                [
                    **
                ](https://xrayr-project.github.io/XrayR-doc/v2ray.html)






        var gitbook = gitbook || [];
        gitbook.push(function() {
            gitbook.page.hasChanged({"page":{"title":"对接 Custom Config","level":"4.1.1","depth":2,"next":{"title":"对接V2ray (已废弃)","level":"4.1.2","depth":2,"path":"dui-jie-sspanel/sspanel/v2ray.md","ref":"dui-jie-sspanel/sspanel/v2ray.md","articles":[]},"previous":{"title":"基本对接配置","level":"4.1","depth":1,"path":"dui-jie-sspanel/sspanel/README.md","ref":"dui-jie-sspanel/sspanel/README.md","articles":[{"title":"对接 Custom Config","level":"4.1.1","depth":2,"path":"dui-jie-sspanel/sspanel/sspanel_custom_config.md","ref":"dui-jie-sspanel/sspanel/sspanel_custom_config.md","articles":[]},{"title":"对接V2ray (已废弃)","level":"4.1.2","depth":2,"path":"dui-jie-sspanel/sspanel/v2ray.md","ref":"dui-jie-sspanel/sspanel/v2ray.md","articles":[]},{"title":"对接Trojan (已废弃)","level":"4.1.3","depth":2,"path":"dui-jie-sspanel/sspanel/trojan.md","ref":"dui-jie-sspanel/sspanel/trojan.md","articles":[]},{"title":"对接Shadowsocks (已废弃)","level":"4.1.4","depth":2,"path":"dui-jie-sspanel/sspanel/shadowsocks.md","ref":"dui-jie-sspanel/sspanel/shadowsocks.md","articles":[]}]},"dir":"ltr"},"config":{"gitbook":"*","theme":"default","variables":{},"plugins":["hints"],"pluginsConfig":{"hints":{"danger":"fa fa-exclamation-circle","info":"fa fa-info-circle","tip":"fa fa-mortar-board","working":"fa fa-wrench"},"highlight":{},"search":{},"lunr":{"maxIndexSize":1000000,"ignoreSpecialCharacters":false},"sharing":{"facebook":true,"twitter":true,"google":false,"weibo":false,"instapaper":false,"vk":false,"all":["facebook","google","twitter","weibo","instapaper"]},"fontsettings":{"theme":"white","family":"sans","size":2},"theme-default":{"styles":{"website":"styles/website.css","pdf":"styles/pdf.css","epub":"styles/epub.css","mobi":"styles/mobi.css","ebook":"styles/ebook.css","print":"styles/print.css"},"showLevel":false}},"structure":{"langs":"LANGS.md","readme":"README.md","glossary":"GLOSSARY.md","summary":"SUMMARY.md"},"pdf":{"pageNumbers":true,"fontSize":12,"fontFamily":"Arial","paperSize":"a4","chapterMark":"pagebreak","pageBreaksBefore":"/","margin":{"right":62,"left":62,"top":56,"bottom":56}},"styles":{"website":"styles/website.css","pdf":"styles/pdf.css","epub":"styles/epub.css","mobi":"styles/mobi.css","ebook":"styles/ebook.css","print":"styles/print.css"}},"file":{"path":"dui-jie-sspanel/sspanel/sspanel_custom_config.md","mtime":"2024-06-16T16:44:04.834Z","type":"markdown"},"gitbook":{"version":"3.2.3","time":"2024-06-16T16:44:29.289Z"},"basePath":"../..","book":{"language":""}});
        });

---

*本文档来自 [XrayR 官方文档](https://xrayr-project.github.io/XrayR-doc/)*
