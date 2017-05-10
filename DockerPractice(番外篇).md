## docker介绍

### 什么是docker

![vm-archetecture](attachment/img/dockerpractice/vm-archetecture.png)

![docker-archetecture](attachment/img/dockerpractice/docker-archetecture.png)

### 为什么docker
- 更快速的交付和部署
- 更高效的虚拟化
- 更轻松的迁移和扩展
- 更简单的管理


| 特性 | 容器 | vm |
|-------:|-------:|-------:|
| 启动 | 秒级 | 分钟级 |
| 硬盘使用 | 一般为 MB | 一般为 GB |
| 性能 | 接近原生 |弱于 |
| 系统支持量 | 单机支持上千个容器 | 一般几十个 |

## 基本概念
- 镜像(image): 只读的模板,用来创建Docker容器
- 容器(container): 运行应用. 它可以被启动、开始、停止、删除。每个容器都是
相互隔离的、保证安全的平台
- 仓储(repository): 存放镜像文件的场所. 分为公开仓库（Public）和私有仓库（Private）两种形式

**注：镜像是只读的，容器在启动的时候创建一层可写层作为最上层。**

## 镜像

### 获取镜像
`docker pull`

### 列出本地镜像
`docker images`

### 创建镜像
- 通过修改已有镜像创建

	```shell
	# 也可以通过指定名称 --name的方式
	docker run -t -i training/sinatra /bin/bash
	gem install json
	docker commit -m "Added json gem" -a "Docker Newbee" 0b2616b0e5a8 ouruser/sinatra:v2	
	```

- 利用 Dockerfile 来创建镜像

	```shell
	# This is a comment
	FROM ubuntu:14.04
	MAINTAINER Docker Newbee <newbee@docker.com>
	RUN apt-get -qq update
	RUN apt-get -qqy install ruby ruby-dev
	RUN gem install sinatra
	```

	再使用`docker build`来运行Dockerfile

	```shell
	# 也可通过-f来指定名称
	docker build -t="ouruser/sinatra:v2" .
	```

	**注意一个镜像不能超过 127 层**

	`docker tag`可用于给某个镜像打标签

- 从本地文件系统导入: 先下载镜像文件, 通过`docker import导入`

	```shell
	cat ubuntu-14.04-x86_64-minimal.tar.gz |docker import - ubuntu:14.04
	```

	`docker push`用于上传镜像

	`docker save`用于导出一个镜像到文件(注意和`docker export`的区别, docker export用于container)

	`docker load`用于加载镜像(一般配合`docker save`使用, 不会丢失镜像的历史层. 而`docker export`一般配合`docker import`使用, 会丢失镜像历史)
 
### 移除本地镜像
`docker rmi`
**注意：在删除镜像之前要先用 docker rm 删掉依赖于这个镜像的所有容器**

### 镜像的实现原理
每个镜像都由很多层次构成，Docker 使用 Union FS 将这些不同的层结合到一个镜像中去。

通常 Union FS 有两个用途, 一方面可以实现不借助 LVM、RAID 将多个 disk 挂到同一个目录下,另一个更常用的就是将一个只读的分支和一个可写的分支联合在一起

## container

### 启动
启动容器有两种方式:
- 新建并启动: `docker run`
	
	docker run 的处理流程包括
	1. 检查本地是否存在指定的镜像，不存在就从公有仓库下载启动
	2. 利用镜像创建并启动一个容器
	3. 分配一个文件系统，并在只读的镜像层外面挂载一层可读写层
	4. 从宿主主机配置的网桥接口中桥接一个虚拟接口到容器中去
	5. 从地址池配置一个 ip 地址给容器
	6. 执行用户指定的应用程序
	7. 执行完毕后容器被终止
	
- 启动已终止容器: `docker start`.

### 后台运行
使用`-d`或`--detach`参数. 这时, 要获取容器的输出可使用`docker logs [containerId or name]`

### 停止容器
`docker stop`. 可以通过`docker ps -a`查看所有容器, `docker restart`重启所有容器

### 进入容器
当使用`-d`参数启动或运行容器时, 容器启动后会进入后台. 某些时候需要进入容器进行操作,有很多种方法，包括使用 docker attach 命令或 nsenter 工具等
- `docker attach [containerId or name]`: 需要注意的是: 使用 attach 命令有时候并不方便。当多个窗口同时 attach 到同一个容器的时候，所有窗口都会同步显示。当某个窗口因命令阻塞时,其他窗口也无法执行操作了
- nsenter: 示例如下:

	```shell
	# 先下载centos最新版
	docker pull centos

	# 运行
	docker run -idt centos

	# 查看运行centos容器的pid
	docker inspect --format "{{ .State.Pid }}" b9d71af42d3f
	
	# nsenter attache到此进程中
	nsenter --target 4001 --mount --uts --ipc --net --pid
	```

	另外, https://raw.githubusercontent.com/yeasy/docker_practice/master/_local/.bashrc_docker 提供了以shell脚本,可非常方便attach操作

### 导入和导出
`docker export`导出容器, `docker import`导入容器

### 删除容器
`docker rm`用于删除一个Exit状态的容器, 可加`-f`强制删除

使用`docker rm [-f] $(docker ps -a -q)`删除所有容器

## 仓储
仓库（Repository）是集中存放镜像的地方. 
一个容易混淆的概念是注册服务器（Registry）。实际上注册服务器是管理仓库的具体服务器，每个服务器上可以有多个仓库，而每个仓库下面有多个镜像。从这方面来说，仓库可以被认为是一个具体的项目或目录。例如对于仓库地址dl.dockerpool.com/ubuntu 来说， dl.dockerpool.com 是注册服务器地址， ubuntu 是仓库名。

### docker hub
docker hub是docker官方维护的一个公共仓储. 在进行`docker push`等操作时需要先运行`docker login`来登录(在docker hub中需要注册自己的账号)

docker hub中将镜像资源分为两类: 一种是类似 centos 这样的基础镜像，被称为基础或根镜像。这些基础镜像是由 Docker 公司创建、验证、支持、提供。这样的镜像往往使用单个单词作为名字。 还有一种类型，比如tianon/centos 镜像，它是由 Docker 的用户创建并维护的，往往带有用户名称前缀。可以通过前缀 user_name/ 来指定使用某个用户提供的镜像，比如 tianon用户。

也可通过`--filter|-f`参数来限制查询范围. 比如
```shell
# 查询stars为1000以上的image
docker search -f=stars=1000 centos 
```

docker hub还提供了自动构建的功能(即webhook功能),一般可以绑定github上的仓储, 实现当github有源码提交(一般是Docfile), 进行自动image构建

### 私有仓储
docker hub提供了一个registry镜像用于创建私有仓储. 默认情况下，仓库会被创建在容器的 /tmp/registry 下。可以通过 -v 参数来将镜像文件存放在本地的指定路径。

```shell
# 安装并运行registry
docker run -d -p 5000:5000 registry

# 先修改来源为registry地址
docker tag test 192.168.7.26:5000/test

# push到repository上,push会依据image的ip上传到registry中
docker push 192.168.7.26:5000/test

# 查看是否push上去
curl http://192.168.7.26:5000/v1/search

# 下载到另一台机器上
docker pull 192.168.7.26:5000/test
```

docker-registry还提供了配置文件的模板, 可通过`-e DOCKER_REGISTRY_CONFIG`让docker 运行registry时加载配置文件

## 数据管理

### volume
数据卷是一个可供一个或多个容器使用的特殊目录，它绕过 UFS，可以提供很多有用的特性:
- 数据卷可以在容器之间共享和重用
- 对数据卷的修改会立马生效
- 对数据卷的更新，不会影响镜像
- 数据卷默认会一直存在，即使容器被删除

#### 添加/删除卷
```shell
docker run -d -P --name web -v /webapp training/webapp python app.py

# 查看卷
docker exec web ls /

# 输出
...
/webapp
```

可以通过多个`-v|--volume`添加多个卷

删除容器的时候, 通过`-v`标识来删除对应的卷

#### 挂载主机目录作为数据卷
```shell
# 挂载本地目录/src/webapp到container中的/opt/webapp
docker run -d -P --name web -v /src/webapp:/opt/webapp training/webapp python app.py
```

这种方式对于开发测试很方便, 但需要注意:
- Dockerfile不支持这种用法
- Docker 挂载数据卷的默认权限是读写，用户也可以通过 :ro 指定为只读

#### 查看数据卷
通过`docker inspect`命令进行查看

#### 挂载单个主机文件作为数据卷
`-v`参数也可以挂载单个文件作为数据卷

### volume容器
如果你有一些持续更新的数据需要在容器之间共享，最好创建数据卷容器。
- 先创建一个container, 挂载volume
- 其他容器通过`--volume-from`参数来运行,这样数据就会使用volume容器

```shell
#创建volume container
docker run -d -v /dbdata --name dbdata training/postgres echo Data-only container for postgres

# 挂载
docker run -d --volumes-from dbdata --name db1 training/postgres

docker run -d --volumes-from dbdata --name db2 training/postgres
```

如果要删除一个数据卷，必须在删除最后一个还挂载着它的容器时使用 `docker rm -v` 命令来指定同时删除关联的容器。(对于上面的例子来说, 对dbdata使用`docker rm -v`会删除数据卷)

#### 利用数据卷容器来备份、恢复、迁移数据卷
```shell
########################备份##########################

# 创建一个volume container, 并映射主机目录和container目录
docker run --volumes-from dbdata -v $(pwd):/backup ubuntu

# 在container中此volume中打包文件, 打包后主机$(pwd)目录下也会存在此文件
tar cvf /backup/backup.tar /dbdata

########################恢复##########################
# 创建一个新的volume container
docker run -v /dbdata --name dbdata2 ubuntu /bin/bash

# 在容器中解压打包文件, 就可以了
docker run --volumes-from dbdata2 -v $(pwd):/backup busybox tar xvf

########################验证##########################
docker run --volumes-from dbdata2 busybox /bin/ls /dbdata
````

## 网络
**网上有些关于docker network命令的资料可以参考下(http://www.zslin.com/web/article/detail/62).**

### 外部访问容器
运行容器时可指定`-p ip:hostPort:containerPort | ip::containerPort | hostPort:containerPort`来映射主机端口到container端口, 前面的主机端口也可以省略, 这样会随机分配个主机端口到对应的container端口. `-P`则是对container暴露出来的所有端口随机分配主机映射端口. 

`-p`参数可以多次使用

可以使用`docker port`来查看container端口映射情况
```shell
docker port web
# 输出(cotainer port --> host port)
5000/tcp -> 0.0.0.0:3888

docker port web 5000
# 输出
0.0.0.0:3888
``` 

### 容器互联
首先注意`-rm`参数不能和`-d`参数一起运行

使用 `--link containerName|alias` 参数可以让容器之间安全的进行交互. 
```shell
# 先创建一个容器
docker run -d --name db training/postgres

# 进行关联
docker run -d -P --name web --link db:db training/webapp python app.py
```

容器关联后, Docker通过2种方式将被关联容器信息公开给关联者
- 环境变量: 以`alias大写_`的方式
- /etc/host: 关联者容器的此文件会添加被关联容器的host信息

## 高级网络配置
当 Docker 启动时，会自动在主机上创建一个 docker0 虚拟网桥，实际上是Linux 的一个 bridge，可以理解为一个软件交换机。它会在挂载到它的网口之间进行转发. 同时，Docker 随机分配一个本地未占用的私有网段（在 RFC1918 中定义）中的一个地址给 docker0 接口。比如典型的 172.17.42.1 ，掩码为255.255.0.0 。此后启动的容器内的网口也会自动分配一个同一网段（ 172.17.0.0/16 ）的地址.
当创建一个 Docker 容器的时候，同时会创建了一对 veth pair 接口（当数据包发送到一个接口时，另外一个接口也可以收到相同的数据包）。这对接口一端在容器内，即 eth0 ；另一端在本地并被挂载到 docker0 网桥，名称以 veth 开头（例如 vethAQI2QT ）。通过这种方式，主机可以跟容器通信，容器之间也可以相互通信。Docker 就创建了在主机和所有容器之间一个虚拟共享网络。
![docker-network](attachment/img/dockerpractice/docker-network.png)

### 快速配置指南
下面是一个跟 Docker 网络相关的命令列表。
其中有些命令选项只有在 Docker 服务启动的时候才能配置，而且不能马上生效。
- -b BRIDGE or --bridge=BRIDGE --指定容器挂载的网桥
- --bip=CIDR --定制 docker0 的掩码
- -H SOCKET... or --host=SOCKET... --Docker 服务端接收命令的通道
- --icc=true|false --是否支持容器之间进行通信
- --ip-forward=true|false --请看下文容器之间的通信
- --iptables=true|false --是否允许 Docker 添加 iptables 规则
- --mtu=BYTES --容器网络中的 MTU

下面2个命令选项既可以在启动服务时指定，也可以 Docker 容器启动（ `docker run` ）时候指定。在 Docker 服务启动的时候指定则会成为默认值，后面执行`docker run` 时可以覆盖设置的默认值。
- --dns=IP_ADDRESS... --使用指定的DNS服务器
- --dns-search=DOMAIN... --指定DNS搜索域

最后这些选项只有在 `docker run` 执行时使用，因为它是针对容器的特性内容。
- -h HOSTNAME or --hostname=HOSTNAME --配置容器主机名
- --link=CONTAINER_NAME:ALIAS --添加到另一个容器的连接
- --net=bridge|none|container:NAME_or_ID|host --配置容器的桥接模式
- -p SPEC or --publish=SPEC --映射容器端口到宿主主机
- -P or --publish-all=true|false --映射容器所有端口到宿主主机

### 配置DNS
新创建出来的容器DNS解析文件(/etc/resolve.conf)是从宿主机器中拷贝过来的. 
如果用户想要手动指定容器的配置，可以利用下面的选项。
- -h HOSTNAME or --hostname=HOSTNAME 设定容器的主机名，它会被写到容器内的 /etc/hostname 和 /etc/hosts 。但它在容器外部看不到，既不会在docker ps 中显示，也不会在其他的容器的 /etc/hosts 看到。
- --link=CONTAINER_NAME:ALIAS 选项会在创建容器的时候，添加一个其他容器的主机名到 /etc/hosts 文件中，让新容器的进程可以使用主机名 ALIAS 就可以连接它。
- --dns=IP_ADDRESS 添加 DNS 服务器到容器的 /etc/resolv.conf 中，让容器用这个服务器来解析所有不在 /etc/hosts 中的主机名。
- --dns-search=DOMAIN 设定容器的搜索域，当设定搜索域为 .example.com时，在搜索一个名为 host 的主机时，DNS 不仅搜索host，还会搜索host.example.com 。 注意：如果没有上述最后 2 个选项，Docker 会默认用主机上的 /etc/resolv.conf 来配置容器。

### 容器访问控制
#### 容器访问外部网络
容器要想访问外部网络，需要本地系统的转发支持。可通过如下命令检测
```shell
sysctl net.ipv4.ip_forward

# 返回1表示开启转发,0表示未开启
```

容器可通过`--ip-forward=true`参数配置来支持转发

#### 容器之间访问
容器之间相互访问，需要两方面的支持:
- 容器的网络拓扑是否已经互联。默认情况下，所有容器都会被连接到docker0 网桥上
- 本地系统的防火墙软件 -- iptables 是否允许通过

##### 是否访问所有端口
当启动 Docker 服务时候，默认会添加一条转发策略到 iptables 的 FORWARD 链上。策略为通过（ ACCEPT ）还是禁止（ DROP ）取决于配置 --icc=true （缺省值）还是 --icc=false 。当然，如果手动指定 --iptables=false 则不会添加 iptables 规则. 可见，默认情况下，不同容器之间是允许网络互通的。

如果要求默认不支持容器互通, 可在docker启动配置文件(比如/usr/lib/systemd/system/docker.service中配置DOCKER_OPTS=--icc=false 来禁止它)

##### 是否访问指定端口
先通过`--icc=false`参数配置禁止容器相互访问, 再通过`--link=CONTAINER_NAME:ALIAS`选项来访问容器的开放端口. 最终的结果会类似于:
![visit-spec-port-iptables-example](attachment/img/dockerpractice/visit-spec-port-iptables-example.png)

### 配置 docker0 网桥
Docker 默认指定了 docker0 接口 的 IP 地址和子网掩码，让主机和容器之间可以通过网桥相互通信，它还给出了 MTU（接口允许接收的最大传输单元），通常是 1500 Bytes，或宿主主机网络路由上支持的默认值。这些值都可以在docker服务启动的时候进行配置。
- --bip=CIDR -- IP 地址加掩码格式，例如 192.168.1.5/24
- --mtu=BYTES -- 覆盖默认的 Docker mtu 配置

### 自定义网桥
除了默认的 docker0 网桥，用户也可以指定网桥来连接各个容器。

1. 在启动 Docker 服务的时候，使用 `-b BRIDGE` 或 `--bridge=BRIDGE` 来指定使用的网桥。
如果服务已经运行，那需要先停止服务，并删除旧的网桥。
```shell
$ sudo service docker stop
$ sudo ip link set dev docker0 down
$ sudo brctl delbr docker0
```

2. 然后创建一个网桥 bridge0 。
```shell
$ sudo brctl addbr bridge0
$ sudo ip addr add 192.168.5.1/24 dev bridge0
$ sudo ip link set dev bridge0 up
```

3. 查看确认网桥创建并启动。
```shell
ip addr show bridge0
```

4. 启动docker时添加`DOCKER_OPTS="-b=bridge0"`配置参数


## 安全
评估 Docker 的安全性时，主要考虑三个方面:
- 由内核的名字空间和控制组机制提供的容器内在安全
- Docker 程序（特别是服务端）本身的抗攻击性(由谁来运行docker服务和docker容器的权限管理)
- 内核安全性的加强机制对容器安全性的影响

### namespace和cgroup

#### namespace
namespace提供了最基础也是最直接的隔离，在容器中运行的进程不会被运行在主机上的进程和其它容器发现和作用。

每个容器都有自己独有的网络栈，意味着它们不能访问其他容器的 sockets 或接口。不过，如果主机系统上做了相应的设置，容器可以像跟主机交互一样的和其他容器交互。当指定公共端口或使用 links 来连接 2 个容器时，容器就可以相互通信了

从网络架构的角度来看，所有的容器通过本地主机的网桥接口相互通信，就像物理机器通过物理交换机通信一样。

内核名字空间从 2.6.15 版本（2008 年 7 月发布）之后被引入，数年间，这些机制的可靠性在诸多大型生产系统中被实践验证。

实际上，名字空间的想法和设计提出的时间要更早，最初是为了在内核中引入一种机制来实现 OpenVZ 的特性。 而 OpenVZ 项目早在 2005 年就发布了，其设计和实现都已经十分成熟。

#### cgroup
cgroup负责实现资源的审计和限制. 

它提供了很多有用的特性；以及确保各个容器可以公平地分享主机的内存、CPU、磁盘 IO 等资源；当然，更重要的是，控制组确保了当容器内的资源使用产生压力时不会连累主机系统。

### Docker服务端的防护
主要解决两个问题:
- 将容器的 root 用户映射到本地主机上的非 root 用户，减轻容器和主机之间因权限提升而引起的安全问题；
- 允许 Docker 服务端在非 root 权限下运行，利用安全可靠的子进程来代理执行需要特权权限的操作。这些子进程将只允许在限定范围内进行操作，例如仅仅负责虚拟网络设定或文件系统管理、配置操作等。

## Dockerfile
Dockerfile 由一行行命令语句组成，并且支持以 # 开头的注释行。

一般的，Dockerfile 分为四部分：基础镜像信息、维护者信息、镜像操作指令和容器启动时执行指令。

### 指令

#### FROM
- 格式: `FROM <image>` 或 `FROM <image>:<tag>`
- 说明: 第一条指令必须为 FROM 指令。并且，如果在同一个Dockerfile中创建多个镜像时，可以使用多个 FROM 指令（每个镜像一次）。

#### MAINTAINER
- 格式: `MAINTAINER <name>`
- 说明: 指定维护者信息

#### RUN
- 格式: `RUN <command>` 或 `RUN ["executable", "param1", "param2"]`
- 说明: 前者将在 shell 终端中运行命令，即 /bin/sh -c ；后者则使用 exec 执行。指定使用其它终端可以通过第二种方式实现，例如 `RUN ["/bin/bash", "-c","echo hello"]`

#### CMD
- 格式: 支持三种
	- `CMD ["executable","param1","param2"]`: 使用exec执行, 推荐方式
	- `CMD command param1 param2`: 在 /bin/sh 中执行，提供给需要交互的应用
	- `CMD ["param1","param2"]`: 提供给 ENTRYPOINT 的默认参数
- 说明: 指定启动容器时执行的命令，每个 Dockerfile 只能有一条 CMD 命令。如果指定了多条命令，只有最后一条会被执行。如果用户启动容器时候指定了运行的命令，则会覆盖掉 CMD 指定的命令。

#### EXPOSE
- 格式: `EXPOSE <port> [<port>...]`
- 说明: 告诉 Docker 服务端容器暴露的端口号，供互联系统使用。在启动容器时需要通过 `-P`，Docker 主机会自动分配一个端口转发到指定的端口。

#### ENV
- 格式: `ENV <key> <value>`
- 说明: 指定一个环境变量，会被后续 RUN 指令使用,并在容器运行时保持

#### ADD
- 格式: `ADD <src> <dest>`
- 说明:　该命令将复制指定的 `<src>` 到容器中的`<dest>` 。 其中 `<src>` 可以是Dockerfile所在目录的一个相对路径；也可以是一个 URL；还可以是一个 tar 文件(自动解压为目录). **和下面的COPY命令比较, ADD命令多了下载URL和解压, 其余一样**

#### COPY
- 格式: `COPY <src> <dest>`
- 说明: 复制本地主机的 `<src>` （为 Dockerfile 所在目录的相对路径）到容器中的`<dest>`

#### ENTRYPOINT
- 格式: `ENTRYPOINT ["executable", "param1", "param2"]`或`ENTRYPOINT command param1 param2 （shell中执行）`
- 说明: 配置容器启动后执行的命令，并且不可被 docker run 提供的参数覆盖. 每个 Dockerfile 中只能有一个 ENTRYPOINT ，当指定多个时，只有最后一个起效

#### VOLUME
- 格式: `VOLUME ["/data"]`
- 说明: 创建一个可以从本地主机或其他容器挂载的挂载点，一般用来存放数据库和需要保持的数据等

#### USER
- 格式: `USER daemon`
- 说明: 指定运行容器时的用户名或 UID，后续的 RUN 也会使用指定用户。

#### WORKDIR
- 格式: `WORKDIR /path/to/workdir`
- 说明: 为后续的 `RUN` 、 `CMD` 、 `ENTRYPOINT`指令配置工作目录. 可以使用多个 WORKDIR 指令，后续命令如果参数是相对路径，则会基于之前命令指定的路径

#### ONBUILD
- 格式: `ONBUILD [INSTRUCTION]`
- 说明: 配置当所创建的镜像作为其它新创建镜像的基础镜像时，所执行的操作指令. ONBUILD指令会在新镜像Dockerfile FROM指令执行后运行.

#### LABEL
- 格式: `LABEL <key>=<value> <key>=<value> ...`
- 说明:  一个dockerfile中可以包含多个LABEL指令，但官方文档中建议尽量只使用一个。LABEL指令会继承基础镜像中的LABEL并覆盖同名key

### 构建
编写完成 Dockerfile 之后，可以通过 docker build 命令来创建镜像。

基本的格式为 docker build [选项] 路径 ，该命令将读取指定路径下（包括子目录）的 Dockerfile，并将该路径下所有内容发送给 Docker 服务端，由服务端来创建镜像。因此一般建议放置 Dockerfile 的目录为空目录。也可以通过.dockerignore 文件（每一行添加一条匹配模式）来让 Docker 忽略路径下的目录和文件。

## 底层实现
Docker 底层的核心技术包括四部分内容:
- 名字空间(Namespaces)
- 控制组(cgroup)
- Union 文件系统(UFS)
- 容器格式(Container format)

### 基本架构
Docker 采用了 C/S架构，包括客户端和服务端。 Docker daemon 作为服务端接受来自客户的请求，并处理这些请求（创建、运行、分发容器）。 客户端和服务端既可以运行在一个机器上，也可通过 socket 或者 RESTful API 来进行通信

![docker-base-archetecture](attachment/img/dockerpractice/docker-base-archetecture.png)

### namespace
namespace起到了容器相互隔离的作用. 

### pid namespace
不同用户的进程就是通过 pid 名字空间隔离开的，且不同名字空间中可以有相同pid。所有的 LXC 进程在 Docker 中的父进程为Docker进程，每个 LXC 进程具有不同的名字空间。同时由于允许嵌套，因此可以很方便的实现嵌套的 Docker 容器。

#### net namespace
有了 pid 名字空间, 每个名字空间中的 pid 能够相互隔离，但是网络端口还是共享host 的端口。网络隔离是通过 net 名字空间实现的， 每个 net 名字空间有独立的网络设备, IP 地址, 路由表, /proc/net 目录。这样每个容器的网络就能隔离开来。Docker 默认采用 veth 的方式，将容器中的虚拟网卡同 host 上的一 个Docker 网桥docker0 连接在一起。

#### ipc namespace
容器中进程交互还是采用了 Linux 常见的进程间交互方法(interprocess
communication - IPC), 包括信号量、消息队列和共享内存等。然而和 VM 不同的是，容器的进程间交互实际上还是 host 上具有相同 pid 名字空间中的进程间交互，因此需要在 IPC 资源申请时加入名字空间信息，每个 IPC 资源有一个唯一的 32 位id。

#### mnt namespace
类似 chroot，将一个进程放到一个特定的目录执行。mnt 名字空间允许不同名字空间的进程看到的文件结构不同，这样每个名字空间 中的进程所看到的文件目录就被隔离开了。同 chroot 不同，每个名字空间中的容器在 /proc/mounts 的信息只包含所在名字空间的 mount point。

#### uts namespace
UTS("UNIX Time-sharing System") 名字空间允许每个容器拥有独立的 hostname和 domain name, 使其在网络上可以被视作一个独立的节点而非主机上的一个进程。

#### user namespace
每个容器可以有不同的用户和组 id, 也就是说可以在容器内用容器内部的用户执行程序而非主机上的用户。

### cgroup
控制组（cgroups）是 Linux 内核的一个特性，主要用来对共享资源进行隔离、限制、审计等。只有能控制分配到容器的资源，才能避免当多个容器同时运行时的对系统资源的竞争。

### ufs
Docker 目前支持的联合文件系统种类包括 AUFS, btrfs, vfs 和 DeviceMapper。

### 容器格式
最初，Docker 采用了 LXC 中的容器格式。自 1.20 版本开始，Docker 也开始支持新的 libcontainer 格式，并作为默认选项。

### docker网络实现

#### 原理
首先，要实现网络通信，机器需要至少一个网络接口（物理接口或虚拟接口）来收发数据包；此外，如果不同子网之间要进行通信，需要路由机制。

Docker 中的网络接口默认都是虚拟的接口。虚拟接口的优势之一是转发效率较高。 Linux 通过在内核中进行数据复制来实现虚拟接口之间的数据转发，发送接口的发送缓存中的数据包被直接复制到接收接口的接收缓存中。对于本地系统和容器内系统看来就像是一个正常的以太网卡，只是它不需要真正同外部网络设备通信，速度要快很多。

Docker 容器网络就利用了这项技术。它在本地主机和容器内分别创建一个虚拟接口，并让它们彼此连通（这样的一对接口叫做 veth pair ）。

#### 创建网络参数
Docker 创建一个容器的时候，会执行如下操作：
- 创建一对虚拟接口，分别放到本地主机和新容器中；
- 本地主机一端桥接到默认的 docker0 或指定网桥上，并具有一个唯一的名字，如 veth65f9；
- 容器一端放到新容器中，并修改名字作为 eth0，这个接口只在容器的名字空间可见；
- 从网桥可用地址段中获取一个空闲地址分配给容器的 eth0，并配置默认路由到桥接网卡 veth65f9。

完成这些之后，容器就可以使用 eth0 虚拟网卡来连接其他容器和其他网络。

可以在 docker run 的时候通过 --net 参数来指定容器的网络配置，有4个可选值：
- --net=bridge 这个是默认值，连接到默认的网桥。
- --net=host 告诉 Docker 不要将容器网络放到隔离的名字空间中，即不要容器化容器内的网络。此时容器使用本地主机的网络，它拥有完全的本地主机接口访问权限。容器进程可以跟主机其它 root 进程一样可以打开低范围的端口(1024以内)，可以访问本地网络服务比如 D-bus，还可以让容器做一些影响整个主机系统的事情，比如重启主机。因此使用这个选项的时候要非常小心。如果进一步的使用 --privileged=true ，容器会被允许直接配置主机的网络堆栈。
- --net=container:NAME_or_ID 让 Docker 将新建容器的进程放到一个已存在容器的网络栈中，新容器进程有自己的文件系统、进程列表和资源限制，但会和已存在的容器共享 IP 地址和端口等网络资源，两者进程可以直接通过lo 环回接口通信。
- --net=none 让 Docker 将新容器放到隔离的网络栈中，但是不进行网络配置。之后，用户可以自己进行配置。

## docker compose
Docker Compose 是 Docker 官方编排（Orchestration）项目之一，负责快速在集群中部署分布式应用。其前身为Fig, 并兼容 Fig 的模板文件。

Dockerfile 可以让用户管理一个单独的应用容器；而 Compose 则允许用户在一个模板（YAML 格式）中定义一组相关联的应用容器（被称为一个 project ，即项目），例如一个 Web 服务容器再加上后端的数据库服务容器等。

### 命令说明

#### 基本格式
```shell
docker-compose [options] [COMMAND] [ARGS...]
```

#### 选项
- --verbose: 输出更多调试信息
- --version: 打印版本并退出
- -f, --file FILE: 使用特定的 compose 模板文件，默认为dockercompose.yml
- -p, --project-name NAME 指定项目名称，默认使用目录名称。

#### 指令
- build: 构建或重新构建服务
- help: 获得一个命令的帮助
- kill: 通过发送 SIGKILL 信号来强制停止服务容器。支持通过参数来指定发送的信号, 比如`docker-compose kill -s SIGINT`
- logs: 查看服务的输出
- port: 打印绑定的公共端口
- ps: 列出所有容器
- pull: 拉取服务镜像
- rm: 删除停止的服务容器
- run: 在一个服务上执行一个命令. 如果不希望服务容器再启动关联的容器, 可以使用--no-deps 选项
- scale: 设置同一个服务运行的容器个数
- start: 启动一个已经存在的服务容器
- stop: 停止一个已经运行的容器，但不删除它。
- up: 构建，（重新）创建，启动，链接一个服务相关的容器。默认情况， `docker-compose up` 将会整合所有容器的输出，并且退出时，所有容器将会停止

#### yaml模板文件
这里不再赘述,参考docker practice中的相关说明

## docker machine
Docker Machine 是 Docker 官方编排（Orchestration）项目之一，负责在多种平台上快速安装 Docker 环境。

关于更多说明可查看"docker in action"一书

## docker swarm
Docker Swarm 是 Docker 官方编排（Orchestration）项目之一，负责对 Docker 集群进行管理。

其使用分为 DockerHub 提供的服务发现功能，本地的文件，etcd，counsel，zookeeper 和 IP 列表等几种方式