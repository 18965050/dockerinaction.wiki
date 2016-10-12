## 网络

### container网络原型
![container-network-archetype](attachment/img/2/container-network-archetype.png)

#### closed container
只允许container内部的环路网络, 不允许对外网络连接. `--net`标志设置为none

#### bridged container(默认)
桥接网络是container默认的网络类型, 可以通过不使用`--net`或使用`--net bridge`来指定. 
桥接网络中有很多配置, 比如:
- `--hostname`:指定container的hostname
- `--dns`:设置dns服务器,可多个
- `--dns-search`:设置dns查询域
- `--add-host`: 添加host:ip映射
- `-p或--publish <ip>:<hostPort>:<containerPort>`: 用于将外部的ip/port/ip:port绑定到container的某个port上. 
- `-P或--publish-all`: 在image中暴露(expose) ip,port等
- `--expose <port>`:添加暴露某个container port 

如下三种方式可修改bridge interface:
- `--bip`: 可用于修改docker0 的bridge的ip地址
-  `--fixed-cidr`: 可以被分配给container的ip地址范围
- `--mtu`: 最大传输单元

#### joined container
不同container共享相同的ip. 但不同container的内存, 文件系统等等并不共享. 
```shell
docker run -d --name brady --net none alpine:latest nc -l 127.0.0.1:3333

docker run -it --net container:brady alpine:latest netstat –al
```

#### open container
container没有自己的网络, 完全使用宿主机器的网络. 将`--net`配置为`host`即为open container

## 隔离

### 资源

#### 内存
`docker run`或`docker create`命令上添加`-m或--memory`
```shell
<number><optional unit>where unit = b, k, m or g
```

需要注意的是:内存分配不是保留的, 仅仅是保证不会超过

#### cpu
使用`--cpu-shares <integer>`. integer并不是cpu的核数, 而是用于计算所占所有cpu的百分比. 
或使用`--cpuset-cpus`来直接绑定cpu

#### 其他设备
使用`--device <host mount点>:<container mount点>`来挂载设备到相应的container中

#### 共享内存
有时候, 我们需要不同container能够共享内存. 比如生产者/消费者程序等等. 由于内存分配是在容器自己的namespace中, 因此不能共享, 但我们可以通过使用`--ipc`标志来实现内存共享. 
```shell
docker -d -u nobody --name ch6_ipc_producer dockerinaction/ch6_ipc -producer

docker -d --name ch6_ipc_consumer --ipc container:ch6_ipc_producer dockerinaction/ch6_ipc -consumer
```

或者我们也可以使用开放的宿主机内存
```shell
docker -d --name ch6_ipc_producer --ipc host dockerinaction/ch6_ipc –producer

docker -d --name ch6_ipc_consumer --ipc host dockerinaction/ch6_ipc -consumer
```

### 用户
可以通过`-u`标志给container设置uid和gid, 当container访问某个外部资源时, 要求`-u`设置的用户具有对此资源访问的权限

### 调整系统capacity特性
有些系统capacity特性过于敏感, 因此在创建或启动container时是不分配的. 比如:
![dropped-capacity-features](attachment/img/2/dropped-capacity-features.png)

可以通过`--cap-drop`和`--cap-add`来删除或添加某些系统capacity特性

### 让container具有完全的权限
大约在0.6版，privileged被引入docker。
使用该参数，container内的root拥有真正的root权限。
否则，container内的root只是外部的一个普通用户权限。
privileged启动的容器，可以看到很多host上的设备，并且可以执行mount。
甚至允许你在docker容器中启动docker容器。