peerfinder 是一个k8s的扩容**实验性**项目,具体可以参考[peer-finder](https://github.com/kubernetes-retired/contrib/tree/master/peer-finder)

## 镜像版本解释
目前Nacos K8S演示的例子里面,有两个版本的peerfinder镜像
* latest
* 1.0

建议都使用1.0版本的镜像,里面增加了可以自定义填写k8s的cluster域名,latest版本默认都是cluster.local

## 插件参数
DOMAIN_NAME:自定义域名参数,可以参考nacos-pvc-nfs例子,这个参数仅仅在peerfinder镜像有用.
SERVICE_NAME:nacos在k8s里面的service名称,可以参考nacos-pvc-nfs例子

