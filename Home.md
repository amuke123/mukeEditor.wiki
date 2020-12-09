Welcome to the mukeEditor wiki!

**使用方法**

**使用页面中添加以下代码**

<textarea id="editor"></textarea>
<script src="../mukeEditor.js"></script>
<script>var editor = MK.getEditor('editor');</script>
 
 
其中`<textarea id="editor"></textarea>`为textarea输入框,在需要显示编辑器的位置添加textarea输入框,id在当前页面必须是唯一的值；

`<script src="../mukeEditor.js"></script>`为引入js脚本；

`<script>var editor = MK.getEditor('editor');</script>`
是编辑器初始化，`MK.getEditor('editor')`中的'editor'是textarea输入框的id，如果需要初始化参数可以写作`var editor = MK.getEditor('editor',{width:'100%',height:"280px",uploadKey:false});`这种形式；

**初始化支持的参数如下：**

width 宽度，默认值："100%"，可设置为 像素（px）形式或百分比，值为字符串；

height 高度，默认值："280px"，建议设置为 像素（px）形式，值为字符串；

language 语言包，默认值："zh-CN"，值为字符串；

style 编辑器样式，默认值："style"，当前版本不建议更改，值为字符串；

autoHeight 高度自动变化，默认值：true，true 自动高度，false 固定高度；

uploadKey 开启文件上传功能，默认值：false，true 开启上传功能，需要支持文件辅助和相应语言环境（本版本做了php版的上传功能），本地无法上传，false 关闭上传功能；

uploadUrl 文件上传支持文件，默认值："php/upfile.php"，上传文件支持文件地址（php版），本来是上传类，由于编辑器需要独立出来，改成了单个文件形式，需要上传类的可联系作者，值为字符串；

uploadPath 上传文件保存路径，默认值："themes/uploadfile"，保存上传文件的路径，务必保证路径真实存在，不然会上传失败，值为字符串；

navs 初始化功能区，值为数组，形式

`navs:['html','|','bold','italic','underline','strike','fontSize','fontFamily','paragraph','color','backColor','|','orderedList','unorderedList','left','center','right','full','indent','outdent','subscript','superscript','cut','copy','paste','delete','|','link','unlink','textBlock','code','hr','selectAll','removeStyle','removeHtml','|','image','audio','video','file','|','undo','redo','|','about']`

以上是编辑器支持的全部功能，使用时可视情况设置，默认值

`['html','|','bold','italic','underline','strike','fontSize','fontFamily','paragraph','color','backColor','|','orderedList','unorderedList','left','center','right','full','indent','outdent','subscript','superscript','|','link','unlink','textBlock','code','hr','selectAll','removeStyle','removeHtml','|','image','audio','video','file','|','undo','redo','|','about']`


