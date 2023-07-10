URL 是 Uniform Resource Locator 的缩写，即统一资源定位符。URL 就是一个给定的独特资源在 Web 上的地址。如果你从事 Web 前端开发有一段时间了，相信一定会遇到需要使用 JavaScript 判断 URL 地址信息合法性的时候。Types.js 中的 isURL() 方法就是专门用来检测 URL 格式的合法性方法。

## URL 格式

![URL 格式](http://www.yaohaixiao.com/wp-content/uploads/2021/05/absolute-uri-path.png])

完整的 URL 信息包括以下几点：

* 协议（protocol）：采用的协议方案；
* 登录信息（username & password）：（可选项）指定用户名和密码，用来从服务器获取资源时的认证信息；
* 服务器地址（hostname）：待访问的服务器地址。可以是域名形式也可以是 IP 地址；
* 服务器端口号（port）：；指定服务器连接网路的端口号；
* 带层次的文件路径（pathname）：指定服务器上的文件路径来定位特指的资源；
* 查询字符串（search）：（可选项）查询字符串参数；
* 片段标识符（hash）：（可选项）用来标记已获取资源中的子资源；

用 JavaScript 的正则表达式表示，大致如下：

```js
/^((protocol):)?\/\/((username):(password)@)?(hostname)(:(port))?(pathname)(\\?(search))?(#(hash))?/
```

## isURL() 方法

上面给出的正则表达式的复杂度较高，所以实际的 isURL() 方法采取将完整的 URL 地址的正则表达式分解，具体代码如下：

```js
import isString from './isString'

/**
 * 判断字符串是否为有效的 URL 地址
 * ========================================================================
 * @method isURL
 * @param {String} str - 要检测的字符串
 * @returns {Boolean}
 */
const isURL = (str) => {
  const protocol = '(https?:)?'
  const user = '([^\\/\\?\\#\\:]+)'
  const password = '(.+)'
  const auth = '(' + user + ':' + password + '@)?'
  const domain = '(([a-z\\d]([a-z\\d-]*[a-z\\d])*(\\.)?)+[a-z]{2,})'
  const ip = '((\\d{1,3}\\.){3}\\d{1,3})'
  const port = '(\\:\\d+)?'
  const path = '(\\/[-a-z\\d%_.~+]*)*'
  const search = '(\\?[;&a-z\\d%_.~+=-]*)?'
  const hash = '(\\#[-a-z\\d_]*)?'
  const url =
    '^' +
    protocol +
    '\\/\\/' +
    auth +
    '(' +
    domain +
    '|' +
    ip +
    ')' +
    port +
    path +
    search +
    hash +
    '$'
  const pattern = new RegExp(url, 'i')

  return isString(str) && !!pattern.test(str)
}

export default isURL

```