## 打包到image

### 从container创建image
步骤:
- 从已有image创建container
- 修改container
- commit 到一个新的container

当我们对container做过修改后, 可通过`docker diff`命令查看修改点: 新增的用A表示, 修改的用C表示, 删除的用D表示
```shell
docker run --name tweak-a busybox:latest touch /HelloWorld
docker diff tweak-a
# Output:
# A /HelloWorld

docker run --name tweak-d busybox:latest rm /bin/vi
docker diff tweak-d
# Output:
# C /bin
# D /bin/vi

docker run --name tweak-c busybox:latest touch /bin/vi
docker diff tweak-c
# Output:
# C /bin
# C /bin/busybox
```

可通过`docker commit`命令从container生成新的image
```shell
docker commit -a "@dockerinaction" -m "Added git" image-dev ubuntu-git
```

运行container时可通过设置`--entrypoint`来运行要运行的应用
```shell
docker run --name cmd-git --entrypoint git ubuntu-git
docker commit -m "Set CMD git" -a "@dockerinaction" cmd-git ubuntu-git
docker rm -vf cmd-git
docker run --name cmd-git ubuntu-git version
```

### 配置image属性
当从container创建image时, 可配置如下属性:

![image-attribute-config](attachment/img/3/image-attribute-config.png)

```shell
docker run --name rich-image-example -e ENV_EXAMPLE1=Rich -e ENV_EXAMPLE2=Example busybox:latest
docker commit rich-image-example rie
docker run --rm rie /bin/sh -c "echo \$ENV_EXAMPLE1 \$ENV_EXAMPLE2"
```

### UFS(Union File System)揭秘
当container中的UFS发生变化时, 其就会在最上层再添加一层(layer). 当container中文件访问时, 其从上之下层进行文件访问. 

### export和import
`docker export`和`docker import`命令用于将container转换为tarball和从tarball中创建image

## 构建image
使用Dockerfile来构建image
- 编写Dockerfile
- 运行`docker builder`命令

Dockerfile第一条指令必须是`FROM`(如果有依赖)或`scratch`(无依赖)

### Dockerfile指令
- FROM
- MAINTAINER
- ENV
- LABEL
- ENTRYPOINT
- WORKDIR
- EXPOSE
- CMD
- VOLUME
- USER
- COPY
- RUN
- ADD
- ONBUILD: 用于给依赖的Dockerfile使用. 在依赖的Dockerfile `FROM`指令之后触发

## 公共和私有发布
依据发布的复杂度和灵活性, 有如下的发布方式:
![distribution-spectrum](attachment/img/3/distribution-spectrum.png)

### 发布到docker hub上
步骤如下:
- docker hub注册账号
- 制作image
	```shell
	docker build -t lvchenggang/hello-dockerfile -f HelloWorld.df .
	```
- docker login登录docker hub
- `docker push`发布

### 公共自动编译
这个使用到了docker hub的webhook功能, 可结合github上面的源码下载并编译生成image. 整个流程为:
![auto-build-workflow](attachment/img/3/auto-build-workflow.png)

### 私有注册
docker hub提供了一个image: registry, 可用于私有注册. 

### 手动发布image
基本流程如下:
![manual-distribute-image](attachment/img/3/manual-distribute-image.png)

### 发布image源码
即下载Dockerfile文件,使用`docker build`命令

## 自定义注册
这章主要讲如何自定义增强docker registry的功能. 感觉目前不需要, 因此没怎么看


