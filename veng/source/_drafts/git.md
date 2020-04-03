### checkout

#### 切换分支

```shell
git checkout new_branch_name
```

#### 创建新分支并切换到该分支上

```shell
git checkout -b new_branch_name
```

### add

#### 将目录下所有文件加入到暂存区

```shell
git add .
```

后面加上一个点，表示当前目录下所有文件.

### commit

#### 提交文件

将暂存区里的文件，提交到版本库里.

```shell
git commit -m '提交的信息'
```

### 比较本地与远程的差异

#### comment 差异

```shell
git log master..origin/master
```

#### 文件改动

```shell
# git diff <local branch> <remote>/<remote branch>
git diff --stat master origin/master
```

### remote

#### 与远程仓库建立关联

```shell
git remote add origin git@github.com:xxxx/xxx.git
```

#### 推送到远程分支

```shell
# 第一次推送
git push -u origin master
# 以后推送
git push
```

#### 解除与远程仓库的关联

```shell
git remote remove origin
```

#### 推送到远程指定分支

```shell
git push origin <localBranchName>:<remoteBranchName>
# 如果远程分支与本地分支名字一样,则写一个就行
git push origin <branchName>
```

### tag 标签

像其他版本控制系统（VCS）一样，Git 可以给仓库历史中的某一个提交打上标签，以示重要。 比较有代表性的是人们会使用这个功能来标记发布结点（ `v1.0` 、 `v2.0` 等等）。

#### 列举标签

```shell
git tag
```

#### 创建标签

Git 支持两种标签：轻量标签（lightweight）与附注标签（annotated）.

##### 轻量标签

```shell
git tag {version_name}
```

##### 附注标签

也就是对改标签有了一个标注说明.

```shell
git tag -a {version_name} -m "对该标签的说明以及标注"
```

##### 查看标签信息

然后我们可以查看当时标签的信息以及提交的信息.

示例:

```shell
$ git show v1.4
tag v1.4
Tagger: Ben Straub <ben@straub.cc>
Date:   Sat May 3 20:19:12 2014 -0700

my version 1.4

commit ca82a6dff817ec66f44342007202690a93763949
Author: Scott Chacon <schacon@gee-mail.com>
Date:   Mon Mar 17 21:52:11 2008 -0700

    changed the version number
```

此时中间那个是标签的标注说明,后面是当时的`commit`的信息.而轻量标签则没有中间的标注说明.

### 碰到的问题

#### `reset --hard` 误操作 回到以前的版本了

发现 `git log`没有之后的版本信息，那么在哪里找呢？

可以在 `.git`目录下找到，`.git\logs\refs\heads`

示例：

![1584365274469](git/assets/1584365274469.png)

以上是创建的分支.,打开就能看见各个版本的提交信息，找你想恢复版本的版本号.

```shell
git reset --hard 你的版本号
```

这样就可以回到你想回到的版本，这个会保存30天，注意要及时。

