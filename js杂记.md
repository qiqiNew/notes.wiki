[奇舞团](https://t.75team.com/video)

# CSS部分
## 层叠、继承、css单位
* css选择器权重

|        选择器       | 内联 | id个数 |(伪)类（属性）个数|标签（伪元素）个数|权重|
|:-------------------|:---:|:------:|:-------:|:------:|----:|
|#nav .list li a:link| 0   |   1    | 2       |2       | 122  |
|.hd ul.links a      | 0   |   0    | 2       |2       |  22  |
伪元素伪类参考http://www.alloyteam.com/2016/05/summary-of-pseudo-classes-and-pseudo-elements/
***

## 文本样式
* font-family: 英文字体放在中文字体前，最后放通用族
* em: 相对该元素的font-size大小，如果用在font-size则相对父级的font-size大小
* 

## 布局

### 常规流

* 根元素、浮动元素、绝对定位元素脱离常规流（out-of-flow）
* 常规流中的盒子分为块级格式化上下文和行级格式化上下文

#### BFC（block formatting context）块级格式化上下文

* BFC特性
 1. BFC内的浮动不会影响BFC外的元素
 2. BFC的高度会包含期内的浮动元素
 3. BFC不会和浮动元素重叠
 4. BFC可以通过overflow:hidden等方法创建

* BFC 的创建
 1. 浮动框
 2. 绝对定位框
 3. 非块级的块容器（inline-block）
 4. overflow属性非visible的块框

* BFC 的作用
 1. 清除浮动
 2. 两栏布局
 3. 防止margin折叠（同一个BFC内垂直margin会合并，BFC和BFC外的元素不会折叠）

#### 行级格式化上下文

同一行的盒子所在的矩形区域叫行盒，当一个行盒放不下上下文内所有的盒子时，会被分到多个垂直堆叠的行盒里

### 浮动 
 1. 浮动元素不会影响其后的流内块级元素 （当其不存在重叠）
 2. 但是其后的行级元素会变短避开浮动元素（块级元素中的文字是由匿名的行级元素包裹的，著名的文字环绕）


***
# JS部分
* 浮点数精度问题：不应该用相等比较浮点数，比如运动物体的结束距离。
* 字符串和字符数组： Array.from(str) //  str.split('')  Array.from()将一个类数组对象或可遍历对象转换成真正的数组
* 多行字符串文本：ES6的模板字符串``；[更多参考](http://www.cnblogs.com/ziyunfei/archive/2012/10/04/2711551.html)
* 包装类型貌似没什么用：new Number(10) Number(10)

***
