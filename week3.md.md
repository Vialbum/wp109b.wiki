# 第三週筆記

## Selectors
| Selectors | Example |
| --- | --- |
| #id (通常僅一個) | #clsty |
| .class | .cssty |
| element.class | p.cssty |
| element,element.... | p1, p2 |
```
<!DOCTYPE html>
<html>
<head>
<style>
#clsty {
  text-align: center;
  color: blue;
  font-size: 300%
}
.cssty {
  text-align: center;
  color: red;
}
p.center {
  text-align: center;
  color: red;
}
</style>
</head>
<body>

<h1 class="cssty">class Example</h1>
<h2 class="center">element.class Example</h2>
<p id="clsty">id Example</p> 
<p class="center">element.class Example</p> 

</body>
</html>
```
## 註解
```
<!DOCTYPE html>
<html>
<head>
<style>
/* This is a single-line comment */
p {
  color: red;
} 
</style>
</head>
<body>

<p>Hello World!</p>
<p>This paragraph is styled with CSS.</p>
<p>CSS comments are not shown in the output.</p>

</body>
</html>
```