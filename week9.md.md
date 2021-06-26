# 第九週筆記

## JavaScript
```
網頁設計若要加入JavaScript的功能
得在網頁上加<script>…</script>
可以嵌在HTML裡
Console.log只會出現在開發人員工具的Console裡，不會出現在網頁上
```
## JavaScript的函數
* [函數](http://programmermedia.org/root/%E9%99%B3%E9%8D%BE%E8%AA%A0/%E6%9B%B8%E7%B1%8D/JavaScript/%E5%9F%BA%E7%A4%8E/function.md)
## Array
```
var a=[1,6,2,5,3,6,1];

for (var i=0;i<a.length;i++) {
  console.log("a[%d]=%d", i, a[i]);
}
```
## Function
```
function factorial(n) {
  var i=1, r=1;
  while (i<=n) {
    r = r*i;
    console.log('i=', i, 'r=', r)
    i = i+1;
  }
  return r;
}

var f5=factorial(5)
console.log('factorial(5)='+f5)
```
## 匿名函數
```
// 第一種寫法，直接宣告函數
function sub(a,b) {         
  return a-b;
}

// 第二種寫法，將匿名函數指定給變數。
var add = function(a,b) {     
  return a+b;
}

console.log("add(3,5)=", add(3,5), " sub(7,2)=", sub(7,2));
```