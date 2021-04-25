<a name="Multipart"></a>

## Multipart
Simple and lite of `multipart/form-data` implementation, most similar to `form-data`.

**Kind**: global class  
**Since**: v0.7.0  

* [Multipart](#Multipart)
    * [new Multipart()](#new_Multipart_new)
    * _instance_
        * [.mimeTypes](#Multipart+mimeTypes)
        * [.dashDash](#Multipart+dashDash)
        * [.boundary](#Multipart+boundary)
        * [.CRLF](#Multipart+CRLF)
        * [.data](#Multipart+data)
        * [.indices](#Multipart+indices)
        * [.toStringTag](#Multipart+toStringTag) ⇒ <code>string</code>
        * [.getBuffer()](#Multipart+getBuffer) ⇒ <code>Buffer</code>
        * [.getHeaders()](#Multipart+getHeaders) ⇒ <code>object.&lt;string, string&gt;</code>
        * [.appendMimeTypes(things)](#Multipart+appendMimeTypes) ⇒ [<code>Multipart</code>](#Multipart)
        * [.append(field, value, [filename])](#Multipart+append) ⇒ [<code>Multipart</code>](#Multipart)
        * [.toString()](#Multipart+toString) ⇒ <code>string</code>
        * [.custom()](#Multipart+custom) ⇒ <code>string</code>
    * _static_
        * [.toStringTag](#Multipart.toStringTag) ⇒ <code>string</code>

<a name="new_Multipart_new"></a>

### new Multipart()
Create a `multipart/form-data` buffer container for the meida(image/video) file uploading.

**Example**  
```js
(new Multipart())
  .append('a', 1)
  .append('b', '2')
  .append('c', Buffer.from('31'))
  .append('d', JSON.stringify({}), 'any.json')
  .append('e', require('fs').readFileSync('/path/your/file.jpg'), 'file.jpg')
  .getBuffer();
```
<a name="Multipart+mimeTypes"></a>

### multipart.mimeTypes
**Kind**: instance property of [<code>Multipart</code>](#Multipart)  
**Access**: protected  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| mimeTypes | <code>object.&lt;string, string&gt;</code> | Built-in mime-type mapping |

<a name="Multipart+dashDash"></a>

### multipart.dashDash
**Kind**: instance property of [<code>Multipart</code>](#Multipart)  
**Read only**: true  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| dashDash | <code>buffer</code> | Double `dash` buffer |

<a name="Multipart+boundary"></a>

### multipart.boundary
**Kind**: instance property of [<code>Multipart</code>](#Multipart)  
**Read only**: true  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| boundary | <code>buffer</code> | The boundary buffer. |

<a name="Multipart+CRLF"></a>

### multipart.CRLF
**Kind**: instance property of [<code>Multipart</code>](#Multipart)  
**Read only**: true  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| dashDash | <code>buffer</code> | Double `dash` buffer |

<a name="Multipart+data"></a>

### multipart.data
**Kind**: instance property of [<code>Multipart</code>](#Multipart)  
**Access**: protected  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| data | <code>Array.&lt;buffer&gt;</code> | The Multipart's data storage |

<a name="Multipart+indices"></a>

### multipart.indices
**Kind**: instance property of [<code>Multipart</code>](#Multipart)  
**Access**: protected  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| indices | <code>object.&lt;string, number&gt;</code> | The entities' value indices whose were in [data](#Multipart+data) |

<a name="Multipart+toStringTag"></a>

### multipart.toStringTag ⇒ <code>string</code>
**Kind**: instance property of [<code>Multipart</code>](#Multipart)  
**Returns**: <code>string</code> - - FormData string  
<a name="Multipart+getBuffer"></a>

### multipart.getBuffer() ⇒ <code>Buffer</code>
To retrieve the [Miltipart#data](Miltipart#data) buffer

**Kind**: instance method of [<code>Multipart</code>](#Multipart)  
**Returns**: <code>Buffer</code> - - The payload buffer  
<a name="Multipart+getHeaders"></a>

### multipart.getHeaders() ⇒ <code>object.&lt;string, string&gt;</code>
To retrieve the `Content-Type` multipart/form-data header

**Kind**: instance method of [<code>Multipart</code>](#Multipart)  
**Returns**: <code>object.&lt;string, string&gt;</code> - - The `Content-Type` header With [boundary](#Multipart+boundary)  
<a name="Multipart+appendMimeTypes"></a>

### multipart.appendMimeTypes(things) ⇒ [<code>Multipart</code>](#Multipart)
Append a customized [Multipart#mimeType](Multipart#mimeType)

**Kind**: instance method of [<code>Multipart</code>](#Multipart)  
**Returns**: [<code>Multipart</code>](#Multipart) - - The `Multipart` class instance self  

| Param | Type | Description |
| --- | --- | --- |
| things | <code>object.&lt;string, string&gt;</code> | The mime-type |

**Example**  
```js
.appendMimeTypes({p12: 'application/x-pkcs12'})
.appendMimeTypes({txt: 'text/plain'})
```
<a name="Multipart+append"></a>

### multipart.append(field, value, [filename]) ⇒ [<code>Multipart</code>](#Multipart)
Append data wrapped by [boundary](#Multipart+boundary)

**Kind**: instance method of [<code>Multipart</code>](#Multipart)  
**Returns**: [<code>Multipart</code>](#Multipart) - - The `Multipart` class instance self  

| Param | Type | Description |
| --- | --- | --- |
| field | <code>string</code> | The field |
| value | <code>string</code> \| <code>buffer</code> | The value |
| [filename] | <code>String</code> | Optional filename, when provided, then append the `Content-Type` after of the `Content-Disposition` |

<a name="Multipart+toString"></a>

### multipart.toString() ⇒ <code>string</code>
**Kind**: instance method of [<code>Multipart</code>](#Multipart)  
**Returns**: <code>string</code> - - FormData string  
<a name="Multipart+custom"></a>

### multipart.custom() ⇒ <code>string</code>
**Kind**: instance method of [<code>Multipart</code>](#Multipart)  
**Returns**: <code>string</code> - - FormData string  
<a name="Multipart.toStringTag"></a>

### Multipart.toStringTag ⇒ <code>string</code>
**Kind**: static property of [<code>Multipart</code>](#Multipart)  
**Returns**: <code>string</code> - - FormData string  
