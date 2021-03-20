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
