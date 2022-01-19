<a name="Formatter"></a>

## Formatter
Provides easy used methods using in this project.

**Kind**: global class  

* [Formatter](#Formatter)
    * [.castCsvBill(buffer)](#Formatter.castCsvBill) ⇒ <code>object</code>
    * [.castCsvLine(row, [keys], [skipFirstChar], [separator])](#Formatter.castCsvLine) ⇒ <code>object</code>
    * [.nonce([size])](#Formatter.nonce) ⇒ <code>string</code>
    * [.timestamp()](#Formatter.timestamp) ⇒ <code>number</code>
    * [.authorization(mchid, nonce, signature, timestamp, serial)](#Formatter.authorization) ⇒ <code>string</code>
    * [.request(method, uri, timestamp, nonce, body)](#Formatter.request) ⇒ <code>string</code>
    * [.response(timestamp, nonce, body)](#Formatter.response) ⇒ <code>string</code>
    * [.joinedByLineFeed(...pieces)](#Formatter.joinedByLineFeed) ⇒ <code>string</code>
    * [.ksort(thing)](#Formatter.ksort) ⇒ <code>object</code>
    * [.queryStringLike(thing)](#Formatter.queryStringLike) ⇒ <code>string</code>

<a name="Formatter.castCsvBill"></a>

### Formatter.castCsvBill(buffer) ⇒ <code>object</code>
Cast the `CSV` bill.

**Kind**: static method of [<code>Formatter</code>](#Formatter)  
**Returns**: <code>object</code> - - The casted source intputs as {rows, summary} Object  

| Param | Type | Description |
| --- | --- | --- |
| buffer | <code>string</code> \| <code>Buffer</code> | CSV file content. |

<a name="Formatter.castCsvLine"></a>

### Formatter.castCsvLine(row, [keys], [skipFirstChar], [separator]) ⇒ <code>object</code>
Cast the `CSV` line string by the keys named object.

**Kind**: static method of [<code>Formatter</code>](#Formatter)  
**Returns**: <code>object</code> - - The casted source line as Object  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| row | <code>string</code> |  | CSV line. |
| [keys] | <code>Array.&lt;string&gt;</code> |  | CSV headers. |
| [skipFirstChar] | <code>boolean</code> | <code>true</code> | Skip the first character of the CSV line, default is true. |
| [separator] | <code>string</code> | <code>&quot;&#x27;,&#x60;&#x27;&quot;</code> | Split separator, default is ',`' (two chars). |

<a name="Formatter.nonce"></a>

### Formatter.nonce([size]) ⇒ <code>string</code>
Generate a Base62 random string aka `nonce`, similar as `crypto.randomBytes`.

**Kind**: static method of [<code>Formatter</code>](#Formatter)  
**Returns**: <code>string</code> - - Base62 random string.  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [size] | <code>number</code> | <code>32</code> | Nonce string length, default is 32 bytes. |

<a name="Formatter.timestamp"></a>

### Formatter.timestamp() ⇒ <code>number</code>
Retrieve the current `Unix` timestamp.

**Kind**: static method of [<code>Formatter</code>](#Formatter)  
**Returns**: <code>number</code> - Epoch timestamp.  
<a name="Formatter.authorization"></a>

### Formatter.authorization(mchid, nonce, signature, timestamp, serial) ⇒ <code>string</code>
Formatting for the heading `Authorization` value.

**Kind**: static method of [<code>Formatter</code>](#Formatter)  
**Returns**: <code>string</code> - - The APIv3 Authorization `header` value  

| Param | Type | Description |
| --- | --- | --- |
| mchid | <code>string</code> \| <code>number</code> | The merchant ID. |
| nonce | <code>string</code> | The Nonce string. |
| signature | <code>string</code> | The base64-encoded `Rsa.sign` ciphertext. |
| timestamp | <code>string</code> \| <code>number</code> | The `Unix` timestamp. |
| serial | <code>string</code> | The serial number of the merchant public certification. |

<a name="Formatter.request"></a>

### Formatter.request(method, uri, timestamp, nonce, body) ⇒ <code>string</code>
Formatting this `HTTP.request` for `Rsa.sign` input.

**Kind**: static method of [<code>Formatter</code>](#Formatter)  
**Returns**: <code>string</code> - - The content for `Rsa.sign`  

| Param | Type | Description |
| --- | --- | --- |
| method | <code>string</code> | The HTTP verb, must be the uppercase sting. |
| uri | <code>string</code> | Combined string with `URL.pathname` and `URL.search`. |
| timestamp | <code>string</code> \| <code>number</code> | The `Unix` timestamp, should be the one used in `authorization`. |
| nonce | <code>string</code> | The `Nonce` string, should be the one used in `authorization`. |
| body | <code>string</code> | The playload string, HTTP `GET` should be an empty string. |

<a name="Formatter.response"></a>

### Formatter.response(timestamp, nonce, body) ⇒ <code>string</code>
Formatting this `HTTP.response` for `Rsa.verify` input.

**Kind**: static method of [<code>Formatter</code>](#Formatter)  
**Returns**: <code>string</code> - - The content for `Rsa.verify`  

| Param | Type | Description |
| --- | --- | --- |
| timestamp | <code>string</code> \| <code>number</code> | The `Unix` timestamp, should be the one from `response.headers[wechatpay-timestamp]`. |
| nonce | <code>string</code> | The `Nonce` string, should be the one from `response.headers[wechatpay-nonce]`. |
| body | <code>string</code> | The response payload string, HTTP status(`204`) should be an empty string. |

<a name="Formatter.joinedByLineFeed"></a>

### Formatter.joinedByLineFeed(...pieces) ⇒ <code>string</code>
Joined this inputs by for `Line Feed`(LF) char.

**Kind**: static method of [<code>Formatter</code>](#Formatter)  
**Returns**: <code>string</code> - - The joined string.  

| Param | Type | Description |
| --- | --- | --- |
| ...pieces | <code>Array.&lt;string&gt;</code> | The string(s) joined by line feed. |

<a name="Formatter.ksort"></a>

### Formatter.ksort(thing) ⇒ <code>object</code>
Sorts an Object by key.

**Kind**: static method of [<code>Formatter</code>](#Formatter)  
**Returns**: <code>object</code> - - The sorted object.  

| Param | Type | Description |
| --- | --- | --- |
| thing | <code>object</code> | The input object. |

<a name="Formatter.queryStringLike"></a>

### Formatter.queryStringLike(thing) ⇒ <code>string</code>
Like `queryString` does but without the `sign` and `empty value` entities.

**Kind**: static method of [<code>Formatter</code>](#Formatter)  
**Returns**: <code>string</code> - - The sorted object.  

| Param | Type | Description |
| --- | --- | --- |
| thing | <code>object</code> | The input object. |

