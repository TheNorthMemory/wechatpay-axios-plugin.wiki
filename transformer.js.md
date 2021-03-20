<a name="Transformer"></a>

## Transformer
An Axios customizaton transform.

**Kind**: global class  

* [Transformer](#Transformer)
    * [.mchid](#Transformer.mchid)
    * [.secret](#Transformer.secret)
    * [.request](#Transformer.request)
    * [.response](#Transformer.response)
    * [.signer(data)](#Transformer.signer) ⇒ <code>object</code>
    * [.toXml(data)](#Transformer.toXml) ⇒ <code>string</code>
    * [.toObject(xml)](#Transformer.toObject) ⇒ <code>object</code> \| <code>buffer</code>
    * [.verifier(data)](#Transformer.verifier) ⇒ <code>object</code>

<a name="Transformer.mchid"></a>

### Transformer.mchid
**Kind**: static property of [<code>Transformer</code>](#Transformer)  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| mchid | <code>string</code> | The merchant ID |

<a name="Transformer.secret"></a>

### Transformer.secret
**Kind**: static property of [<code>Transformer</code>](#Transformer)  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| secret | <code>string</code> | The merchant secret key string |

<a name="Transformer.request"></a>

### Transformer.request
**Kind**: static property of [<code>Transformer</code>](#Transformer)  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| request | <code>array</code> | @see {import('axios').AxiosTransformer} |

<a name="Transformer.response"></a>

### Transformer.response
**Kind**: static property of [<code>Transformer</code>](#Transformer)  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| response | <code>array</code> | @see {import('axios').AxiosTransformer} |

<a name="Transformer.signer"></a>

### Transformer.signer(data) ⇒ <code>object</code>
Compose the pre-request data signature

Note here: While the [MCHID] is set, then checking the input data matching with it.

**Kind**: static method of [<code>Transformer</code>](#Transformer)  
**Returns**: <code>object</code> - - With data signature  

| Param | Type | Description |
| --- | --- | --- |
| data | <code>object</code> | The API request parameters |

<a name="Transformer.toXml"></a>

### Transformer.toXml(data) ⇒ <code>string</code>
Translation the javascript's object to the XML string

**Kind**: static method of [<code>Transformer</code>](#Transformer)  
**Returns**: <code>string</code> - - XML string  

| Param | Type | Description |
| --- | --- | --- |
| data | <code>object</code> | The API request parameters |

<a name="Transformer.toObject"></a>

### Transformer.toObject(xml) ⇒ <code>object</code> \| <code>buffer</code>
Translation the XML string to the javascript's object.

**Kind**: static method of [<code>Transformer</code>](#Transformer)  
**Returns**: <code>object</code> \| <code>buffer</code> - - Parsed as object for xml, buffer for `bufferArray`  

| Param | Type | Description |
| --- | --- | --- |
| xml | <code>string</code> \| <code>buffer</code> | XML string or `bufferArray` |

<a name="Transformer.verifier"></a>

### Transformer.verifier(data) ⇒ <code>object</code>
Validation the response data with the `sign` string.

**Kind**: static method of [<code>Transformer</code>](#Transformer)  
**Returns**: <code>object</code> - - The API response data  

| Param | Type | Description |
| --- | --- | --- |
| data | <code>object</code> | The API response data |

