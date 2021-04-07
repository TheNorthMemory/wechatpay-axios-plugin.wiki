## Classes

<dl>
<dt><a href="#Wechatpay">Wechatpay</a></dt>
<dd><p>A Wechatpay APIv2&amp;v3&#39;s amazing client.</p>
<pre><code class="language-js">const {Wechatpay} = require(&#39;wechatpay-axios-plugin&#39;)
const wxpay = new Wechatpay({
  mchid,
  serial,
  privateKey: &#39;-----BEGIN PRIVATE KEY-----&#39; + &#39;...&#39; + &#39;-----END PRIVATE KEY-----&#39;,
  certs: {
    &#39;serial_number&#39;: &#39;-----BEGIN CERTIFICATE-----&#39; + &#39;...&#39; + &#39;-----END CERTIFICATE-----&#39;
  },
  secret,
  merchant: {
    cert,
    key,
    // pfx,
    // passphase,
  }
})

wxpay.v2.pay.micropay({}).then(console.info).catch(console.error)

wxpay.v2.secapi.pay.refund.POST({}).then(console.info).catch(console.error)

wxpay.V3.Marketing.Busifavor.Stocks.post({})
  .then(({data}) =&gt; console.info(data))
  .catch(({response: {data}}) =&gt; console.error(data))

wxpay.V3.Pay.Transactions.Native.post({})
  .then(({data: {code_url}}) =&gt; console.info(code_url))
  .catch(({response: {data}}) =&gt; console.error(data))

;(async () =&gt; {
  try {
    const {data: detail} = await wxpay.V3.Pay.Transactions.Id.$transaction_id$
      .get({params: {mchid: &#39;1230000109&#39;}, transaction_id: &#39;1217752501201407033233368018&#39;})
    // or simple like this
    // const {data: detail} = await wxpay.V3.Pay.Transactions.Id[&#39;{transaction_id}&#39;]
    //   .get({params: {mchid: &#39;1230000109&#39;}, transaction_id: &#39;1217752501201407033233368018&#39;})
    // or simple like this
    // const {data: detail} = await wxpay.v3.pay.transactions.id[&#39;1217752501201407033233368018&#39;]
    //   .get({params: {mchid: &#39;1230000109&#39;}})
    console.info(detail)
  } catch({response: {status, statusText, data}}) {
    console.error(status, statusText, data)
  }
})()
</code></pre>
</dd>
</dl>

## Functions

<dl>
<dt><a href="#get">get(target, property)</a> ⇒ <code>object</code></dt>
<dd></dd>
</dl>

<a name="Wechatpay"></a>

## Wechatpay
A Wechatpay APIv2&v3's amazing client.

```js
const {Wechatpay} = require('wechatpay-axios-plugin')
const wxpay = new Wechatpay({
  mchid,
  serial,
  privateKey: '-----BEGIN PRIVATE KEY-----' + '...' + '-----END PRIVATE KEY-----',
  certs: {
    'serial_number': '-----BEGIN CERTIFICATE-----' + '...' + '-----END CERTIFICATE-----'
  },
  secret,
  merchant: {
    cert,
    key,
    // pfx,
    // passphase,
  }
})

wxpay.v2.pay.micropay({}).then(console.info).catch(console.error)

wxpay.v2.secapi.pay.refund.POST({}).then(console.info).catch(console.error)

wxpay.V3.Marketing.Busifavor.Stocks.post({})
  .then(({data}) => console.info(data))
  .catch(({response: {data}}) => console.error(data))

wxpay.V3.Pay.Transactions.Native.post({})
  .then(({data: {code_url}}) => console.info(code_url))
  .catch(({response: {data}}) => console.error(data))

;(async () => {
  try {
    const {data: detail} = await wxpay.V3.Pay.Transactions.Id.$transaction_id$
      .get({params: {mchid: '1230000109'}, transaction_id: '1217752501201407033233368018'})
    // or simple like this
    // const {data: detail} = await wxpay.V3.Pay.Transactions.Id['{transaction_id}']
    //   .get({params: {mchid: '1230000109'}, transaction_id: '1217752501201407033233368018'})
    // or simple like this
    // const {data: detail} = await wxpay.v3.pay.transactions.id['1217752501201407033233368018']
    //   .get({params: {mchid: '1230000109'}})
    console.info(detail)
  } catch({response: {status, statusText, data}}) {
    console.error(status, statusText, data)
  }
})()
```

**Kind**: global class  

* [Wechatpay](#Wechatpay)
    * [new Wechatpay(config)](#new_Wechatpay_new)
    * [.client](#Wechatpay.client)
    * [.handler](#Wechatpay.handler)
    * [.normalize(str)](#Wechatpay.normalize) ⇒ <code>string</code>
    * [.compose([prefix], [suffix])](#Wechatpay.compose) ⇒ <code>Proxy</code>
    * [.chain(pathname)](#Wechatpay.chain) ⇒ <code>function</code>

<a name="new_Wechatpay_new"></a>

### new Wechatpay(config)
Constructor of the magic APIv2&v3's `chain`.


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

<a name="Wechatpay.client"></a>

### Wechatpay.client
**Kind**: static property of [<code>Wechatpay</code>](#Wechatpay)  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| client | <code>Decorator</code> | The Decorator instance |

<a name="Wechatpay.handler"></a>

### Wechatpay.handler
**Kind**: static property of [<code>Wechatpay</code>](#Wechatpay)  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| handler | <code>object</code> | A `Getter` handler object |

<a name="Wechatpay.normalize"></a>

### Wechatpay.normalize(str) ⇒ <code>string</code>
Normalize the `str` by the rules: `PascalCase` -> `camelCase` & `camelCase` -> `camel-case` & `$dynamic$` -> `{dynamic}`

**Kind**: static method of [<code>Wechatpay</code>](#Wechatpay)  
**Returns**: <code>string</code> - - The transformed string  

| Param | Type | Description |
| --- | --- | --- |
| str | <code>string</code> | The string waiting for normalization |

<a name="Wechatpay.compose"></a>

### Wechatpay.compose([prefix], [suffix]) ⇒ <code>Proxy</code>
Compose a named function with `prefix` and `suffix` whose joined by a `slash(/)`

**Kind**: static method of [<code>Wechatpay</code>](#Wechatpay)  
**Returns**: <code>Proxy</code> - - With a special `Getter` Function.  

| Param | Type | Description |
| --- | --- | --- |
| [prefix] | <code>string</code> | The prefix string. |
| [suffix] | <code>string</code> | The suffix string. |

<a name="Wechatpay.chain"></a>

### Wechatpay.chain(pathname) ⇒ <code>function</code>
Chain the input pathname with several HTTP verbs onto a `Function` object.
The standardized verbs(methods) are defined in all-uppercase US-ASCII letters.

**Kind**: static method of [<code>Wechatpay</code>](#Wechatpay)  
**Returns**: <code>function</code> - - Named as given `pathname` function  
**See**: https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods  

| Param | Type | Description |
| --- | --- | --- |
| pathname | <code>string</code> | The pathname string. |

<a name="get"></a>

## get(target, property) ⇒ <code>object</code>
**Kind**: global function  
**Returns**: <code>object</code> - - An object or object's property  

| Param | Type | Description |
| --- | --- | --- |
| target | <code>object</code> | The object |
| property | <code>string</code> | The property |

**Properties**

| Name | Type | Description |
| --- | --- | --- |
| get | <code>function</code> | Object's `getter` handler |

