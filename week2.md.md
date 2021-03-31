# 第二週筆記
## 屬性 記得加上雙引號

## 圖片及大小調整
```html
<!DOCTYPE html>
<html>
<body>

<h2>The src Attribute</h2>
<p>HTML images are defined with the img tag, and the filename of the image source is specified in the src attribute:</p>

<img src="img_girl.jpg" width="500" height="600">

</body>
</html>
```
## style 色彩編碼紅綠藍

```
<!DOCTYPE html>
<html>
<body>

<h2>The style Attribute</h2>
<p>The style attribute is used to add styles to an element, such as color:</p>

<p style="color:red;">This is a red paragraph.</p>
<p style="color:#ff0000;">This is a red paragraph.</p>

</body>
</html>
```
## 標記 (鼠標移到文字上時的註解)
```
<!DOCTYPE html>
<html>
<body>

<h2 title="I'm a header">The title Attribute</h2>

<p title="I'm a tooltip">Mouse over this paragraph, to display the title attribute as a tooltip.</p>

</body>
</html>
```
## 標頭(最多六層)及字體大小調整
```
<!DOCTYPE html>
<html>
<body>

<h1 style="font-size:70px;">Heading 1</h1>

<p>You can change the size of a heading with the style attribute, using the font-size property.</p>

</body>
</html>
```
## 段落(不空白不換行 空白要寫&nbsp ;)
```
<!DOCTYPE html>
<html>
<body>

<p>This is a paragraph.</p>
<p>This is a paragraph.</p>
<p>This is a &nbsp;&nbsp;&nbsp;&nbsp; paragraph.</p>

</body>
</html>
```
## 水平線(建議加/)
```
<!DOCTYPE html>
<html>
<body>

<h1>This is heading 1</h1>
<p>This is some text.</p>
<hr/>

<h2>This is heading 2</h2>
<p>This is some other text.</p>
<hr/>

<h2>This is heading 2</h2>
<p>This is some other text.</p>

</body>
</html>
```
## 強制換行(建議加/)
```
<!DOCTYPE html>
<html>
<body>

<p>This is<br/>a paragraph<br/>with line breaks.</p>

</body>
</html>
```
## 不格式化(呈現與內容相同狀況)
```
<!DOCTYPE html>
<html>
<body>

<p>The pre tag preserves both spaces and line breaks:</p>

<pre>
 My Bonnie lies over the ocean.

   My Bonnie lies over the sea.

     My Bonnie lies over the ocean.
   
       Oh, bring back my Bonnie to me.
</pre>

</body>
</html>
```