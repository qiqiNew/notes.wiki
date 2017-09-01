# Promise对象和Deferred对象(Deferred 拥有 Promise)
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
#Promise.resolve()
静态方法Promise.resolve(value) 可以认为是 new Promise() 方法的快捷方式
```
Promise.resolve(42)等价于
new Promise(function(resolve){
    resolve(42);
});
会让promise对象立即进入确定（即resolved）状态，并将 42 传递给后面then里所指定的 onFulfilled 函数
```
#Promise.reject()
静态方法 Promise.reject() 可以认为是 new Promise() 方法的快捷方式
```
Promise.reject(new Error('出错了')) 等价于
new Promise(function(resolve,reject){
    reject(new Error("出错了"));
});
```
# promise实例调用顺序。promise.then 中指定的方法调用是异步进行的。
```
var promise = new Promise(function (resolve){
    console.log("inner promise"); // 1
    resolve(42);
});
promise.then(function(value){
    console.log(value); // 3
});
console.log("outer promise"); // 2

//打印结果
inner promise
outer promise
42
```
绝对不能对异步回调函数（即使在数据已经就绪）进行同步调用。所以promise做了处理，保证then中的回调函数都是以异步的方式调用
#Promise.all()
Promise.all 接收一个 promise对象的数组作为参数，当这个数组里的所有promise对象全部变为resolve或reject状态的时候，它才会去调用 .then 方法。传递给 Promise.all 的promise并不是一个个的顺序执行的，而是同时开始、并行执行的
#Promise.race()
Promise.race 只要有一个promise对象进入 FulFilled 或者 Rejected 状态的话，就会继续进行后面的处理
#Promise.catch()
 .catch 也可以理解为 promise.then(undefined, onRejected) 