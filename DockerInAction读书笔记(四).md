## docker compose
docker compose工具是一个可以一次性部署多个container的工具

## docker machine和docker swarm

### docker machine
docker machine用来创建和管理多个虚拟docker环境, windows docker Toolbox默认集成了docker-compose, docker-machine.创建处理的虚拟机默认路径为主机的`~/.docker/machine/machines`路径下

```shell
# 创建3个虚拟环境
docker-machine create --driver virtualbox host1
docker-machine create --driver virtualbox host2
docker-machine create --driver virtualbox host3

# 列表虚拟环境
docker-machine ls

# 查看某个虚拟环境信息
docker-machine inspect host1
docker-machine inspect --format "{{.Driver.IPAddress}}" host1

# 查看某个寻环境的IP
docker-machine ip host1

# docker-machine和某个虚拟环境沟通
docker-machine ssh host1
touch dog.file
exit

# 不同虚拟环境文件传输
docker-machine ssh host1 "echo spot > dog.file"
docker-machine scp host1:dog.file host2:dog.file
docker-machine ssh host2 "cat dog.file"

# 停止, 杀死, 启动,是删除
docker-machine stop host2
docker-machine kill host3
docker-machine start host2
docker-machine rm host1 host2 host3
```

docker machine并不能同时管理集群中的多台机器, 这就要求助于docker swarm

### docker swarm
docker swam集群由两部分组成:swarm manager和swarm agent, 它们之间的关系为:
![swarm-manager-agent](attachment/img/4/swarm-manager-agent.png)

一个swarm集群管理的例子:
```shell
# 生成swarm token
docker run --rm swarm create

# 生成的token为050b7eaed52c476a73af248cf7f4f939

# 创建swarm manager
docker-machine create --driver virtualbox --engine-registry-mirror http://2bf748c3.m.daocloud.io --swarm --swarm-discovery token://050b7eaed52c476a73af248cf7f4f939 --swarm-master machine0-manager

# 创建第一个swarm agent
docker-machine create --driver virtualbox --engine-registry-mirror http://2bf748c3.m.daocloud.io --swarm --swarm-discovery token://050b7eaed52c476a73af248cf7f4f939 machine1

# 创建第二个swarm agent
docker-machine create --driver virtualbox --engine-registry-mirror http://2bf748c3.m.daocloud.io --swarm --swarm-discovery token://050b7eaed52c476a73af248cf7f4f939 machine2

# 查看swarm信息
docker-machine ls

# 输出
NAME ... URL SWARM
machine0-manager tcp://192.168.99.106:2376 machine0-manager (manager)
machine1 tcp://192.168.99.107:2376 machine0-manager
machine2 tcp://192.168.99.108:2376 machine0-manager
```

### swarm scheduler

#### spread 算法(默认)
spread算法会依据各个docker虚拟机上资源使用情况和container运行多少进行计算, 选取资源最多和运行container最少的机器运行新的container

同时, spread算法还支持过滤配置,比如可通过constraint和affinity规则来进行匹配. 
```shell
#创建两个host
docker-machine create -d virtualbox --swarm --swarm-discovery token://<YOUR TOKEN> --engine-label size=small little-machine

docker-machine create -d virtualbox --swarm --swarm-discovery token://<YOUR TOKEN> --engine-label size=xxl big-machine

# container只会运行在big-machine上
docker run -d -e constraint:size==xxl -m 4G -c 512 postgres

#container会尽量早用于nginx image的host运行
docker run -d -e affinity:image==nginx -p 80:80 nginx
```

#### binpack算法
只有当最繁忙的host不能承担新的container时, 才会选用新的host

#### random算法
