---
title: docker-compose安装
category:
  - 后台
tags:
  - docker
  - docker-compose
date: 2020-04-02 19:07:50
---


## docker-compose安装

### 开始

由于官方下载速度非常慢,所以切换到了国内镜像:

```shell
curl -L https://get.daocloud.io/docker/compose/releases/download/1.25.0/docker-compose-`uname -s`-`uname -m` > /usr/local/bin/docker-compose
```
<!-- more -->
然后再赋予执行权限:

```shell
sudo chmod +x /usr/local/bin/docker-compose
```

检查安装是否成功

```shell
docker-compose version
```

![1585825593637](docker-compose安装/assets/1585825593637.png)

### 可能碰到的问题

1. 下载时,权限不足: 切换到 `root `用户下

```shell
su root
```

2. 切换到`root`用户时,出现`su`鉴定故障

这是因为在安装`linux`系统时没有给root用户设置密码，重新设置密码即可:

```shell
sudo passwd root
```

