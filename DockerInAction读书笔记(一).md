## Welcome to Docker

### 什么是docker
docker是个命令行程序, 一个后台的应用,和一堆服务用于处理和简化在软件在安装, 运行, 发布和删除时的问题. 其通过一个Unix container技术来实现这些. 

docker 容器并不是虚拟化的, 和虚拟机不同, docker容器接口是直接和宿主机内核通信, 并没有多出来的一层.

docker中的container被隔离为8个部分, 运行在container中的程序只能使用container所拥有的资源:
- PID namespace—Process identifiers and capabilities
- UTS namespace—Host and domain name
- MNT namespace—File system access and structure
- IPC namespace—Process communication over shared memory
- NET namespace—Network access and structure
- USR namespace—User names and identifiers
- chroot()—Controls the location of the file system root
- cgroups—Resource protection 

docker container中运行的程序被称为image,被用来简化image发布的组件被称为registries和indexes

### docker解决什么问题
- 不同应用依赖
- 移植性
- 安全保护

### docker为什么这么重要
- docker实现了程序安装, 运行,和删除的抽象. 比如我们不需要知道不同程序是如何安装的
- docker具有强大的推动力,大公司均参与其中
- docker提供了docker仓储
- docker提供了在操作系统中更高级的隔离, 加强了安全性

### 何时使用docker

### 一个小例子
docker run运行流程
![docker-run-workflow](attachment/img/1/docker-run-workflow.png)

## 在Container中运行软件

### 使用docker help
`docker help`用于查看docker命令帮助, 要查看具体某个命令怎么用, 可通过`docker <cmd> help`来查看

### container操作命令
- `docker ps`: 列出所有运行的容器
- `docker restart`: 重启容器
- `docker logs`: 查看某个容器的日志
- `docker stop`: 停止某个容器

#### 名称空间和pid
不同container中的应用可以拥有相同的pid, container起到了资源隔离的作用. 

### 容器状态及转换
![container-status](attachment/img/1/container-status.png)

### 环境无关的docker
docker有三种方式来创建环境无关的container
- 使用`read-only`标志
- 使用环境变量(`-e`)
- 使用volume

### 清除
运行`docker rm <containerId|name>`来删除container.删除前需要确保container停止运行(`docker stop`). 也可以通过`-f`标志强制停止container并删除(这种情况下往container发送`SIG_KILL`信号,不会运行清除程序)

`docker run`命令也提供了`--rm`标志, 用于container运行结束直接自动删除

`docker rm -vf $(docker ps -a -q)`用于删除所有container(不管是否在运行中)

## 简化软件安装
使用docker安装软件有三种方式:
- 通过注册的repository: `[REGISTRYHOST/][USERNAME/]NAME[:TAG]`
- 从文件加载image: `docker save`和`docker load`
- 下载源码并通过dockerfile编译运行:　`docker build`

### 层
docker中的image存在父子依赖关系,类似于maven的包依赖.  

## 持久化存储和volume共享状态

### volume
volume是在container树形目录上的一个挂载点.

### volume类型
docker volume有两种类型: bind volume和managed volume
![volume-type](attachment/img/1/volume-type.png)

### bind volume
bind volume使用冒号(:)来映射主机目录和容器目录
```shell
docker run -d --name bmweb -v ~/example-docs:/usr/local/apache2/htdocs -p 80:80 httpd:latest
```

还可以通过`ro`标志来指定只读属性
```shell
docker run --name bmweb_ro --volume ~/example-docs:/usr/local/apache2/htdocs/:ro -p 80:80 httpd:latest
```

### managed volume

### 共享volume
共享volume也有两种方式:
- 针对bind volume, 使用bind volume的方式共享
```shell
mkdir ~/web-logs-example
docker run --name plath -d -v ~/web-logs-example:/data dockerinaction/ch4_writer_a
docker run --rm -v ~/web-logs-example:/reader-data alpine:latest head /reader-data/logA
cat ~/web-logs-example/logA
docker stop plath
```

- 针对managed volume, 采用`--volume-from`方式共享. 这种方式使用有三个注意点:
	- 挂载点路径不要搞错. 比如挂载了一个不存在或没有共享的路径
	- 挂载点不能覆盖,否则只有一个有效
	- 不能修改访问权限

删除volume容器时需要特别注意添加`-v`标志, 否则volume会变成孤儿volume