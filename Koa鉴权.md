# koa 鉴权实战

## session-cookie方式

```js
// cookie.js
const http = require("http")
http
    .createServer((req, res) => {
        if(req.url === '/favicon.ico'){
            res.end('');
            return;
        }
        // 观察cookie存在
        console.log('cookie:', req.headers.cookie);  //第一次访问返回 undefined
        // 设置cookie
        res.setHeader('Set-Cookie', 'cookie1=abc;'); //在response 上设置cookie
        res.end('hello cookie!!');
    })
    .listen(3000)
```

> 上面是一段使用 Cookie 的代码，Cookie的设置的本质是通过http协议，将Response header 上加入 **set-cookie** 的键，而值是一个 KVpair(键值对)的形式，例如： cookieA=foo

> Cookie 的存储最大只能到 4kb，一个浏览器理论上浏览器只能存 300 个 cookies，一个域下有 20 个 cookie对。

> Cookie 有个很大的安全问题。使用javascript就可以轻易获取到cookie的信息，因此登录状态的存储（有状态）和http的特性（无状态）就形成一个矛盾，解决的策略就是使用 cookie + session。session 通过在
因此就需要来一个 "抛砖引玉" 

HttpOnly
signed

redis


## Token 验证

## JWT(JSON WEB TOKEN)原理解析
