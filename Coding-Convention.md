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
* 禁止使用JavaScript字体和Flash字体，因为加载太慢。用 @font-face 来引入字体时，字体文件应为 ttf 格式。可用  工具来生成。