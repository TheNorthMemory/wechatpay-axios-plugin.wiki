## Functions

<dl>
<dt><a href="#isProcessEnv">isProcessEnv()</a> ⇒ <code>boolean</code></dt>
<dd><p>Similar to <code>isStandardBrowserEnv</code>, just check it&#39;s running in a Node environment</p>
</dd>
<dt><a href="#isProcessFormData">isProcessFormData(val)</a> ⇒ <code>boolean</code></dt>
<dd><p>Determine if a value is a <code>form-data</code> node module</p>
</dd>
<dt><a href="#userAgent">userAgent()</a> ⇒ <code>string</code></dt>
<dd><p>Compose the <code>User-Agent</code> content</p>
</dd>
<dt><a href="#implicityReturnValues">implicityReturnValues(message, response)</a> ⇒ <code>AssertionError</code></dt>
<dd><p>Customize an <code>AssertionError</code> with the original <code>data</code>, minimum implementated the <code>AxiosResponse</code> stucture.</p>
<p>Note here: It&#39;s not a good idea that thrown the <code>AssertionError</code> from <code>axios.transformData</code> <code>forEach</code> stack.
           The fulfilled <code>AxiosResponse</code> is <code>{ status, statusText, headers, config, request }</code>,
           here can only touched the <code>data</code> and <code>headers</code>, postpone onto next major version to re-design.</p>
</dd>
</dl>

<a name="isProcessEnv"></a>

## isProcessEnv() ⇒ <code>boolean</code>
Similar to `isStandardBrowserEnv`, just check it's running in a Node environment

**Kind**: global function  
**Returns**: <code>boolean</code> - Ture on Node, otherwise false  
<a name="isProcessFormData"></a>

## isProcessFormData(val) ⇒ <code>boolean</code>
Determine if a value is a `form-data` node module

**Kind**: global function  
**Returns**: <code>boolean</code> - True if value is a `form-data` module, otherwise false  
**See**

- https://github.com/axios/axios/issues/323
- https://github.com/axios/axios/issues/3023


| Param | Type | Description |
| --- | --- | --- |
| val | <code>Object</code> | To test value |

<a name="userAgent"></a>

## userAgent() ⇒ <code>string</code>
Compose the `User-Agent` content

**Kind**: global function  
**Returns**: <code>string</code> - - The `User-Agent` value  
<a name="implicityReturnValues"></a>

## implicityReturnValues(message, response) ⇒ <code>AssertionError</code>
Customize an `AssertionError` with the original `data`, minimum implementated the `AxiosResponse` stucture.

Note here: It's not a good idea that thrown the `AssertionError` from `axios.transformData` `forEach` stack.
           The fulfilled `AxiosResponse` is `{ status, statusText, headers, config, request }`,
           here can only touched the `data` and `headers`, postpone onto next major version to re-design.

**Kind**: global function  
**Returns**: <code>AssertionError</code> - - The customized AssertionError  

| Param | Type | Description |
| --- | --- | --- |
| message | <code>string</code> | The message |
| response | <code>string</code> \| <code>object</code> \| <code>any</code> | the response |
| ...params | <code>Array.&lt;string&gt;</code> \| <code>Array.&lt;int&gt;</code> | the params |

