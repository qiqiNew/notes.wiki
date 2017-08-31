# Promise对象和Deferred对象
Promise对象实例下无resolve和reject方法，是通过构造函数传入的匿名异步函数参数带入。
```
new Promise(function (resolve, reject){
    // 在这里进行promise对象的状态确定
});

var defer = new Deferred();
// 可以在随意的时机对 `resolve`、`reject` 方法进行调用

function getURL(URL) {
    return new Promise(function (resolve, reject) {
        var req = new XMLHttpRequest();
        req.open('GET', URL, true);
        req.onload = function () {
            if (req.status === 200) {
                resolve(req.responseText);
            } else {
                reject(new Error(req.statusText));
            }
        };
        req.onerror = function () {
            reject(new Error(req.statusText));
        };
        req.send();
    });
}
// 运行示例
var URL = "// xxxx.xxx.json";
getURL(URL).then(function(value) {
    console.log(value);
}).catch(function(error) {
    console.error(error);
});

function getURL(url) {
  var defer = new Deferred()
  var req = new XMLHttpRequest();
  req.open('GET', URL, true);
  req.onload = function () {
      if (req.status === 200) {
          defer.resolve(req.responseText);
      } else {
          defer.reject(new Error(req.statusText));
      }
  };
  req.onerror = function () {
     defer.reject(new Error(req.statusText));
  };
  req.send();
  return defer.promise()
}
```
