# bugbountytraining靶场(四)

- **Source URL:** https://medium.com/@starkxun5215/bugbountytraining%E9%9D%B6%E5%9C%BA-%E5%9B%9B-378fa157f500?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20241104092618/https://medium.com/@starkxun5215/bugbountytraining%E9%9D%B6%E5%9C%BA-%E5%9B%9B-378fa157f500
- **Fetched:** 2026-12-24
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7760 (id 7760)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
在上一部分，我们找到了三个漏洞，分别是：

- 安全直接对象引用（IDOR）
- 存储XSS

目前成绩还不错，我们继续征程。

下一个漏洞我们需要借助一个小插件 [**LazySec**](https://chromewebstore.google.com/detail/lazysec/llegephenamkbmnjbjpgkdakkfmgeggp)，可以直接在谷歌商店搜索安装，这个插件可以发现web页面中的隐藏元素：

根据图上的操作，可以发现登录页面的顶部有一行文字，我们点击一下，没有反应，打开调试工具：

我们发现了一个id为`redirectUrl` 的关键字，直觉告诉我们应该马上去burp里搜寻这个id:

果然，在burp里我们发现了 `redirectUrl` ，同时还发现了参数`from` ,根据代码的逻辑，我们可以利用`from` 传入链接，观察时候有重定向之类的漏洞：

`https://www.bugbountytraining.com/fastfoodhackings/?from=https://youtube.com`
点击登录框顶部的链接，不出意外的跳转到了YouTube。很好，这是今天发现的第一个漏洞：**重定向**。

如果继续观察源码，我们不难发现， `from` 接受的参数都被写进了href里：

那么构造一个简单的payload，看看能不能触发XSS漏洞：

`javascript:alert(1)`
弹窗成功。今天的第二个漏洞：**XSS**。

还没有结束，如果再仔细一点，在前面搜集的`from` 参数下方，还有一个`type` 参数：

代码的逻辑是：如果`redirect'T'y` 的值等于1，那么就重定向到`redir` 的位置。

`window.location.href`会跳转到新的url地址，而这个地址是由`getHashValue()`函数内的`redir`获得。

`getHashValue`函数的作用是获取一个特定的哈希值，而哈希值是 URL 中 `#` 符号后面的部分，通常用于传递一些小的、临时性的数据

例如，如果 URL 为`http://starkxun.tn/#redir=someURL` ， `getHashValue("redir"),`将提取并返回值`someURL` 。


我们得到了两个参数：`type` 和 `redir` , 结合这些前置知识，我们可以构造出payload：

`https://www.bugbountytraining.com/fastfoodhackings/?from=lol123&type=1#redir=https://youtube.com`
打开链接后直接跳转了。

直观上，我们将测试开放重定向，就像我们对前一个参数所做的那样。然后，我们会尝试将其升级为XSS漏洞，希望能能成功。

`https://www.bugbountytraining.com/fastfoodhackings/?from=lol123&type=1#redir=javascript:alert(1)`
Boom! 弹窗成功！
