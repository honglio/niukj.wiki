![Nodejs](http://i.imgur.com/KC4uwLF.jpg)

### Node.js

使用Express.js是来控制IO及相关设置。结构上采用MVC。View即页面视图。使用jade作为后端模板引擎。Model负责存储数据。有两种Model - js原生对象做为临时存储、数据库 Model对象做为永久存储。Controller负责给View提供数据，并负责和View的交互,如用户登录。Controller一般用为Node.js的module，也可用自定义module。

### Backbone + Requirejs

当需要与用户进行负责交互的时候，为了保证产品的流畅度和减少服务器负载，我们采用Backbone.js来处理。Backbone可以定义业务逻辑（Backbone Model）和预定义View(Backbone View)。配合Handlebars来构建DOM。在用户访问时，将Backbone预定义的页面模板和业务逻辑一起发到用户浏览器端。当需要交互时，使用先本地存储在用Ajax传输的模式更新数据。

### Mongo / Redis

数据库。