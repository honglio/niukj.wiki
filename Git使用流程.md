### 简介

这篇文章阐述如何正确使用Git。

### Git分支（Branching）模型

此项目共有两个主要分支：

* `master`分支当且仅当部署到产品服务器时使用，所以此分支应永远保持产品级代码。
* `develop`分支用来存放最新的开发修改。完美的情况下，此分支的代码也可达到产品级。

对于大多数程序员来说，不可以直接提交代码到`master`或者`develop`里！正确的做法是，为你正在修改的代码创建一个新的分支，分支名为你正在解决的"Github issue"名。修改完成之后，提交拉取请求（Pull Request）, 请求将你的分支合并到`develop`分支里。

### 创建分支（Branching）和拉取请求（Pull Request）工作流程

![Imgur](http://i.imgur.com/asqC9FE.jpg?1)

### 命名规范

#### 分支命名

* 功能/1234-新功能描述
* 重构/1234-老功能描述
* 改正/1234-Bug描述

1234是问题（issue）编号。

例： 功能/1856-通过街区名搜索

#### 代码提交（Commit）信息

描述要已下列动词开始：

* 添加
* 删除
* 更新
* 重构
* 改正

例：删除媒体宏定义。

在最后一次Commit时，在Commit描述尾部加上Github issue的编号。这样当此代码被合并到`develop`分支后，此问题（issue）将自动关闭。

例：删除媒体宏定义。Closes #36。

### 合并（Merge）代码

#### Pull Request

Pull Request是把新分支和`develop`或`master`分支合并的请求。Pull Request将会被@honglio审核，已确定是否满足产品需求和代码规范。