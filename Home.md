Welcome to the dubbodemo wiki!

环境
centos 7
idea 

启动zookeeper服务
```sh
./zkServer.sh start
```

创建maven工程dubbodemo
模块
- api 接口
- provider 接口实现
- consumer 接口调用

provider和consumer模块依赖api模块

provider模块配置zookeeper和dubbo的服务，以及bean信息，启动provider模块提供服务
consumer模块配置zookeeper

