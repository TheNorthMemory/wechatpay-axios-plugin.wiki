## Classes

<dl>
<dt><a href="#Hash">Hash</a></dt>
<dd><p>Crypto hash functions utils.
<a href="https://pay.weixin.qq.com/wiki/doc/api/jsapi.php?chapter=4_3">Specification</a></p>
</dd>
</dl>

## Constants

<dl>
<dt><a href="#md5">md5</a></dt>
<dd></dd>
<dt><a href="#hex">hex</a></dt>
<dd></dd>
<dt><a href="#sha256">sha256</a></dt>
<dd></dd>
<dt><a href="#sha1">sha1</a></dt>
<dd></dd>
<dt><a href="#MD5">MD5</a></dt>
<dd></dd>
<dt><a href="#HMAC-SHA256">HMAC-SHA256</a></dt>
<dd></dd>
</dl>

<a name="Hash"></a>

## Hash
Crypto hash functions utils.
[Specification](https://pay.weixin.qq.com/wiki/doc/api/jsapi.php?chapter=4_3)

**Kind**: global class  

* [Hash](#Hash)
    * [.md5(thing, [key], [agency])](#Hash.md5) ⇒ <code>string</code>
    * [.hmac(thing, key, [algorithm])](#Hash.hmac) ⇒ <code>string</code>
    * ~~[.hmacSha256(thing, key)](#Hash.hmacSha256) ⇒ <code>string</code>~~
    * [.sha1(thing)](#Hash.sha1) ⇒ <code>string</code>
    * [.sha256(thing)](#Hash.sha256) ⇒ <code>string</code>
    * [.equals(known, [user])](#Hash.equals) ⇒ <code>boolean</code>
    * [.sign(type, data, key)](#Hash.sign) ⇒ <code>string</code>

<a name="Hash.md5"></a>

### Hash.md5(thing, [key], [agency]) ⇒ <code>string</code>
Calculate the input string with an optional secret `key` in MD5,
when the `key` is Falsey, this method works as normal `MD5`.

- [agency] is available {@since v0.4.3}, [spec](https://work.weixin.qq.com/api/doc/90000/90135/90281)

**Kind**: static method of [<code>Hash</code>](#Hash)  
**Returns**: <code>string</code> - - data signature  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| thing | <code>string</code> \| <code>Buffer</code> |  | The input string. |
| [key] | <code>string</code> |  | The secret key string. |
| [agency] | <code>boolean</code> \| <code>number</code> \| <code>string</code> | <code>false</code> | The secret **key** is from wework, placed with `true` or better of the `AgentId` value. |

<a name="Hash.hmac"></a>

### Hash.hmac(thing, key, [algorithm]) ⇒ <code>string</code>
Calculate the input string with a secret `key` as of `algorithm` string which is one of the 'sha256', 'sha512' etc.

**Kind**: static method of [<code>Hash</code>](#Hash)  
**Returns**: <code>string</code> - - data signature  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| thing | <code>string</code> \| <code>Buffer</code> |  | The input string. |
| key | <code>string</code> |  | The secret key string. |
| [algorithm] | <code>string</code> | <code>&quot;sha256&quot;</code> | The algorithm string, default is `sha256`. |

<a name="Hash.hmacSha256"></a>

### ~~Hash.hmacSha256(thing, key) ⇒ <code>string</code>~~
***Deprecated***

**Kind**: static method of [<code>Hash</code>](#Hash)  
**Returns**: <code>string</code> - - data signature  

| Param | Type | Description |
| --- | --- | --- |
| thing | <code>string</code> \| <code>Buffer</code> | The input string. |
| key | <code>string</code> | The secret key string. |

<a name="Hash.sha1"></a>

### Hash.sha1(thing) ⇒ <code>string</code>
Calculate the input in SHA1.

**Kind**: static method of [<code>Hash</code>](#Hash)  
**Returns**: <code>string</code> - - data signature  

| Param | Type | Description |
| --- | --- | --- |
| thing | <code>string</code> \| <code>Buffer</code> | The input. |

<a name="Hash.sha256"></a>

### Hash.sha256(thing) ⇒ <code>string</code>
Calculate the input in SHA256.

**Kind**: static method of [<code>Hash</code>](#Hash)  
**Returns**: <code>string</code> - - data signature  

| Param | Type | Description |
| --- | --- | --- |
| thing | <code>string</code> \| <code>Buffer</code> | The input. |

<a name="Hash.equals"></a>

### Hash.equals(known, [user]) ⇒ <code>boolean</code>
Wrapping the builtins `crypto.timingSafeEqual` function.

**Kind**: static method of [<code>Hash</code>](#Hash)  
**Returns**: <code>boolean</code> - - Returns true when the two are equal, false otherwise.  

| Param | Type | Description |
| --- | --- | --- |
| known | <code>string</code> | The string of known length to compare against. |
| [user] | <code>string</code> | The user-supplied string. |

<a name="Hash.sign"></a>

### Hash.sign(type, data, key) ⇒ <code>string</code>
Utils of the data signature calculation.

**Kind**: static method of [<code>Hash</code>](#Hash)  
**Returns**: <code>string</code> - - The data signature.  

| Param | Type | Description |
| --- | --- | --- |
| type | <code>string</code> | The sign type, one of the MD5 or HMAC-SHA256. |
| data | <code>object</code> | The input data. |
| key | <code>string</code> | The secret key string. |

<a name="md5"></a>

## md5
**Kind**: global constant  
<a name="hex"></a>

## hex
**Kind**: global constant  
<a name="sha256"></a>

## sha256
**Kind**: global constant  
<a name="sha1"></a>

## sha1
**Kind**: global constant  
<a name="MD5"></a>

## MD5
**Kind**: global constant  
<a name="HMAC-SHA256"></a>

## HMAC-SHA256
**Kind**: global constant  
