1.javascript
session 中存值的格式转换
转换格式
JSON.stringify(); // 存

JSON.parse(); // 取

eg:
 var aa = ['a','b']; aa.push({"a":"aa"});
 sessionStorage.setItem("key",JSON.stringify(aa));
 var bb = sessionStorage.getItem("key");
 var cc = JSON.parse(bb);
 typeof cc; 
 console.log(cc);

