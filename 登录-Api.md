当前（2015-12-17）版本的 Smart QQ（w.qq.com）只支持二维码登录。

登录的目的是获得以下五个数据：

- `ptwebqq`：从 Cookie 中获取
- `vfwebqq`：从请求的返回数据中获得
- `clientid`：为固定值`53999199`（Number 类型）
- `psessionid`：从请求的返回数据中获得
- `uin`：从请求的返回数据中获得

### 流程一：获得二维码

请求方式：Get

请求 URL：https://ssl.ptlogin2.qq.com/ptqrshow?appid=501004106&e=0&l=M&s=5&d=72&v=4&t=0.1

返回内容：二维码


### 流程二：确认二维码扫描成功

请求方式：Get

请求 URL：https://ssl.ptlogin2.qq.com/ptqrlogin?webqq_type=10&remember_uin=1&login2qq=1&aid=501004106&u1=http%3A%2F%2Fw.qq.com%2Fproxy.html%3Flogin2qq%3D1%26webqq_type%3D10&ptredirect=0&ptlang=2052&daid=164&from_ui=1&pttype=1&dumy=&fp=loginerroralert&action=0-0-157510&mibao_css=m_webqq&t=1&g=1&js_type=0&js_ver=10143&login_sig=&pt_randsalt=0

Referer：https://ui.ptlogin2.qq.com/cgi-bin/login?daid=164&target=self&style=16&mibao_css=m_webqq&appid=501004106&enable_qlogin=0&no_verifyimg=1&s_url=http%3A%2F%2Fw.qq.com%2Fproxy.html&f_url=loginerroralert&strong_login=1&login_state=10&t=20131024001

返回内容：

扫描前（未失效）：

```
ptuiCB('66','0','','0','二维码未失效。（3203423232）','');
```

扫描前（已失效）：

```
ptuiCB('65','0','','0','二维码已失效。(4012918406)', '');
```

扫描后，认证前：

```
ptuiCB('66','0','','0','二维码认证中。（3203423232）','');
```

认证后：

```
ptuiCB('66','0','','0','http://ptlogin4.web2.qq.com/check_sig?xxxxxx','');
```

保存这里获得的 URL，用作下次请求。

### 流程三：获得`ptwebqq`

请求方式：Get

请求 URL：刚才获得的 URL

Referer：http://s.web2.qq.com/proxy.html?v=20130916001&callback=1&id=1

请求后将 Cookie 中的`ptwebqq`保存下来。

### 流程四：获得`vfwebqq`

请求方式：Get

请求 URL：http://s.web2.qq.com/api/getvfwebqq?ptwebqq=#{ptwebqq}&clientid=53999199&psessionid=&t=#{t}

Referer：http://s.web2.qq.com/proxy.html?v=20130916001&callback=1&id=1

URL 中有两个动态参数：`ptwebqq`为刚才获得的`ptwebqq`，`t`为当前时间的时间戳（待考证）。

返回数据为 Json，将`root.result.vfwebqq`保存下来。

### 流程五：获得`psessionid`和`uin`

请求方式：Post

请求 URL：http://d1.web2.qq.com/channel/login2

Referer：http://d1.web2.qq.com/proxy.html?v=20151105001&callback=1&id=2

表单数据只有一个，Name 为`r`，Value 是一个 Json，它的格式为：

```
{
  "ptwebqq": "#{ptwebqq}",
  "clientid": 53999199,
  "psessionid": "",
  "status": "online",
}
```

其中真正的动态参数只有`ptwebqq`。

返回数据为 Json，将`root.result.uin`和`root.result.psessionid`保存下来。

需要注意的是，这里也返回了一个`root.result.vfwebqq`，但是这个值是无用的，不要将它替换掉之前的`vfwebqq`。

到此为止整个登录流程就结束了，概括一下最开始提到的五个数据：

- `ptwebqq`：在流程三中通过 Cookie 得到
- `vfwebqq`：在流程四中通过返回的 Json 得到（在流程五中也会返回一个相同名称的值，不要使用那个）
- `uin`：在流程五中通过返回的 Json 得到（其实好像就是 qq 号）
- `psessionid`：在流程五中通过返回的 Json 得到
- `clientid`：固定值为`53999199`（注意是 Number 类型）

