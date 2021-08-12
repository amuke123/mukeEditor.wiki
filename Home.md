Welcome to the mukeEditor wiki!

**使用方法**

**使用页面中添加以下代码**

`<textarea id="editor"></textarea>`

`<script src="../mukeEditor.js"></script>`

`<script>var editor = MK.getEditor('editor');</script>`


其中`<textarea id="editor"></textarea>`为textarea输入框,在需要显示编辑器的位置添加textarea输入框,id在当前页面必须是唯一的值；

`<script src="../mukeEditor.js"></script>`为引入js脚本；

`<script>var editor = MK.getEditor('editor');</script>`
是编辑器初始化
`MK.getEditor('editor')`中的'editor'是textarea输入框的id
如果需要初始化参数可以写作

`var editor = MK.getEditor('editor',{
	width:'100%',
	height:"280px",
	uploadKey:false
});`

这种形式

**初始化支持的参数如下：**

-----v 1.2.0 新添加参数-----

filterMode script标签过滤设置开关，默认值：true，true 开启 ，false 关闭过滤功能，值为布尔类型；

-----原参数-----

width 宽度，默认值："100%"，可设置为 像素（px）形式或百分比，值为字符串；

height 高度，默认值："280px"，建议设置为 像素（px）形式，值为字符串；

language 语言包，默认值："zh-CN"，当前提供zh-CN和en语言包，值为字符串；

style 编辑器样式，默认值："style"，当前版本仅提供了"style"的默认样式，不建议修改，值为字符串；

autoHeight 高度自动变化，默认值：true，true 自动高度，编辑框的高度会随着内容的高度自动增减，最小高度为height的值，false 固定高度，即高度固定为height的值，值为布尔值；

uploadKey 开启文件上传功能，默认值：false，设置 true 开启上传功能，需要支持文件辅助和相应的语言运行环境（当前版本支持php版上传功能），没有环境支持时无法上传，false 关闭上传功能，值为布尔值；

uploadUrl 文件上传支持文件，默认值："php/upfile.php"，上传附件支持文件地址（php版，uploadKey开启后，php为默认的语言接收环境，请在php环境下测试上传功能），本来是上传类，由于编辑器需要独立出来，改成了单个文件形式，需要上传类的可联系作者，值为字符串；

uploadPath 上传文件保存路径，默认值："themes/uploadfile"，上传文件的保存路径，务必保证路径真实存在，不然会上传失败，值为字符串；

fileType 允许上传的文件后缀名，值为键值对数值，默认值

`{image:["jpg","jpeg","gif","png"],audio:["mp3","wav"],video:["avi","mp4","ogg","rm"],file:["rar","zip","txt","pdf","docx","doc","xls","xlsx"]}`

image 后是支持的图片后缀名，audio 后是支持的音频后缀名，video  后是支持的视频后缀名，file 后是支持的文件后缀名；

navs 初始化功能区，值为数组，默认值

`['html','|','bold','italic','underline','strike','fontSize','fontFamily','paragraph','color','backColor','|','orderedList','unorderedList','left','center','right','full','indent','outdent','subscript','superscript','|','link','unlink','textBlock','code','hr','selectAll','removeStyle','removeHtml','|','image','audio','video','file','|','undo','redo','|','about']`

详细的navs支持值和含义请看下方的功能区说明

**功能区说明**

	html:'html代码',
	bold:'加粗',
	italic:'斜体',
	delline:'删除线',
	underline:'下划线',
	fontSize:'字体大小',
	fontFamily:'字体名称',
	paragraph:'段落',
	color:'字体颜色',
	backColor:'背景颜色',
	center : '居中',
	left:'左对齐',
	right:'右对齐',
	full:'两端对齐',
	indent:'缩进',
	outdent:'减少缩进',
	link:'链接',
	textBlock:'引用',//文本块
	code:'程序代码',
	unlink:'取消链接',
	selectAll:'全选',
	removeStyle:'去除格式',
	removeHtml:'去除HTML代码',
	image:'插入图片',
	audio:'插入音频',
	video:'插入视频',
	file:'插入附件',
	subscript:'下角标',
	superscript:'上角标',
	hr:'水平线',
	orderedList:'有序列表',
	unorderedList:'无序列表',
	undo:'撤销',
	redo:'重做',
	cut:'剪切',
	copy:'拷贝',
	paste:'粘贴',
	delete:'删除',
	about:'关于',
