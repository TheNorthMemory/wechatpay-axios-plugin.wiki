## Classes

<dl>
<dt><a href="#Rsa">Rsa</a></dt>
<dd><p>Provides some methods for the RSA <code>sha256WithRSAEncryption</code> with <code>RSA_PKCS1_OAEP_PADDING</code>.</p>
</dd>
</dl>

## Constants

<dl>
<dt><a href="#sha1">sha1</a> : <code>string</code></dt>
<dd></dd>
<dt><a href="#utf8">utf8</a> : <code>string</code></dt>
<dd></dd>
<dt><a href="#base64">base64</a> : <code>string</code></dt>
<dd></dd>
<dt><a href="#sha256WithRSAEncryption">sha256WithRSAEncryption</a> : <code>string</code></dt>
<dd></dd>
</dl>

<a name="Rsa"></a>

## Rsa
Provides some methods for the RSA `sha256WithRSAEncryption` with `RSA_PKCS1_OAEP_PADDING`.

**Kind**: global class  

* [Rsa](#Rsa)
    * [.encrypt(plaintext, publicCertificate)](#Rsa.encrypt) ⇒ <code>string</code>
    * [.decrypt(ciphertext, privateKeyCertificate)](#Rsa.decrypt) ⇒ <code>string</code>
    * [.sign(message, privateKeyCertificate)](#Rsa.sign) ⇒ <code>string</code>
    * [.verify(message, signature, publicCertificate)](#Rsa.verify) ⇒ <code>boolean</code>

<a name="Rsa.encrypt"></a>

### Rsa.encrypt(plaintext, publicCertificate) ⇒ <code>string</code>
Encrypts text with sha256WithRSAEncryption/RSA_PKCS1_OAEP_PADDING.
Recommended Node Limits Version >= 12.9.0 (`oaepHash` was available), even if it works on v10.15.0.

**Kind**: static method of [<code>Rsa</code>](#Rsa)  
**Returns**: <code>string</code> - Base64-encoded ciphertext.  

| Param | Type | Description |
| --- | --- | --- |
| plaintext | <code>string</code> | Cleartext to encode. |
| publicCertificate | <code>string</code> \| <code>buffer</code> | A PEM encoded public certificate. |

<a name="Rsa.decrypt"></a>

### Rsa.decrypt(ciphertext, privateKeyCertificate) ⇒ <code>string</code>
Decrypts base64 encoded string with `privateKeyCertificate`.
Recommended Node Limits Version >= 12.9.0 (`oaepHash` was available), even if it works on v10.15.0.

**Kind**: static method of [<code>Rsa</code>](#Rsa)  
**Returns**: <code>string</code> - Utf-8 plaintext.  

| Param | Type | Description |
| --- | --- | --- |
| ciphertext | <code>string</code> | Was previously encrypted string using the corresponding public certificate. |
| privateKeyCertificate | <code>string</code> \| <code>buffer</code> | A PEM encoded private key certificate. |

<a name="Rsa.sign"></a>

### Rsa.sign(message, privateKeyCertificate) ⇒ <code>string</code>
Creates and returns a `Sign` string that uses `sha256WithRSAEncryption`.

**Kind**: static method of [<code>Rsa</code>](#Rsa)  
**Returns**: <code>string</code> - Base64-encoded signature.  

| Param | Type | Description |
| --- | --- | --- |
| message | <code>string</code> \| <code>buffer</code> | Content will be `crypto.Sign`. |
| privateKeyCertificate | <code>string</code> \| <code>buffer</code> | A PEM encoded private key certificate. |

<a name="Rsa.verify"></a>

### Rsa.verify(message, signature, publicCertificate) ⇒ <code>boolean</code>
Verifying the `message` with given `signature` string that uses `sha256WithRSAEncryption`.

**Kind**: static method of [<code>Rsa</code>](#Rsa)  
**Returns**: <code>boolean</code> - True is passed, false is failed.  

| Param | Type | Description |
| --- | --- | --- |
| message | <code>string</code> \| <code>buffer</code> | Content will be `crypto.Verify`. |
| signature | <code>string</code> | The base64-encoded ciphertext. |
| publicCertificate | <code>string</code> \| <code>buffer</code> | A PEM encoded public certificate. |

<a name="sha1"></a>

## sha1 : <code>string</code>
**Kind**: global constant  
<a name="utf8"></a>

## utf8 : <code>string</code>
**Kind**: global constant  
<a name="base64"></a>

## base64 : <code>string</code>
**Kind**: global constant  
<a name="sha256WithRSAEncryption"></a>

## sha256WithRSAEncryption : <code>string</code>
**Kind**: global constant  
