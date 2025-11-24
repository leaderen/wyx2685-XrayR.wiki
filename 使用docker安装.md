# 使用docker安装

-

                [


                    关于XrayR

                ](https://xrayr-project.github.io/)









- XrayR下载和安装




-

                [


                    下载和安装

                ](https://xrayr-project.github.io/XrayR-doc/)







  -

                [


                    使用一键脚本安装

                ](https://xrayr-project.github.io/XrayR-doc/one-click.html)






  -

                [


                    使用docker安装

                ](https://xrayr-project.github.io/XrayR-doc/docker.html)






  -

                [


                    手动安装

                ](https://xrayr-project.github.io/XrayR-doc/manual.html)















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
        [使用docker安装](https://xrayr-project.github.io/)











# 使用docker安装

镜像地址：[https://github.com/XrayR-project/XrayR/pkgs/container/xrayr](https://github.com/XrayR-project/XrayR/pkgs/container/xrayr)

## docker image tag

`master`: 与项目最新提交保持一致。

`latest`: 最新release版本。

`v*`: release版本号。

## 安装 Docker

### Centos

yum install -y yum-utils
yum-config-manager \
    --add-repo \
    https://download.docker.com/linux/centos/docker-ce.repo
yum install docker-ce docker-ce-cli containerd.io -y
systemctl start docker
systemctl enable docker

```

### Debian / Ubuntu

sudo apt-get update
sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg-agent \
    software-properties-common -y
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"
sudo apt-get install docker-ce docker-ce-cli containerd.io -y
systemctl start docker
systemctl enable docker

```

## 安装Docker-compose

curl -fsSL https://get.docker.com | bash -s docker
curl -L "https://github.com/docker/compose/releases/download/1.26.1/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
chmod +x /usr/local/bin/docker-compose

```

## Docker-compose 安装XrayR (推荐)

- `git clone https://github.com/XrayR-project/XrayR-release`

- `cd XrayR-release`

- 编辑配置文件：`config.yml`，详见：[配置文件说明](https://xrayr-project.github.io/xrayr-pei-zhi-wen-jian-shuo-ming/config.html)

- 启动docker：`docker-compose up -d`

## Docker run 安装XrayR

请注意指定`config.yml`目录。

docker pull ghcr.io/xrayr-project/xrayr:latest && docker run --restart=always --name xrayr -d -v ${PATH_TO_CONFIG}/config.yml:/etc/XrayR/config.yml --network=host ghcr.io/xrayr-project/xrayr:latest

```

## 更新XrayR

docker-compose仅需两条简单通用的命令即可实现更新、删除容器并重启。更新软件后`config.yml`不会被更新覆盖。

注意在 docker-compose.yml 所在的目录下执行：

docker-compose pull
docker-compose up -d

```









#  results matching ""








# No results matching ""












                [
                    **
                ](https://xrayr-project.github.io/XrayR-doc/one-click.html)


                [
                    **
                ](https://xrayr-project.github.io/XrayR-doc/manual.html)






        var gitbook = gitbook || [];
        gitbook.push(function() {
            gitbook.page.hasChanged({"page":{"title":"使用docker安装","level":"2.1.2","depth":2,"next":{"title":"手动安装","level":"2.1.3","depth":2,"path":"xrayr-xia-zai-he-an-zhuang/install/manual.md","ref":"xrayr-xia-zai-he-an-zhuang/install/manual.md","articles":[]},"previous":{"title":"使用一键脚本安装","level":"2.1.1","depth":2,"path":"xrayr-xia-zai-he-an-zhuang/install/one-click.md","ref":"xrayr-xia-zai-he-an-zhuang/install/one-click.md","articles":[]},"dir":"ltr"},"config":{"gitbook":"*","theme":"default","variables":{},"plugins":["hints"],"pluginsConfig":{"hints":{"danger":"fa fa-exclamation-circle","info":"fa fa-info-circle","tip":"fa fa-mortar-board","working":"fa fa-wrench"},"highlight":{},"search":{},"lunr":{"maxIndexSize":1000000,"ignoreSpecialCharacters":false},"sharing":{"facebook":true,"twitter":true,"google":false,"weibo":false,"instapaper":false,"vk":false,"all":["facebook","google","twitter","weibo","instapaper"]},"fontsettings":{"theme":"white","family":"sans","size":2},"theme-default":{"styles":{"website":"styles/website.css","pdf":"styles/pdf.css","epub":"styles/epub.css","mobi":"styles/mobi.css","ebook":"styles/ebook.css","print":"styles/print.css"},"showLevel":false}},"structure":{"langs":"LANGS.md","readme":"README.md","glossary":"GLOSSARY.md","summary":"SUMMARY.md"},"pdf":{"pageNumbers":true,"fontSize":12,"fontFamily":"Arial","paperSize":"a4","chapterMark":"pagebreak","pageBreaksBefore":"/","margin":{"right":62,"left":62,"top":56,"bottom":56}},"styles":{"website":"styles/website.css","pdf":"styles/pdf.css","epub":"styles/epub.css","mobi":"styles/mobi.css","ebook":"styles/ebook.css","print":"styles/print.css"}},"file":{"path":"xrayr-xia-zai-he-an-zhuang/install/docker.md","mtime":"2024-06-16T16:44:04.834Z","type":"markdown"},"gitbook":{"version":"3.2.3","time":"2024-06-16T16:44:29.289Z"},"basePath":"../..","book":{"language":""}});
        });

---

*本文档来自 [XrayR 官方文档](https://xrayr-project.github.io/XrayR-doc/)*
