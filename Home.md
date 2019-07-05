# BB.Vip API Document

- - - - - -

## API 文档简介

欢迎使用BBVIP API，API分为[公共接口](#公共接口)和[私有接口](#私有接口)，你可以使用公共接口查询行情数据，并使用私有接口进行交易。


### 公共接口

**接口列表总览：**
- 1.1 获取交易对
- 1.2 获取行情
- 1.3 获取深度
- 1.4 获取历史成交数据 

### 私有接口

对于私有接口，为了防止请求在网络传输过程中被篡改，您需要使用您的secretkey做签名认证，以保证我们收到的请求为您本人发出。
对于secretkey的获取徐登录网站获得(https://www.bb.vip/account/api)

**签名认证算法**

签名生成规则如下：参与签名的字段包括accesskey(通过网站获取与secretkey一样),nonce（随机字符串——这里是时间戳）, 请求的所有参数。对所有待签名参数按照字段名的ASCII 码从小到大排序（字典序）后，使用键值对的格式（即key1=value1&key2=value2…）拼接成字符串newString。这里需要注意的是所有参数名均为小写字符。对newString作HMAC-SHA1签名得到newString2，然后使用base64编码，最后当成Authorization头的值放在header进行传输。（参考阿里云的oss签名方式）.

即Authorization=(string1)。 示例：

```
accesskey=Wm3WZYTPz0wzccnW
number=123
makret=btc_usdt
nonce=1414587488
price=4567.89
type=1
```

步骤1. 对所有待签名参数先转成全部小写再按照字段名的ASCII 码从小到大排序（字典序）后，使用URL键值对的格式（即key1=value1&key2=value2…）拼接成字符串newString：
```
accesskey=Wm3WZYTPz0wzccnW&market=btc_usdt&nonce=1414587488&number=123&price=4567.89&type=1
```

步骤2. 对newString用secretkey进行HMAC-SHA1签名，得到newString2：

```
0f9de62fce790f9a083d5c****5740ceb90c27ed
```

步骤3. 对newString2进行base64编码等到signature：
```
HJHSJJK
```

步骤4. 把Authorization的键值对放在header传输：
Authorization = signature

最终效果可能是长这样：
```
POST /api/open/v1/order HTTP/1.1
Host: tradeapi.bb.vip
Authorization: 0f9de62fce790f9a083d5c****5740ceb90c27ed
cache-control: no-cache

Content-Disposition: form-data; name="market"

btc_usdt

Content-Disposition: form-data; name="nonce"

1414587488

Content-Disposition: form-data; name="AccessKey"

Wm3WZYTPz0wzccnW
```


**注意事项**

nonce为时间戳,而且不能与服务器时间相差超过1分钟

**接口列表总览：**
- 2.1 下单
- 2.2 查询账号资产信息
- 2.3 下单的查询（委托单）
- 2.4 委托单批量查询
- 2.5 委托单的取消
- 2.6 获取充值地址
- 2.7 获取充值记录
- 2.8 获取提现地址
- 2.9 获取提现记录
- 2.10 提现