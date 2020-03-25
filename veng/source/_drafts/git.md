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

