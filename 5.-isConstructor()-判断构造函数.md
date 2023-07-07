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

而**普通对象**是没有 prototype 属性的：

```js
const sum = (a, b) => {
  return a + b
}
sum.prototype // -> 'undefined'
[].prototype // -> 'undefined'
{}.prototype // -> 'undefined'
```

### new 关键字

对于构造函数，另外能想到应该就是可以结合** new 关键字**创建对象实例。例如：

```js
const int8 = new Int8Array([1,2])
const fn = new Function() {}
```

普通函数（包括箭头函数）是不能和 new 关键一起使用创建对象实例的。例如：

```js
const sum = (a, b) => {
  return a + b
}

new sum() // -> 'TypeError: sum is not a constructor'

new alert() // -> 'TypeError: sum is not a constructor'

// BigInt() 只是一个普通函数
new BigInt(42) // -> 'TypeError: sum is not a constructor'
```

### constructor 属性



其实到此为止，我们已经将构造函数的特征都列举出来了。可以开始动手编写 isConstructor() 方法了。

## isConstructor() 方法的实现

```js
import isFunction from './isFunction'
import isNativeFunction from './isNativeFunction'

/**
 * 检测测试函数是否为构造函数
 * ========================================================================
 * @method isConstructor
 * @param {Function|Object} fn - 要测试的（构造）函数
 * @returns {Boolean} - fn 是构造函数返回 true，否则返回 false;
 */
const isConstructor = (fn) => {
  const proto = fn.prototype
  let instance

  // 必须是函数，必须有 prototype 原型
  // 否则就不是一个构造函数
  if (!isFunction(fn) || !proto) {
    return false
  }

  // 能够通过 new 关键字创建实例
  if (isNativeFunction(fn) && proto?.then) {
    // 判断 fn 是否为 Promise 构造函数
    // 针对 Promise 构造函数，需要传递 resolve 和 reject 两个参数
    instance = new fn((resolve, reject) => {})
  } else {
    instance = new fn()
  }

  return (
    (instance.constructor === fn && instance instanceof fn) ||
    (instance.constructor === Object && instance instanceof Object)
  )
}

export default isConstructor
```

