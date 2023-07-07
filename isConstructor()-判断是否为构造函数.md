在开发中也常遇到判断函数是否为构造函数。那么，构造函数有什么特征可以用来判断它的身份呢？

## 构造函数的特征

首先能想到的应该就是它是一个**函数**。更进一步的说，它是一个**函数对象**。

### 构造函数的原型（prototype） 

JavaScript 中的对象划分为**函数对象**和**普通对象**两大类。而 JavaScript 中另一个非常重要的概念就是原型。而 prototype（原型） 就是只存在于函数对象上的属性，它是一个标准的属性，可以通过 obj.prototype 的方式访问。例如：

```js
Function.prototype
Array.prototype
Object.prototype
```

通过示例代码可以发现，Function、Array 和 Object 都是函数，也都是构造函数。

### new 关键字

对于构造函数，另外能想到应该就是**可以结合 new 关键字创建对象实例**。例如：

```js
const int8 = new Int8Array([1,2])
const fn = new Function() {}
```





