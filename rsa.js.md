## Classes

<dl>
<dt><a href="#Rsa">Rsa</a></dt>
<dd><p>Provides some methods for the RSA <code>sha256WithRSAEncryption</code> with <code>RSA_PKCS1_OAEP_PADDING</code>.</p>
</dd>
</dl>

## Constants

<dl>
<dt><a href="#sha1">sha1</a></dt>
<dd></dd>
<dt><a href="#utf8">utf8</a></dt>
<dd></dd>
<dt><a href="#base64">base64</a></dt>
<dd></dd>
<dt><a href="#sha256WithRSAEncryption">sha256WithRSAEncryption</a></dt>
<dd></dd>
</dl>

## Functions

<dl>
<dt><a href="#paddingModeLimitedCheck">paddingModeLimitedCheck(code)</a> ⇒ <code>void</code></dt>
<dd></dd>
</dl>

<a name="Rsa"></a>

## Rsa
Provides some methods for the RSA `sha256WithRSAEncryption` with `RSA_PKCS1_OAEP_PADDING`.

**Kind**: global class  

* [Rsa](#Rsa)
    * [.RSA_PKCS1_OAEP_PADDING](#Rsa.RSA_PKCS1_OAEP_PADDING)
    * [.RSA_PKCS1_PADDING](#Rsa.RSA_PKCS1_PADDING)
    * [.encrypt(plaintext, publicKey, padding)](#Rsa.encrypt) ⇒ <code>string</code>
    * [.decrypt(ciphertext, privateKey, padding)](#Rsa.decrypt) ⇒ <code>string</code>
    * [.sign(message, privateKey)](#Rsa.sign) ⇒ <code>string</code>
    * [.verify(message, signature, publicKey)](#Rsa.verify) ⇒ <code>boolean</code>

<a name="Rsa.RSA_PKCS1_OAEP_PADDING"></a>

### Rsa.RSA\_PKCS1\_OAEP\_PADDING
Alias of the `RSA_PKCS1_OAEP_PADDING` mode

**Kind**: static property of [<code>Rsa</code>](#Rsa)  
<a name="Rsa.RSA_PKCS1_PADDING"></a>

### Rsa.RSA\_PKCS1\_PADDING
Alias of the `RSA_PKCS1_PADDING` mode

**Kind**: static property of [<code>Rsa</code>](#Rsa)  
<a name="Rsa.encrypt"></a>

### Rsa.encrypt(plaintext, publicKey, padding) ⇒ <code>string</code>
Encrypts text with sha256WithRSAEncryption/RSA_PKCS1_OAEP_PADDING.
Recommended Node Limits Version >= 12.9.0 (`oaepHash` was available), even if it works on v10.15.0.

**Kind**: static method of [<code>Rsa</code>](#Rsa)  
**Returns**: <code>string</code> - Base64-encoded ciphertext.  
**Throws**:

- <code>RangeError</code> - While the padding isn't `RSA_PKCS1_OAEP_PADDING` nor `RSA_PKCS1_PADDING`.


| Param | Type | Description |
| --- | --- | --- |
| plaintext | <code>string</code> | Cleartext to encode. |
| publicKey | <code>string</code> \| <code>Buffer</code> | A PEM encoded public certificate. |
| padding | <code>number</code> | Supporting `RSA_PKCS1_OAEP_PADDING` or `RSA_PKCS1_PADDING`, default is `RSA_PKCS1_OAEP_PADDING`. |

<a name="Rsa.decrypt"></a>

### Rsa.decrypt(ciphertext, privateKey, padding) ⇒ <code>string</code>
Decrypts base64 encoded string with `privateKey`.
Recommended Node Limits Version >= 12.9.0 (`oaepHash` was available), even if it works on v10.15.0.

**Kind**: static method of [<code>Rsa</code>](#Rsa)  
**Returns**: <code>string</code> - Utf-8 plaintext.  
**Throws**:

- <code>RangeError</code> - While the padding isn't `RSA_PKCS1_OAEP_PADDING` nor `RSA_PKCS1_PADDING`.


| Param | Type | Description |
| --- | --- | --- |
| ciphertext | <code>string</code> | Was previously encrypted string using the corresponding public certificate. |
| privateKey | <code>string</code> \| <code>Buffer</code> | A PEM encoded private key certificate. |
| padding | <code>number</code> | Supporting `RSA_PKCS1_OAEP_PADDING` or `RSA_PKCS1_PADDING`, default is `RSA_PKCS1_OAEP_PADDING`. |

<a name="Rsa.sign"></a>

### Rsa.sign(message, privateKey) ⇒ <code>string</code>
Creates and returns a `Sign` string that uses `sha256WithRSAEncryption`.

**Kind**: static method of [<code>Rsa</code>](#Rsa)  
**Returns**: <code>string</code> - Base64-encoded signature.  

| Param | Type | Description |
| --- | --- | --- |
| message | <code>string</code> \| <code>Buffer</code> | Content will be `crypto.Sign`. |
| privateKey | <code>string</code> \| <code>Buffer</code> | A PEM encoded private key certificate. |

<a name="Rsa.verify"></a>

### Rsa.verify(message, signature, publicKey) ⇒ <code>boolean</code>
Verifying the `message` with given `signature` string that uses `sha256WithRSAEncryption`.

**Kind**: static method of [<code>Rsa</code>](#Rsa)  
**Returns**: <code>boolean</code> - True is passed, false is failed.  

| Param | Type | Description |
| --- | --- | --- |
| message | <code>string</code> \| <code>Buffer</code> | Content will be `crypto.Verify`. |
| signature | <code>string</code> | The base64-encoded ciphertext. |
| publicKey | <code>string</code> \| <code>Buffer</code> | A PEM encoded public certificate. |

<a name="sha1"></a>

## sha1
**Kind**: global constant  
<a name="utf8"></a>

## utf8
**Kind**: global constant  
<a name="base64"></a>

## base64
**Kind**: global constant  
<a name="sha256WithRSAEncryption"></a>

## sha256WithRSAEncryption
**Kind**: global constant  
<a name="paddingModeLimitedCheck"></a>

## paddingModeLimitedCheck(code) ⇒ <code>void</code>
**Kind**: global function  
**Throws**:

- <code>RangeError</code> - While the padding isn't `RSA_PKCS1_OAEP_PADDING` nor `RSA_PKCS1_PADDING`.


| Param | Type | Description |
| --- | --- | --- |
| code | <code>number</code> | Supporting `RSA_PKCS1_OAEP_PADDING` or `RSA_PKCS1_PADDING`, default is `RSA_PKCS1_OAEP_PADDING`. |

