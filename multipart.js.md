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
        * [.EMPTY](#Multipart+EMPTY)
        * [.CRLF](#Multipart+CRLF)
        * [.data](#Multipart+data)
        * [.indices](#Multipart+indices)
        * [.toStringTag](#Multipart+toStringTag) ⇒ <code>string</code>
        * [.getBuffer()](#Multipart+getBuffer) ⇒ <code>Buffer</code>
        * [.getHeaders()](#Multipart+getHeaders) ⇒ <code>object.&lt;string, string&gt;</code>
        * [.appendMimeTypes(things)](#Multipart+appendMimeTypes) ⇒ <code>this</code>
        * [.append(name, value, [filename])](#Multipart+append) ⇒ <code>this</code>
        * [.formed(name, value, [filename])](#Multipart+formed) ⇒ <code>Array.&lt;(Buffer\|ReadStream)&gt;</code>
        * [.set(name, value, [filename])](#Multipart+set) ⇒ <code>this</code>
        * [.delete(name)](#Multipart+delete) ⇒ <code>this</code>
        * [.get(name)](#Multipart+get) ⇒ <code>Buffer</code> \| <code>ReadStream</code> \| <code>undefined</code>
        * [.getAll(name)](#Multipart+getAll) ⇒ <code>Array.&lt;(Buffer\|ReadStream)&gt;</code>
        * [.has(name)](#Multipart+has) ⇒ <code>boolean</code>
        * [.entries()](#Multipart+entries) ⇒ <code>Iterator.&lt;Array.&lt;EntryTuple.&lt;(string\|undefined), (Buffer\|ReadStream)&gt;&gt;&gt;</code>
        * [.keys()](#Multipart+keys) ⇒ <code>Iterator.&lt;(string\|undefined)&gt;</code>
        * [.values()](#Multipart+values) ⇒ <code>Iterator.&lt;(Buffer\|ReadStream)&gt;</code>
        * [.toJSON()](#Multipart+toJSON) ⇒ <code>object.&lt;string, string&gt;</code> \| <code>null</code>
        * [.iterator()](#Multipart+iterator) ⇒ <code>Iterator.&lt;Array.&lt;EntryTuple.&lt;(string\|undefined), (Buffer\|ReadStream)&gt;&gt;&gt;</code>
        * [.toString()](#Multipart+toString) ⇒ <code>string</code>
        * [.flowing()](#Multipart+flowing) ⇒ <code>Promise.&lt;this&gt;</code>
        * [.pipe(destination, [options])](#Multipart+pipe) ⇒ <code>stream.Writable</code>
        * [.IndexTuple](#Multipart+IndexTuple) : <code>array</code>
        * [.EntryTuple](#Multipart+EntryTuple) : <code>array</code>
    * _static_
        * [.toStringTag](#Multipart.toStringTag) ⇒ <code>string</code>

<a name="new_Multipart_new"></a>

### new Multipart()
Create a `multipart/form-data` buffer container for the media(image/video) file uploading.

**Example**  
```js
// buffer style(Synchronous)
(new Multipart())
  .append('a', 1)
  .append('b', '2')
  .append('c', Buffer.from('31'))
  .append('d', JSON.stringify({}), 'any.json')
  .append('e', require('fs').readFileSync('/path/your/file.jpg'), 'file.jpg')
  .getBuffer();
// stream style(Asynchronous)
(new Multipart())
  .append('f', require('fs').createReadStream('/path/your/file2.jpg'), 'file2.jpg')
  .pipe(require('fs').createWriteStream('./file3.jpg'));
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

<a name="Multipart+EMPTY"></a>

### multipart.EMPTY
**Kind**: instance property of [<code>Multipart</code>](#Multipart)  
**Read only**: true  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| EMPTY | <code>buffer</code> | An empty buffer |

<a name="Multipart+CRLF"></a>

### multipart.CRLF
**Kind**: instance property of [<code>Multipart</code>](#Multipart)  
**Read only**: true  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| CRLF | <code>buffer</code> | Double `dash` buffer |

<a name="Multipart+data"></a>

### multipart.data
**Kind**: instance property of [<code>Multipart</code>](#Multipart)  
**Access**: protected  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| data | <code>Array.&lt;(Buffer\|ReadStream)&gt;</code> | The Multipart's instance data storage |

<a name="Multipart+indices"></a>

### multipart.indices
**Kind**: instance property of [<code>Multipart</code>](#Multipart)  
**Access**: protected  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| indices | <code>Array.&lt;IndexTuple.&lt;(string\|undefined), number&gt;&gt;</code> | The entities' value indices whose were in [data](#Multipart+data) |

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

### multipart.appendMimeTypes(things) ⇒ <code>this</code>
Append a customized [Multipart#mimeType](Multipart#mimeType)

**Kind**: instance method of [<code>Multipart</code>](#Multipart)  
**Returns**: <code>this</code> - - The `Multipart` class instance self  

| Param | Type | Description |
| --- | --- | --- |
| things | <code>object.&lt;string, string&gt;</code> | The mime-type |

**Example**  
```js
.appendMimeTypes({p12: 'application/x-pkcs12'})
.appendMimeTypes({txt: 'text/plain'})
```
<a name="Multipart+append"></a>

### multipart.append(name, value, [filename]) ⇒ <code>this</code>
Append data wrapped by [boundary](#Multipart+boundary)

**Kind**: instance method of [<code>Multipart</code>](#Multipart)  
**Returns**: <code>this</code> - - The `Multipart` class instance self  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | The field name |
| value | <code>string</code> \| <code>Buffer</code> \| <code>ReadStream</code> | The value |
| [filename] | <code>string</code> | Optional filename, when provided, then append the `Content-Type` after of the `Content-Disposition` |

<a name="Multipart+formed"></a>

### multipart.formed(name, value, [filename]) ⇒ <code>Array.&lt;(Buffer\|ReadStream)&gt;</code>
Formed a named value, a filename reported to the server, when a Buffer or FileStream is passed as the second parameter.

**Kind**: instance method of [<code>Multipart</code>](#Multipart)  
**Returns**: <code>Array.&lt;(Buffer\|ReadStream)&gt;</code> - - The part of data  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | The field name |
| value | <code>string</code> \| <code>Buffer</code> \| <code>ReadStream</code> | The value |
| [filename] | <code>string</code> | Optional filename, when provided, then append the `Content-Type` after of the `Content-Disposition` |

<a name="Multipart+set"></a>

### multipart.set(name, value, [filename]) ⇒ <code>this</code>
Sets a new value for an existing key inside a [data](#Multipart+data) instance, or adds the key/value if it does not already exist.

**Kind**: instance method of [<code>Multipart</code>](#Multipart)  
**Returns**: <code>this</code> - - The Multipart instance  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | The field name |
| value | <code>string</code> \| <code>Buffer</code> \| <code>ReadStream</code> | The value |
| [filename] | <code>string</code> | Optional filename, when provided, then append the `Content-Type` after of the `Content-Disposition` |

<a name="Multipart+delete"></a>

### multipart.delete(name) ⇒ <code>this</code>
Deletes a key and its value(s) from a [data](#Multipart+data) instance

**Kind**: instance method of [<code>Multipart</code>](#Multipart)  
**Returns**: <code>this</code> - - The Multipart instance  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | The field name |

<a name="Multipart+get"></a>

### multipart.get(name) ⇒ <code>Buffer</code> \| <code>ReadStream</code> \| <code>undefined</code>
Returns the first value associated with a given key from within a [data](#Multipart+data) instance

**Kind**: instance method of [<code>Multipart</code>](#Multipart)  
**Returns**: <code>Buffer</code> \| <code>ReadStream</code> \| <code>undefined</code> - value - The value, undefined means none named key exists  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | The field name |

<a name="Multipart+getAll"></a>

### multipart.getAll(name) ⇒ <code>Array.&lt;(Buffer\|ReadStream)&gt;</code>
Returns all values associated with a given key from within a [data](#Multipart+data) instance

**Kind**: instance method of [<code>Multipart</code>](#Multipart)  
**Returns**: <code>Array.&lt;(Buffer\|ReadStream)&gt;</code> - value(s) - The value(s)  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | The field name |

<a name="Multipart+has"></a>

### multipart.has(name) ⇒ <code>boolean</code>
Returns a boolean stating whether a [data](#Multipart+data) instance contains a certain key.

**Kind**: instance method of [<code>Multipart</code>](#Multipart)  
**Returns**: <code>boolean</code> - - True for contains  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | The field name |

<a name="Multipart+entries"></a>

### multipart.entries() ⇒ <code>Iterator.&lt;Array.&lt;EntryTuple.&lt;(string\|undefined), (Buffer\|ReadStream)&gt;&gt;&gt;</code>
To go through all key/value pairs contained in this [data](#Multipart+data) instance

**Kind**: instance method of [<code>Multipart</code>](#Multipart)  
**Returns**: <code>Iterator.&lt;Array.&lt;EntryTuple.&lt;(string\|undefined), (Buffer\|ReadStream)&gt;&gt;&gt;</code> - - An Array Iterator key/value pairs.  
<a name="Multipart+keys"></a>

### multipart.keys() ⇒ <code>Iterator.&lt;(string\|undefined)&gt;</code>
To go through all keys contained in [data](#Multipart+data) instance

**Kind**: instance method of [<code>Multipart</code>](#Multipart)  
**Returns**: <code>Iterator.&lt;(string\|undefined)&gt;</code> - - An Array Iterator key pairs.  
<a name="Multipart+values"></a>

### multipart.values() ⇒ <code>Iterator.&lt;(Buffer\|ReadStream)&gt;</code>
To go through all values contained in [data](#Multipart+data) instance

**Kind**: instance method of [<code>Multipart</code>](#Multipart)  
**Returns**: <code>Iterator.&lt;(Buffer\|ReadStream)&gt;</code> - - An Array Iterator value pairs.  
<a name="Multipart+toJSON"></a>

### multipart.toJSON() ⇒ <code>object.&lt;string, string&gt;</code> \| <code>null</code>
The WeChatPay APIv3' specific, the `meta` JSON

**Kind**: instance method of [<code>Multipart</code>](#Multipart)  
**Returns**: <code>object.&lt;string, string&gt;</code> \| <code>null</code> - - The `meta{filename,sha1}` information.  
<a name="Multipart+iterator"></a>

### multipart.iterator() ⇒ <code>Iterator.&lt;Array.&lt;EntryTuple.&lt;(string\|undefined), (Buffer\|ReadStream)&gt;&gt;&gt;</code>
alias of [entries](#Multipart+entries)

**Kind**: instance method of [<code>Multipart</code>](#Multipart)  
**Returns**: <code>Iterator.&lt;Array.&lt;EntryTuple.&lt;(string\|undefined), (Buffer\|ReadStream)&gt;&gt;&gt;</code> - - An Array Iterator key/value pairs.  
<a name="Multipart+toString"></a>

### multipart.toString() ⇒ <code>string</code>
**Kind**: instance method of [<code>Multipart</code>](#Multipart)  
**Returns**: <code>string</code> - - FormData string  
<a name="Multipart+flowing"></a>

### multipart.flowing() ⇒ <code>Promise.&lt;this&gt;</code>
Pushing [data](#Multipart+data) into the readable BufferList

**Kind**: instance method of [<code>Multipart</code>](#Multipart)  
**Returns**: <code>Promise.&lt;this&gt;</code> - - The Multipart instance  
<a name="Multipart+pipe"></a>

### multipart.pipe(destination, [options]) ⇒ <code>stream.Writable</code>
Attaches a Writable stream to the [Multipart](#Multipart) instance

**Kind**: instance method of [<code>Multipart</code>](#Multipart)  
**Returns**: <code>stream.Writable</code> - - The destination, allowing for a chain of pipes  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| destination | <code>stream.Writable</code> |  | The destination for writing data |
| [options] | <code>object</code> |  | Pipe options |
| [options.end] | <code>boolean</code> | <code>true</code> | End the writer when the reader ends. Default: true. |

<a name="Multipart+IndexTuple"></a>

### multipart.IndexTuple : <code>array</code>
- two element array

**Kind**: instance typedef of [<code>Multipart</code>](#Multipart)  
**Access**: protected  
**Properties**

| Type | Description |
| --- | --- |
| <code>0</code> | string|undefined |
| <code>1</code> | number |

<a name="Multipart+EntryTuple"></a>

### multipart.EntryTuple : <code>array</code>
- two element array

**Kind**: instance typedef of [<code>Multipart</code>](#Multipart)  
**Access**: protected  
**Properties**

| Type | Description |
| --- | --- |
| <code>0</code> | string|undefined |
| <code>1</code> | Buffer|ReadStream |

<a name="Multipart.toStringTag"></a>

### Multipart.toStringTag ⇒ <code>string</code>
**Kind**: static property of [<code>Multipart</code>](#Multipart)  
**Returns**: <code>string</code> - - FormData string  
