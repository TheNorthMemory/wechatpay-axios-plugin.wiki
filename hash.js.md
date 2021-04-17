<a name="Hash"></a>

## Hash
Crypto hash functions utils.
Specification @link https://pay.weixin.qq.com/wiki/doc/api/jsapi.php?chapter=4_3

**Kind**: global class  

* [Hash](#Hash)
    * [.md5(thing, [key], [agency])](#Hash.md5) ⇒ <code>string</code>
    * [.hmac(thing, key, [algorithm])](#Hash.hmac) ⇒ <code>string</code>
    * ~~[.hmacSha256(thing, key)](#Hash.hmacSha256) ⇒ <code>string</code>~~
    * [.sha1(thing)](#Hash.sha1) ⇒ <code>string</code>
    * [.sha256(thing)](#Hash.sha256) ⇒ <code>string</code>
    * [.sign(type, data, key)](#Hash.sign) ⇒ <code>object</code>

<a name="Hash.md5"></a>

### Hash.md5(thing, [key], [agency]) ⇒ <code>string</code>
Calculate the input string with an optional secret `key` in MD5,
when the `key` is Falsey, this method works as normal `MD5`.

- [agency] is available since v0.4.3, spec @link https://work.weixin.qq.com/api/doc/90000/90135/90281

**Kind**: static method of [<code>Hash</code>](#Hash)  
**Returns**: <code>string</code> - - data signature  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| thing | <code>string</code> \| <code>buffer</code> |  | The input string. |
| [key] | <code>string</code> |  | The secret key string. |
| [agency] | <code>boolean</code> \| <code>number</code> \| <code>string</code> | <code>false</code> | The secret **key** is from wework, placed with `true` or better of the `AgentId` value. |

<a name="Hash.hmac"></a>

### Hash.hmac(thing, key, [algorithm]) ⇒ <code>string</code>
Calculate the input string with a secret `key` as of `algorithm` string which is one of the 'sha256', 'sha512' etc.

**Kind**: static method of [<code>Hash</code>](#Hash)  
**Returns**: <code>string</code> - - data signature  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| thing | <code>string</code> \| <code>buffer</code> |  | The input string. |
| key | <code>string</code> |  | The secret key string. |
| [algorithm] | <code>string</code> | <code>&quot;sha256&quot;</code> | The algorithm string, default is `sha256`. |

<a name="Hash.hmacSha256"></a>

### ~~Hash.hmacSha256(thing, key) ⇒ <code>string</code>~~
***Deprecated***

**Kind**: static method of [<code>Hash</code>](#Hash)  
**Returns**: <code>string</code> - - data signature  

| Param | Type | Description |
| --- | --- | --- |
| thing | <code>string</code> \| <code>buffer</code> | The input string. |
| key | <code>string</code> | The secret key string. |

<a name="Hash.sha1"></a>

### Hash.sha1(thing) ⇒ <code>string</code>
Calculate the input in SHA1.

**Kind**: static method of [<code>Hash</code>](#Hash)  
**Returns**: <code>string</code> - - data signature  

| Param | Type | Description |
| --- | --- | --- |
| thing | <code>string</code> \| <code>buffer</code> | The input. |

<a name="Hash.sha256"></a>

### Hash.sha256(thing) ⇒ <code>string</code>
Calculate the input in SHA256.

**Kind**: static method of [<code>Hash</code>](#Hash)  
**Returns**: <code>string</code> - - data signature  

| Param | Type | Description |
| --- | --- | --- |
| thing | <code>string</code> \| <code>buffer</code> | The input. |

<a name="Hash.sign"></a>

### Hash.sign(type, data, key) ⇒ <code>object</code>
Utils of the data signature calculation.

**Kind**: static method of [<code>Hash</code>](#Hash)  
**Returns**: <code>object</code> - - With data signature  

| Param | Type | Description |
| --- | --- | --- |
| type | <code>string</code> | The sign type, one of the MD5 or HMAC-SHA256. |
| data | <code>object</code> | The input data. |
| key | <code>string</code> | The secret key string. |

