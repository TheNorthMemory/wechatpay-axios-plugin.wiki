## Classes

<dl>
<dt><a href="#Aes">Aes</a></dt>
<dd><p>Aes - Advanced Encryption Standard</p>
</dd>
<dt><a href="#AesGcm">AesGcm</a></dt>
<dd><p>Aes encrypt/decrypt using <code>aes-256-gcm</code> algorithm with <code>AAD</code>.</p>
</dd>
<dt><a href="#AesEcb">AesEcb</a></dt>
<dd><p>Aes encrypt/decrypt using <code>aes-256-ecb</code> algorithm with pkcs7padding.</p>
</dd>
</dl>

## Functions

<dl>
<dt><a href="#padding">padding(thing, [optional])</a> ⇒ <code>Buffer</code></dt>
<dd><p>padding, 32 bytes/256 bits <code>secret key</code> may optional need the last block.</p>
</dd>
<dt><a href="#unpadding">unpadding(thing)</a> ⇒ <code>Buffer</code></dt>
<dd><p>unpadding</p>
</dd>
</dl>

<a name="Aes"></a>

## Aes
Aes - Advanced Encryption Standard

**Kind**: global class  

* [Aes](#Aes)
    * [.hex](#Aes.hex)
    * [.utf8](#Aes.utf8)
    * [.base64](#Aes.base64)
    * [.BLOCK_SIZE](#Aes.BLOCK_SIZE)
    * [.ALGO_AES_256_GCM](#Aes.ALGO_AES_256_GCM)
    * [.ALGO_AES_256_ECB](#Aes.ALGO_AES_256_ECB)
    * [.pkcs7](#Aes.pkcs7)
    * [.encrypt()](#Aes.encrypt) ⇒ <code>string</code>
    * [.decrypt()](#Aes.decrypt) ⇒ <code>string</code>

<a name="Aes.hex"></a>

### Aes.hex
**Kind**: static property of [<code>Aes</code>](#Aes)  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| hex | <code>string</code> | Alias of `hex` string |

<a name="Aes.utf8"></a>

### Aes.utf8
**Kind**: static property of [<code>Aes</code>](#Aes)  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| utf8 | <code>string</code> | Alias of `utf8` string |

<a name="Aes.base64"></a>

### Aes.base64
**Kind**: static property of [<code>Aes</code>](#Aes)  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| base64 | <code>string</code> | Alias of `base64` string |

<a name="Aes.BLOCK_SIZE"></a>

### Aes.BLOCK\_SIZE
**Kind**: static property of [<code>Aes</code>](#Aes)  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| BLOCK_SIZE | <code>integer</code> | The `aes` block size |

<a name="Aes.ALGO_AES_256_GCM"></a>

### Aes.ALGO\_AES\_256\_GCM
**Kind**: static property of [<code>Aes</code>](#Aes)  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| ALGO_AES_256_GCM | <code>string</code> | The `aes-256-gcm` algorithm |

<a name="Aes.ALGO_AES_256_ECB"></a>

### Aes.ALGO\_AES\_256\_ECB
**Kind**: static property of [<code>Aes</code>](#Aes)  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| ALGO_AES_256_ECB | <code>string</code> | The `aes-256-ecb` algorithm |

<a name="Aes.pkcs7"></a>

### Aes.pkcs7
**Kind**: static property of [<code>Aes</code>](#Aes)  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| pkcs7 | <code>object</code> | The PKCS7 padding/unpadding container |

<a name="Aes.encrypt"></a>

### Aes.encrypt() ⇒ <code>string</code>
Back compatible [encrypt](#AesGcm.encrypt), shall removed future

**Kind**: static method of [<code>Aes</code>](#Aes)  
**Returns**: <code>string</code> - Base64-encoded ciphertext.  
<a name="Aes.decrypt"></a>

### Aes.decrypt() ⇒ <code>string</code>
Back compatible [decrypt](#AesGcm.decrypt), shall removed future

**Kind**: static method of [<code>Aes</code>](#Aes)  
**Returns**: <code>string</code> - Utf-8 plaintext.  
<a name="AesGcm"></a>

## AesGcm
Aes encrypt/decrypt using `aes-256-gcm` algorithm with `AAD`.

**Kind**: global class  

* [AesGcm](#AesGcm)
    * [.encrypt(iv, key, plaintext, aad)](#AesGcm.encrypt) ⇒ <code>string</code>
    * [.decrypt(iv, key, ciphertext, aad)](#AesGcm.decrypt) ⇒ <code>string</code>

<a name="AesGcm.encrypt"></a>

### AesGcm.encrypt(iv, key, plaintext, aad) ⇒ <code>string</code>
Encrypts plaintext.

**Kind**: static method of [<code>AesGcm</code>](#AesGcm)  
**Returns**: <code>string</code> - Base64-encoded ciphertext.  

| Param | Type | Description |
| --- | --- | --- |
| iv | <code>string</code> | The initialization vector, 16 bytes string. |
| key | <code>string</code> | The secret key, 32 bytes string. |
| plaintext | <code>string</code> | Text to encode. |
| aad | <code>string</code> | The additional authenticated data, maybe empty string. |

<a name="AesGcm.decrypt"></a>

### AesGcm.decrypt(iv, key, ciphertext, aad) ⇒ <code>string</code>
Decrypts ciphertext.

**Kind**: static method of [<code>AesGcm</code>](#AesGcm)  
**Returns**: <code>string</code> - Utf-8 plaintext.  

| Param | Type | Description |
| --- | --- | --- |
| iv | <code>string</code> | The initialization vector, 16 bytes string. |
| key | <code>string</code> | The secret key, 32 bytes string. |
| ciphertext | <code>string</code> | Base64-encoded ciphertext. |
| aad | <code>string</code> | The additional authenticated data, maybe empty string. |

<a name="AesEcb"></a>

## AesEcb
Aes encrypt/decrypt using `aes-256-ecb` algorithm with pkcs7padding.

**Kind**: global class  

* [AesEcb](#AesEcb)
    * [.encrypt(plaintext, key, [iv])](#AesEcb.encrypt) ⇒ <code>string</code>
    * [.decrypt(ciphertext, key, [iv])](#AesEcb.decrypt) ⇒ <code>string</code>

<a name="AesEcb.encrypt"></a>

### AesEcb.encrypt(plaintext, key, [iv]) ⇒ <code>string</code>
Encrypts plaintext.

**Kind**: static method of [<code>AesEcb</code>](#AesEcb)  
**Returns**: <code>string</code> - Base64-encoded ciphertext.  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| plaintext | <code>string</code> |  | Text to encode. |
| key | <code>string</code> |  | The secret key, 32 bytes string. |
| [iv] | <code>string</code> | <code>null</code> | The initialization vector, default is null. |

<a name="AesEcb.decrypt"></a>

### AesEcb.decrypt(ciphertext, key, [iv]) ⇒ <code>string</code>
Decrypts ciphertext.
Notes here: While turns the `setAutoPadding(true)`, it works well.
            Beause the `pkcs5padding` is a subset of `pkcs7padding`.
            Let's `unpadding` self.

**Kind**: static method of [<code>AesEcb</code>](#AesEcb)  
**Returns**: <code>string</code> - Utf-8 plaintext.  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| ciphertext | <code>string</code> |  | Base64-encoded ciphertext. |
| key | <code>string</code> |  | The secret key, 32 bytes string. |
| [iv] | <code>string</code> | <code>null</code> | The initialization vector, default is null. |

<a name="padding"></a>

## padding(thing, [optional]) ⇒ <code>Buffer</code>
padding, 32 bytes/256 bits `secret key` may optional need the last block.

**Kind**: global function  
**Returns**: <code>Buffer</code> - - The PADDING tailed payload  
**See**: https://tools.ietf.org/html/rfc2315#section-10.3
<quote>
The padding can be removed unambiguously since all input is
    padded and no padding string is a suffix of another. This
    padding method is well-defined if and only if k < 256;
    methods for larger k are an open issue for further study.
</quote>  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| thing | <code>string</code> \| <code>Buffer</code> |  | The input |
| [optional] | <code>boolean</code> | <code>true</code> | The flag for the last padding |

<a name="unpadding"></a>

## unpadding(thing) ⇒ <code>Buffer</code>
unpadding

**Kind**: global function  
**Returns**: <code>Buffer</code> - - The PADDING wiped payload  

| Param | Type | Description |
| --- | --- | --- |
| thing | <code>string</code> \| <code>Buffer</code> | The input |

