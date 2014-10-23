## HTML ##

### Style ###

* 使用 `<p>` 来分隔段落。不要用 `<br />`。
* 使用 `<ul>、<ol>、 <dl>`作为列表的标签。不要用 `<div>` 或 `<p>`。
* 遇到一长段`<div>`时，需要在首位处加注释。例如：

`<!-- Start of .contentWrap -->`
`<div>`

    //HTML代码

 `</div> <!-- End of .contentWrap -->`

* 在适当情况下使用`<dl>`（定义列表）和 `<blockquote>`（引用段落）。
* 始终用`<h1>、<h2>、<h3>`来标注标题, 不要用`<div>`。
* 不要用`<input>`的 `size` 属性来设置`<input>`的长度。用CSS的 `width` 属性。

### Performance ###
* 使用 `<label>` 为表单标注。`for`属性应与`<input>`对应，这样当点击`<label>`时，`<input>`会被选中。
* 千万不要用`<table>`来布局页面

## CSS ##

### Style ###

* CSS文件只允许在`<head>` 内引用。
* 不要使用`@import`引用css文件，用`<link>`。
* Id一般情况下是作为JavaScript的选择器，尽量使用class来作为CSS选择器。Id和class的命名要根据对象“是什么”，而不是“像什么”。坏的例子是.blueBoxLeft, 当颜色或者位置改变时，这个名字就不准确了。
* 当某个规则总是优先执行时，允许使用`!important`。如`.error {color:red !important}`。多数情况下，重构CSS来避免`!important`.

### Performance ###

* 禁止使用JavaScript字体和Flash字体，因为加载太慢。用 @font-face 来引入字体时，字体文件应为 ttf 格式。可用 [Font Squirrel font-face generator](http://www.fontsquirrel.com/fontface/generator) 工具来生成。如果可以最好使用web字体。中文Web字体创建工具（待查）。
* 使用font-icon, 不要用sprite。icon名称用横线连接。例如：icon-weibo-blue

### Validation ###

To ensure that the code respect the conventions above, we use [[EditorConfig|EditorConfig]] and CSSHint.

Your code has to follow these standards. Failing to do so makes the build fail.

## JavaScript ##

### Style ###

* use **2 spaces** for indentation.
* max number of formal parameters allowed per function is **5**.
* always put curly braces around blocks.
* max number of statements allowed per function is **32**.
* max line length allowed per function is **128**.
* don't include the strict mode.
* 绝大部分 JavaScript 应放在单独的 js 文件里，然后在`<body>`的结尾调用。例外jQuery、Modernizr，需要在<head>的结尾调用。
* jQuery的DOM变量名前应加 `$` 。如：`$headerChildren`。
* 变量和方法用驼峰模式命名，首字母小写。类名首字母大写。
* 常量和配置变量的声明应放在类的开头。
* declare 1 var statement per line.
* 全局变量命名应全部大写，目的是为了提放误改写局部变量。
* 好的命名方式，如下：

`$(function(){`
    `//globals here, in CAPS`

    var SiteSetup = {
        animationSpeed: 100,

        init : function () {
            //fire off all other classes
            if (LightBox.$lightbox.length > 0) {
                LightBox.init();
            }                   `
        }
    },
    LightBox = {
        $lightbox: $('.lightbox'),

        init : function () {},
        open : function () {},
        close : function () {}
    };

    SiteSetup.init();
`});`

### Performance ###

* 尽量使用 Modernizr 的 feature detect，避免用 jQuery 的 browser detect。
* no overwriting prototypes of native objects
* max cyclomatic complexity 10

### Validation ###

To ensure that the code respect the conventions above, we use [[EditorConfig|EditorConfig]] and JSHint.

Your code has to follow these standards. Failing to do so makes the build fail.

## Testing your code against the code standards ##

To make sure your code satisfies the standards, run `make test-lint` in the Vagrant Virtual Machine (`vagrant ssh`)