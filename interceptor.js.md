## Classes

<dl>
<dt><a href="#interceptor">interceptor</a></dt>
<dd></dd>
</dl>

## Typedefs

<dl>
<dt><a href="#apiConfig">apiConfig</a> : <code>Object</code></dt>
<dd><p>The wechatpay consumer side configuration</p>
</dd>
<dt><a href="#platformCertificates">platformCertificates</a> : <code>Object.&lt;string, (string|buffer)&gt;</code></dt>
<dd></dd>
</dl>

<a name="interceptor"></a>

## interceptor
**Kind**: global class  
<a name="new_interceptor_new"></a>

### new interceptor(axios, apiConfig)
register a named request as `signer`(for APIv3 Authorization)
     and a named response as `verifier`(for APIv3 Verification)
onto `Axios.interceptors`

**Returns**: <code>AxiosInstance</code> - - A decorated AxiosInstance  

| Param | Type | Description |
| --- | --- | --- |
| axios | <code>AxiosInstance</code> | The AxiosInstance |
| apiConfig | [<code>apiConfig</code>](#apiConfig) | The wechatpay consumer side configuration |

<a name="apiConfig"></a>

## apiConfig : <code>Object</code>
The wechatpay consumer side configuration

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| mchid | <code>string</code> \| <code>number</code> | The merchant ID |
| serial | <code>string</code> | The serial number of the merchant certificate |
| privateKey | <code>string</code> \| <code>buffer</code> | The merchant private key certificate |
| certs | [<code>platformCertificates</code>](#platformCertificates) | The wechatpay provider size configuration, `{serial: publicCert}` pair |

<a name="platformCertificates"></a>

## platformCertificates : <code>Object.&lt;string, (string\|buffer)&gt;</code>
**Kind**: global typedef  
