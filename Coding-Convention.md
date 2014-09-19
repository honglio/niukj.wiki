### HTML

* 使用 `<p>` 来分隔段落。不要用 `<br />`。
* 使用 `<ul>、<ol>、 <dl>`作为列表的标签。不要用 `<div>` 或 `<p>`。
* 遇到一长段`<div>`时，需要在首位处加注释。例如：

`<!-- Start of .contentWrap -->`
`<div>`

    `//HTML代码`

`</div> <!-- End of .contentWrap -->`

* 在适当情况下使用`<dl>`（定义列表）和 `<blockquote>`（引用段落）。
* 使用 `<label>` 为表单标注。for属性应与`<input>`对应，这样当点击`<label>`时，`<input>`会被focus。
* 不要用`<input>`的 `size` 属性来设置 `font-size`。用CSS的 `width` 属性。
* 始终用`<h1>、<h2>、<h3>`来标注标题。
* 千万不要用`<table>`来布局页面

### CSS

* CSS文件只允许在`<head>` 内引用。
* 禁止使用JavaScript字体和Flash字体，因为加载太慢。用 @font-face 来引入字体时，字体文件应为 ttf 格式。可用 [Font Squirrel font-face generator](http://www.fontsquirrel.com/fontface/generator) 工具来生成。如果可以最好使用web字体。中文Web字体创建工具（待查）。
* Id一般情况下是作为JavaScript的选择器，尽量使用class来作为CSS选择器。 Id和class的命名要根据对象“是什么”，而不是“像什么”。坏的例子是.blueBoxLeft, 当颜色或者位置改变时，这个名字就不准确了。
* 当某个规则总是优先执行时，允许使用`!important`。如`.error {color:red !important}`。多数情况下，重构CSS来避免`!important`.
* 使用font-icon, 不要用sprite。icon名称用横线连接。例如：icon-weibo-blue

