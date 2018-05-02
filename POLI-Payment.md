# POLI Payment

#### 基本认证
基本认证是通过使用 MerchantCode(商家代码)/AuthenticationCode(认证码) 对来唯一且安全地识别POLi商家的手段。 

#### 请求API，
要在POLi中使用基本身份验证，您需要格式化字符串，如下所示：
```
        MerchantCode:AuthenticationCode
        Then Base64 encode it:
        TWVyY2hhbnRDb2RlOkF1dGhlbnRpY2F0aW9uQ29kZQ==
        And put it as the 'Authorization' header, with the word 'Basic' in-front of it:
        Authorization: Basic TWVyY2hhbnRDb2RlOkF1dGhlbnRpY2F0aW9uQ29kZQ==
```
#### 具体PHP请求

```
 $auth = base64_encode('MerchantCode:AuthenticationCode');
 $header = array();
 $header[] = 'Authorization: Basic '.$auth;
```

> 警告：无论何时传送给我们的POLi API，都一定要包含此标题。包含在Header中


#### curl需要用到一个请求包
下载地址：https://raw.githubusercontent.com/bagder/ca-bundle/master/ca-bundle.crt
```
curl_setopt( $ch, CURLOPT_CAINFO, "ca-bundle.crt");

```


**iBank访问详细信息 - 模拟已完成和已取消的付款**

**iBank访问详细信息 - 模拟收据未验证的付款**

注册POLI，他们会发过来

