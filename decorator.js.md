<a name="Decorator"></a>

## Decorator
Decorate the `Axios` instance

**Kind**: global class  

* [Decorator](#Decorator)
    * [new Decorator(config)](#new_Decorator_new)
    * _instance_
        * [.v2](#Decorator+v2) ⇒ <code>AxiosInstance</code>
        * [.v3](#Decorator+v3) ⇒ <code>AxiosInstance</code>
        * [.request([pathname], [method], [data], [config])](#Decorator+request) ⇒ <code>PromiseLike</code>
    * _static_
        * [.defaults](#Decorator.defaults)
        * [.withDefaults(config)](#Decorator.withDefaults) ⇒ <code>object</code>
        * [.xmlBased(config)](#Decorator.xmlBased) ⇒ <code>AxiosInstance</code>
        * [.requestInterceptor()](#Decorator.requestInterceptor) ⇒ <code>function</code>
        * [.responseVerifier(certs)](#Decorator.responseVerifier) ⇒ <code>function</code>
        * [.jsonBased(config)](#Decorator.jsonBased) ⇒ <code>AxiosInstance</code>

<a name="new_Decorator_new"></a>

### new Decorator(config)
Decorate factory


| Param | Type | Description |
| --- | --- | --- |
| config | <code>object</code> | configuration |
| config.mchid | <code>string</code> \| <code>number</code> | The merchant ID |
| config.serial | <code>string</code> | The serial number of the merchant certificate |
| config.privateKey | <code>string</code> \| <code>buffer</code> | The merchant private key certificate |
| config.certs | <code>object</code> | The wechatpay provider size configuration, `{serial: publicCert}` pair |
| [config.secret] | <code>string</code> | The merchant secret key string |
| [config.merchant] | <code>object</code> | The merchant certificates, more @see {import('tls').createSecureContext} |
| [config.merchant.cert] | <code>string</code> \| <code>buffer</code> | The merchant cert chains in PEM format |
| [config.merchant.key] | <code>string</code> \| <code>buffer</code> | The merchant private keys in PEM format |
| [config.merchant.pfx] | <code>string</code> \| <code>buffer</code> | The merchant PFX or PKCS12 encoded private key and certificate chain. |
| [config.merchant.passphrase] | <code>string</code> \| <code>buffer</code> | The merchant shared passphrase used for a single private key and/or a PFX. |

<a name="Decorator+v2"></a>

### decorator.v2 ⇒ <code>AxiosInstance</code>
Getter APIv2's client (xmlBased)

**Kind**: instance property of [<code>Decorator</code>](#Decorator)  
**Returns**: <code>AxiosInstance</code> - - The axios instance  
<a name="Decorator+v3"></a>

### decorator.v3 ⇒ <code>AxiosInstance</code>
Getter APIv3's client (jsonBased)

**Kind**: instance property of [<code>Decorator</code>](#Decorator)  
**Returns**: <code>AxiosInstance</code> - - The axios instance  
<a name="Decorator+request"></a>

### decorator.request([pathname], [method], [data], [config]) ⇒ <code>PromiseLike</code>
Request the remote `pathname` by a HTTP `method` verb

**Kind**: instance method of [<code>Decorator</code>](#Decorator)  
**Returns**: <code>PromiseLike</code> - - The `AxiosPromise`  

| Param | Type | Description |
| --- | --- | --- |
| [pathname] | <code>string</code> | The pathname string. |
| [method] | <code>string</code> | The method string. |
| [data] | <code>object</code> \| <code>buffer</code> | The data. |
| [config] | <code>object</code> | The config. |

<a name="Decorator.defaults"></a>

### Decorator.defaults
**Kind**: static property of [<code>Decorator</code>](#Decorator)  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| defaults | <code>object</code> | The defaults configuration whose pased in `Axios`. |

<a name="Decorator.withDefaults"></a>

### Decorator.withDefaults(config) ⇒ <code>object</code>
Deep merge the input with the defaults

**Kind**: static method of [<code>Decorator</code>](#Decorator)  
**Returns**: <code>object</code> - - With the built-in configuration.  

| Param | Type | Description |
| --- | --- | --- |
| config | <code>object</code> | The configuration. |

<a name="Decorator.xmlBased"></a>

### Decorator.xmlBased(config) ⇒ <code>AxiosInstance</code>
Create an APIv2's client

**Kind**: static method of [<code>Decorator</code>](#Decorator)  
**Returns**: <code>AxiosInstance</code> - - The axios instance  

| Param | Type | Description |
| --- | --- | --- |
| config | <code>object</code> | configuration |
| [config.mchid] | <code>string</code> \| <code>number</code> | The merchant ID |
| [config.secret] | <code>string</code> | The merchant secret key string |
| [config.merchant] | <code>object</code> | The merchant certificates, more @see {import('tls').createSecureContext} |
| [config.merchant.cert] | <code>string</code> \| <code>buffer</code> | The merchant cert chains in PEM format |
| [config.merchant.key] | <code>string</code> \| <code>buffer</code> | The merchant private keys in PEM format |
| [config.merchant.pfx] | <code>string</code> \| <code>buffer</code> | The merchant PFX or PKCS12 encoded private key and certificate chain. |
| [config.merchant.passphrase] | <code>string</code> \| <code>buffer</code> | The merchant shared passphrase used for a single private key and/or a PFX. |

<a name="Decorator.requestInterceptor"></a>

### Decorator.requestInterceptor() ⇒ <code>function</code>
APIv3's requestInterceptor

**Kind**: static method of [<code>Decorator</code>](#Decorator)  
**Returns**: <code>function</code> - Named `signer` function  
<a name="Decorator.responseVerifier"></a>

### Decorator.responseVerifier(certs) ⇒ <code>function</code>
APIv3's responseVerifier

**Kind**: static method of [<code>Decorator</code>](#Decorator)  
**Returns**: <code>function</code> - Named as `verifier` function  

| Param | Type | Description |
| --- | --- | --- |
| certs | <code>object</code> | The wechatpay platform serial and certificate(s), `{serial: publicCert}` pair |

<a name="Decorator.jsonBased"></a>

### Decorator.jsonBased(config) ⇒ <code>AxiosInstance</code>
Create an APIv3's client

**Kind**: static method of [<code>Decorator</code>](#Decorator)  
**Returns**: <code>AxiosInstance</code> - - The axios instance  

| Param | Type | Description |
| --- | --- | --- |
| config | <code>object</code> | configuration |
| config.mchid | <code>string</code> \| <code>number</code> | The merchant ID |
| config.serial | <code>string</code> | The serial number of the merchant certificate |
| config.privateKey | <code>string</code> \| <code>buffer</code> | The merchant private key certificate |
| config.certs | <code>object</code> | The wechatpay platform serial and certificate(s), `{serial: publicCert}` pair |

