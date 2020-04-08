---
title: hexo 搭建个人博客
category:
  - 其他
tags:
  - hexo
  - 搭建博客
date: 2020-03-19 02:25:15
---


## hexo 搭建个人博客

### 开始

[hexo](<https://hexo.io/zh-cn/>)是快速、简洁且高效的博客框架.我之前都是使用了`gitbook+git+typora+github`,现在使用了一段`hexo`,发现也不错,与之前的相比界面主题上显得比`hexo`要好看的多.
<!-- more -->
两者对比:

`gitbook`:

![1584554452185](hexo-搭建个人博客/assets/1584554452185.png)

`hexo`:

![1584554517306](hexo-搭建个人博客/assets/1584554517306.png)

#### 安装 `hexo-cli`

```shell
npm install hexo-cli -g
```

#### 初始化站点

```shell
hexo init <folder>
cd <folder>
npm install
```

这样就完成了博客的站点的初始化.

### 配置文件

最关键就是`themes`和`_config.yml`这两个东西.

`themes`文件夹下存放着主题,而`_config.yml`里是网站的 [配置](https://hexo.io/zh-cn/docs/configuration) 信息，您可以在此配置大部分的参数。主题的话可以去[hexo 主题](<https://hexo.io/themes/>)里找寻自己喜欢的主题,我选的是[alpha-dust](<https://github.com/klugjo/hexo-theme-alpha-dust>).

然后将自己喜欢的主题下载到`themes`目录下.

![1584554680178](hexo-搭建个人博客/assets/1584554680178.png)

然后才能应用主题,`_config.yml`:

```shell
# Extensions
## Plugins: https://hexo.io/plugins/
## Themes: https://hexo.io/themes/
theme: alpha-dust
```

找到`theme`项将其改为你的主题名字,其他配置项[官方](<https://hexo.io/zh-cn/docs/configuration>)都说明,这里不再说明.

### `hexo`命令

#### 新建一篇文章

```shell
hexo new [layout] <title>
```

`laytou`默认是`post`,这里也可以在`_config.yml`找到`default_layout`配置项来进行配置,post是要发布的文章,layout还可以是`draft`,就是新建一片草稿. `title`是文章的题目.

新建完之后,会自动在`source`目录下先新建文章,这里用`markdown`来写文章的.

#### 发表草稿

```shell
hexo publish [layout] <filename>
```

该命令会将草稿移动到`_posts`目录下.

#### 生成静态文件 html

```shell
hexo g
```

会在`public`目录下生成.

#### 启动本地服务器

```shell
hexo s
```

启动后你预览博客得样子.默认地址是[http://localhost:4000/](http://localhost:4000/).

#### 部署网站

```shell
hexo d
```

#### 清楚指令

```
hexo clean
```

清除缓存文件 (`db.json`) 和已生成的静态文件 (`public`)。

### 部署到码云`gitee`

```shell
npm install -S hexo-deployer-git
```

然后再配置文件里配置,`_config.yml`:

```yml
deploy:
  type: git
  repo:
    gitee:
      url: git-url
      branch: 分支名
```

你也可以选择部署到`github`,但是`github`上只能部署到g`h-pages`或者`master`分支上.详细配置请看[https://github.com/hexojs/hexo-deployer-git](<https://github.com/hexojs/hexo-deployer-git>).

配置完后:

```shell
hexo clean
hexo g
hexo d
```

然后你部署的仓库找到`gitee`服务配置`gitee pages`:

![1584556338529](hexo-搭建个人博客/assets/1584556338529.png)

然后你可以选择你要部署的分支:

![1584556545704](hexo-搭建个人博客/assets/1584556545704.png)

这样就完成了.

### 图片显示问题

成功之后会出现图片显示不正确,发现图片的路径更不对.故要修改图片路径.

```shell
npm install https://github.com/Veng0923/hexo-asset-image.git
```

这个是要部署到`github`或者`gitee`上才会生效,我用的并不是相对地址.

[我的个人博客地址](<http://veng.gitee.io/javascriptdemo>).