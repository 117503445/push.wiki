## 变量解释

- ${username} 被推送者的微信名称。在被推送者注册成功时，推送服务会下发 Username。

## 接口

### GET Text 接口

```plaintext
GET https://push.gh.117503445.top:20000/push/text/v1?name=${username}&text=Hello
```

最简单的文本推送接口，因为是 GET，可以直接用浏览器访问调用。

### POST Text 接口

```plaintext
POST https://push.gh.117503445.top:20000/push/text/v1?name=${username}

This is a complex text.#@￥你好
```

使用 POST 接口时，在 URL 中 提供 Username 参数，然后将 text 放在 request body 中即可。相比 GET Text接口，这个接口的目的是为了防止转义问题。建议由程序进行接口调用时，优先使用本接口。

### POST Card 接口

```plaintext
POST https://push.gh.117503445.top:20000/push/card/v1

{
    "name": ${username},
    "title": "MyTitle",
    "description": "MyDescription",
    "url": "https://www.baidu.com",
    "btnTxt": "mybtntxt"
}
```

可以用来传输卡片信息。字段解释详见 <https://work.weixin.qq.com/api/doc/90000/90135/90236#%E6%96%87%E6%9C%AC%E5%8D%A1%E7%89%87%E6%B6%88%E6%81%AF>

### POST Markdown 接口

```plaintext
POST https://push.gh.117503445.top:20000/push/markdown/v1?name=${username}&text=Hello

# Markdown

## Title 2

text test .
```

可以发送 Markdown 信息，但是在微信客户端看不到，只能在企业微信才看得到。