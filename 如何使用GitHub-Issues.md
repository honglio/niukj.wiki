### 开始前准备

* 克隆或更新(snyc/pull)项目代码从Github客户端。确保你拉取的`develop`分支是最新的。
* 选择1-2个Github Issues来工作，不要贪多。优先选择最高的优先级并且是预备标签且没有被其他人分派的Issue。[此链接](https://github.com/honglio/niukj/issues?q=is%3Aopen+label%3A2-Ready+no%3Aassignee)是还未被分派的预备标签的任务。首先，在过滤器中选择`pri0-blocker`标签，看看有没有Issue。然后，从过滤器中去掉`pri0-blocker`标签，选择`pri1-critical`标签，看看有没有Issue。以此类推。之后你可以加入其他过滤条件，如`#nodejs`,`#frontend`等。

### 弄清需求

* 如果你有任何问题，如此Issue描述的需求过于简单，请在Issue内添加评论。
* 用自己的话描述一遍需求，然后等待@honglio确认。例如：此需求为添加一个SVG图标字体，将其链接到footer的jade里。

### 研究解决方案

* 如果要从几个第三方类库中选择一个，先调查比较并写下你的建议，然后询问大家的看法。
* 写出你的解决方案的具体步骤。可以是Smashing Magazine网站上的某个教程的链接，可以是StackOverflow上的代码实例，也可以用Codepen.io来演示解决方案。等待@honglio确认。

### 写代码

* 分派此Issue给自己，现在你可以把此Issue的标识改为_3-工作中_。
* 现在你可以开始修改或添加代码。

### 代码审核

* 当你的代码通过本地测试（`grunt test-dev`）后，你可以将你的分支发布到Github上。从Github客户端上，点右上角的"publishing"按钮。
* 当代码"publishing"后，你可以用https://github.com/honglio/niukj/compare来模拟Pull Request。具体做法是：`develop`分支放在左边，你的分支放在右边。
* 当你觉得代码已经OK了，需要被审核时，点击“Create Pull Request”按钮。然后修改Pull Request的状态标识为_2-预备_、重要性标识同Issue的重要性标识，同时修改Issue的状态标识为_4-审核_。
* 在Pull Request页面，使用[[Pull Request模板|Pull Request模板]]来描述你的改动。
* 分派这个Pull Request给@honglio来审核。
* 审核者会评论你的Pull Request，你也可以回评。
* 如果你需要根据评论修改代码，在本地修改，然后在Github客户端上，点右上角的"Sync"按钮。你不需要创建新的Pull Request或者关闭此Pull Request。此Pull Request将同步你新修改的代码。

### 完成Issue

* 不要自己关闭Issue。当你的Pull Request审核通过后，此Issue将被自动关闭。在此之前，你可以看看有没有其他的Issue可以做。