# AdGuard Scriptlets and Resources
[![Build Status](https://travis-ci.org/AdguardTeam/Scriptlets.svg?branch=master)](https://travis-ci.org/AdguardTeam/Scriptlets)

* [Scriptlets](#scriptlets)
    * [Syntax](#syntax)
    * [Available scriptlets](#available-scriptlets)
        * [abort-current-inline-script](#abort-current-inline-script)
        * [abort-on-property-read](#abort-on-property-read)
        * [abort-on-property-write](#abort-on-property-write)
        * [adjust-setInterval](#adjust-setInterval)
        * [adjust-setTimeout](#adjust-setTimeout)
        * [debug-current-inline-script](#debug-current-inline-script)
        * [debug-on-property-read](#debug-on-property-read)
        * [debug-on-property-write](#debug-on-property-write)
        * [dir-string](#dir-string)
        * [disable-newtab-links](#disable-newtab-links)
        * [google-analytics-ga](#google-analytics-ga-scriptlet)
        * [google-analytics](#google-analytics-scriptlet)
        * [googlesyndication-adsbygoogle](#googlesyndication-adsbygoogle-scriptlet)
        * [googletagmanager-gtm](#googletagmanager-gtm-scriptlet)
        * [googletagservices-gpt](#googletagservices-gpt-scriptlet)
        * [json-prune](#json-prune)
        * [log-addEventListener](#log-addEventListener)
        * [log-eval](#log-eval)
        * [log-setInterval](#log-setInterval)
        * [log-setTimeout](#log-setTimeout)
        * [log](#log)
        * [metrika-yandex-tag](#metrika-yandex-tag-scriptlet)
        * [metrika-yandex-watch](#metrika-yandex-watch-scriptlet)
        * [nowebrtc](#nowebrtc)
        * [prevent-addEventListener](#prevent-addEventListener)
        * [prevent-adfly](#prevent-adfly)
        * [prevent-bab](#prevent-bab)
        * [prevent-eval-if](#prevent-eval-if)
        * [prevent-fab-3.2.0](#prevent-fab-3.2.0-scriptlet)
        * [prevent-popads-net](#prevent-popads-net-scriptlet)
        * [prevent-setInterval](#prevent-setInterval)
        * [prevent-setTimeout](#prevent-setTimeout)
        * [prevent-window-open](#prevent-window-open)
        * [remove-attr](#remove-attr)
        * [remove-cookie](#remove-cookie)
        * [scorecardresearch-beacon](#scorecardresearch-beacon-scriptlet)
        * [set-constant](#set-constant)
        * [set-popads-dummy](#set-popads-dummy-scriptlet)

    * [Scriptlets compatibility table](./wiki/compatibility-table.md#scriptlets)
* [Redirect resources](#redirect-resources)
    * [Syntax](#redirect-syntax)
    * [Available redirect resources](#available-resources)
        * [1x1-transparent.gif](#1x1-transparent)
        * [2x2-transparent.png](#2x2-transparent)
        * [3x2-transparent.png](#3x2-transparent)
        * [32x32-transparent.png](#32x32-transparent)
        * [noopframe](#noopframe)
        * [noopcss](#noopcss)
        * [noopjs](#noopcss)
        * [nooptext](#nooptext)
        * [noopvast-2.0](#noopvast-2-0)
        * [noopvast-3.0](#noopvast-3-0)
        * [noopmp3-0.1s](#noopmp3-01s)
        * [noopmp4-1s](#noopmp4-1s)
        * [google-analytics-ga](#google-analytics-ga-redirect)
        * [google-analytics](#google-analytics-redirect)
        * [googlesyndication-adsbygoogle](#googlesyndication-adsbygoogle-redirect)
        * [googletagmanager-gtm](#googletagmanager-gtm-redirect)
        * [googletagservices-gpt](#googletagservices-gpt-redirect)
        * [metrika-yandex-tag](#metrika-yandex-tag-redirect)
        * [metrika-yandex-watch](#metrika-yandex-watch-redirect)
        * [noeval.js](#noeval.js)
        * [prevent-fab-3.2.0](#prevent-fab-3.2.0-redirect)
        * [prevent-popads-net](#prevent-popads-net-redirect)
        * [scorecardresearch-beacon](#scorecardresearch-beacon-redirect)
        * [set-popads-dummy](#set-popads-dummy-redirect)

    * [Redirect resources compatibility table](./wiki/compatibility-table.md#redirects)
* [How to build](#how-to-build)
* [Browser compatibility](#browser-compatibility)

## <a id="scriptlets"></a> Scriptlets

Scriptlet is a JavaScript function that provides extended capabilities for content blocking. These functions can be used in a declarative manner in AdGuard filtering rules.

### <a id="syntax"></a> Syntax

```
rule = [domains]  "#%#//scriptlet(" scriptletName arguments ")"
```

* `scriptletName` (mandatory) is a name of the scriptlet from AdGuard's scriptlets library
* `arguments` (optional) a list of `String` arguments (no other types of arguments are supported)

> **Remarks**
> * The meanining of the arguments depends on the scriptlet.
> * You can use either single or double quotes for the scriptlet name and arguments.
> * Special characters must be escaped properly:
>     * `"prop[\"nested\"]"` - valid
>     * `"prop['nested']"` - also valid
>     * `"prop["nested"]"` - not valid

#### Example

```
example.org#%#//scriptlet("abort-on-property-read", "alert")
```

This rule applies the `abort-on-property-read` scriptlet on all pages of `example.org` and its subdomains, and passes one orgument to it (`alert`).

## <a id="available-scriptlets"></a> Available scriptlets

This is a list of scriptlets supported by AdGuard. Please note, that in order to achieve cross-blocker compatibility, we also support syntax of uBO and ABP. You can check out the [compatibility table](./wiki/compatibility-table.md).

### &lt;a id&#x3D;&quot;abort-current-inline-script&quot;&gt;&lt;/a&gt; ⚡️ abort-current-inline-script

Aborts an inline script when it attempts to **read** the specified property
AND when the contents of the &#x60;&lt;script&gt;&#x60; element contains the specified
text or matches the regular expression.

Related UBO scriptlet:
https://github.com/gorhill/uBlock/wiki/Resources-Library#abort-current-inline-scriptjs-

Related ABP source:
https://github.com/adblockplus/adblockpluscore/blob/6b2a309054cc23432102b85d13f12559639ef495/lib/content/snippets.js#L928

**Syntax**
&#x60;&#x60;&#x60;
example.org#%#//scriptlet(&quot;abort-current-inline-script&quot;, &lt;property&gt; [, &lt;search&gt;])
&#x60;&#x60;&#x60;

**Parameters**
- &#x60;property&#x60; (required) path to a property (joined with &#x60;.&#x60; if needed). The property must be attached to &#x60;window&#x60;.
- &#x60;search&#x60; (optional) string or regular expression that must match the inline script contents. If not set, abort all inline scripts which are trying to access the specified property.

**Examples**
1. Aborts all inline scripts trying to access &#x60;window.alert&#x60;
    &#x60;&#x60;&#x60;
    example.org#%#//scriptlet(&quot;abort-current-inline-script&quot;, &quot;alert&quot;)
    &#x60;&#x60;&#x60;

2. Aborts inline scripts which are trying to access &#x60;window.alert&#x60; and contain &#x60;Hello, world&#x60;.
    &#x60;&#x60;&#x60;
    example.org#%#//scriptlet(&quot;abort-current-inline-script&quot;, &quot;alert&quot;, &quot;Hello, world&quot;)
    &#x60;&#x60;&#x60;

    For instance, the following script will be aborted
    &#x60;&#x60;&#x60;html
    &lt;script&gt;alert(&quot;Hello, world&quot;);&lt;/script&gt;
    &#x60;&#x60;&#x60;

3. Aborts inline scripts which are trying to access &#x60;window.alert&#x60; and match this regexp: &#x60;/Hello.+world/&#x60;.
    &#x60;&#x60;&#x60;
    example.org#%#//scriptlet(&quot;abort-current-inline-script&quot;, &quot;alert&quot;, &quot;/Hello.+world/&quot;)
    &#x60;&#x60;&#x60;

    For instance, the following scripts will be aborted:
    &#x60;&#x60;&#x60;html
    &lt;script&gt;alert(&quot;Hello, big world&quot;);&lt;/script&gt;
    &#x60;&#x60;&#x60;
    &#x60;&#x60;&#x60;html
    &lt;script&gt;alert(&quot;Hello, little world&quot;);&lt;/script&gt;
    &#x60;&#x60;&#x60;

    This script will not be aborted:
    &#x60;&#x60;&#x60;html
    &lt;script&gt;alert(&quot;Hi, little world&quot;);&lt;/script&gt;
    &#x60;&#x60;&#x60;
[Scriptlet source](/Volumes/dev/scriptlets/src/scriptlets/abort-current-inline-script.js)
* * *

### &lt;a id&#x3D;&quot;abort-on-property-read&quot;&gt;&lt;/a&gt; ⚡️ abort-on-property-read

Aborts a script when it attempts to **read** the specified property.

Related UBO scriptlet:
https://github.com/gorhill/uBlock/wiki/Resources-Library#abort-on-property-readjs-

Related ABP source:
https://github.com/adblockplus/adblockpluscore/blob/6b2a309054cc23432102b85d13f12559639ef495/lib/content/snippets.js#L864

**Syntax**
&#x60;&#x60;&#x60;
example.org#%#//scriptlet(&quot;abort-on-property-read&quot;, &lt;property&gt;)
&#x60;&#x60;&#x60;

**Parameters**
- &#x60;property&#x60; (required) path to a property (joined with &#x60;.&#x60; if needed). The property must be attached to &#x60;window&#x60;.

**Examples**
&#x60;&#x60;&#x60;
! Aborts script when it tries to access &#x60;window.alert&#x60;
example.org#%#//scriptlet(&quot;abort-on-property-read&quot;, &quot;alert&quot;)

! Aborts script when it tries to access &#x60;navigator.language&#x60;
example.org#%#//scriptlet(&quot;abort-on-property-read&quot;, &quot;navigator.language&quot;)
&#x60;&#x60;&#x60;
[Scriptlet source](/Volumes/dev/scriptlets/src/scriptlets/abort-on-property-read.js)
* * *

### &lt;a id&#x3D;&quot;abort-on-property-write&quot;&gt;&lt;/a&gt; ⚡️ abort-on-property-write

Aborts a script when it attempts to **write** the specified property.

Related UBO scriptlet:
https://github.com/gorhill/uBlock/wiki/Resources-Library#abort-on-property-writejs-

Related ABP source:
https://github.com/adblockplus/adblockpluscore/blob/6b2a309054cc23432102b85d13f12559639ef495/lib/content/snippets.js#L896

**Syntax**
&#x60;&#x60;&#x60;
example.org#%#//scriptlet(&quot;abort-on-property-write&quot;, &lt;property&gt;)
&#x60;&#x60;&#x60;

**Parameters**
- &#x60;property&#x60; (required) path to a property (joined with &#x60;.&#x60; if needed). The property must be attached to &#x60;window&#x60;.

**Examples**
&#x60;&#x60;&#x60;
! Aborts all inline scripts trying to access &#x60;window.alert&#x60;
utils.escape(&#x27;&lt;script&gt;&lt;/script&gt;&#x27;)
// &#x3D;&gt; &#x27;&amp;lt;script&amp;gt;&amp;lt;/script&amp;gt;&#x27;
&#x60;&#x60;&#x60;
[Scriptlet source](/Volumes/dev/scriptlets/src/scriptlets/abort-on-property-write.js)
* * *

### &lt;a id&#x3D;&quot;adjust-setInterval&quot;&gt;&lt;/a&gt; ⚡️ adjust-setInterval

Adjusts interval for specified setInterval() callbacks.

Related UBO scriptlet:
https://github.com/gorhill/uBlock/wiki/Resources-Library#nano-setinterval-boosterjs-

**Syntax**
&#x60;&#x60;&#x60;
example.org#%#//scriptlet(&quot;adjust-setInterval&quot;[, match [, interval[, boost]]])
&#x60;&#x60;&#x60;

- &#x60;match&#x60; - optional, string/regular expression, matching in stringified callback function
- &#x60;interval&#x60; - optional, defaults to 1000, decimal integer, matching interval
- &#x60;boost&#x60; - optional, default to 0.05, float, capped at 50 times for up and down, interval multiplier

**Examples**
1. Adjust all setInterval() x20 times where interval equal 1000ms:
    &#x60;&#x60;&#x60;
    example.org#%#//scriptlet(&quot;adjust-setInterval&quot;)
    &#x60;&#x60;&#x60;

2. Adjust all setInterval() x20 times where callback mathed with &#x60;example&#x60; and interval equal 1000ms
    &#x60;&#x60;&#x60;
    example.org#%#//scriptlet(&quot;adjust-setInterval&quot;, &quot;example&quot;)
    &#x60;&#x60;&#x60;

3. Adjust all setInterval() x20 times where callback mathed with &#x60;example&#x60; and interval equal 400ms
    &#x60;&#x60;&#x60;
    example.org#%#//scriptlet(&quot;adjust-setInterval&quot;, &quot;example&quot;, &quot;400&quot;)
    &#x60;&#x60;&#x60;

4. Slow down setInterval() x2 times where callback matched with &#x60;example&#x60; and interval equal 400ms
    &#x60;&#x60;&#x60;
    example.org#%#//scriptlet(&quot;adjust-setInterval&quot;, &quot;example&quot;, &quot;400&quot;, &quot;2&quot;)
    &#x60;&#x60;&#x60;
[Scriptlet source](/Volumes/dev/scriptlets/src/scriptlets/adjust-setInterval.js)
* * *

### &lt;a id&#x3D;&quot;adjust-setTimeout&quot;&gt;&lt;/a&gt; ⚡️ adjust-setTimeout

Adjusts timeout for specified setTimout() callbacks.

Related UBO scriptlet:
https://github.com/gorhill/uBlock/wiki/Resources-Library#nano-settimeout-boosterjs-

**Syntax**
&#x60;&#x60;&#x60;
example.org#%#//scriptlet(&quot;adjust-setTimeout&quot;[, match [, timeout[, boost]]])
&#x60;&#x60;&#x60;

- &#x60;match&#x60; - optional, string/regular expression, matching in stringified callback function
- &#x60;timeout&#x60; - optional, defaults to 1000, decimal integer, matching interval
- &#x60;boost&#x60; - optional, default to 0.05, float, capped at 50 times for up and down, interval multiplier

**Examples**
1. Adjust all setTimeout() x20 times where interval equal 1000ms:
    &#x60;&#x60;&#x60;
    example.org#%#//scriptlet(&quot;adjust-setTimeout&quot;)
    &#x60;&#x60;&#x60;

2. Adjust all setTimeout() x20 times where callback mathed with &#x60;example&#x60; and interval equal 1000ms
    &#x60;&#x60;&#x60;
    example.org#%#//scriptlet(&quot;adjust-setTimeout&quot;, &quot;example&quot;)
    &#x60;&#x60;&#x60;

3. Adjust all setTimeout() x20 times where callback mathed with &#x60;example&#x60; and interval equal 400ms
    &#x60;&#x60;&#x60;
    example.org#%#//scriptlet(&quot;adjust-setTimeout&quot;, &quot;example&quot;, &quot;400&quot;)
    &#x60;&#x60;&#x60;

4. Slow down setTimeout() x2 times where callback matched with &#x60;example&#x60; and interval equal 400ms
    &#x60;&#x60;&#x60;
    example.org#%#//scriptlet(&quot;adjust-setTimeout&quot;, &quot;example&quot;, &quot;400&quot;, &quot;2&quot;)
    &#x60;&#x60;&#x60;
[Scriptlet source](/Volumes/dev/scriptlets/src/scriptlets/adjust-setTimeout.js)
* * *

### &lt;a id&#x3D;&quot;debug-current-inline-script&quot;&gt;&lt;/a&gt; ⚡️ debug-current-inline-script

This scriptlet is basically the same as [abort-current-inline-script](#abort-current-inline-script), but instead of aborting it starts the debugger.

**It is not supposed to be used in production filter lists!**

**Syntax**
&#x60;&#x60;&#x60;
! Aborts script when it tries to access &#x60;window.alert&#x60;
example.org#%#//scriptlet(&quot;debug-current-inline-script&quot;, &quot;alert&quot;)
&#x60;&#x60;&#x60;
[Scriptlet source](/Volumes/dev/scriptlets/src/scriptlets/debug-current-inline-script.js)
* * *

### &lt;a id&#x3D;&quot;debug-on-property-read&quot;&gt;&lt;/a&gt; ⚡️ debug-on-property-read

This scriptlet is basically the same as [abort-on-property-read](#abort-on-property-read), but instead of aborting it starts the debugger.

**It is not supposed to be used in production filter lists!**

**Syntax**
&#x60;&#x60;&#x60;
! Aborts script when it tries to access &#x60;window.alert&#x60;
example.org#%#//scriptlet(&quot;debug-on-property-read&quot;, &quot;alert&quot;)
&#x60;&#x60;&#x60;
[Scriptlet source](/Volumes/dev/scriptlets/src/scriptlets/debug-on-property-read.js)
* * *

### &lt;a id&#x3D;&quot;debug-on-property-write&quot;&gt;&lt;/a&gt; ⚡️ debug-on-property-write

This scriptlet is basically the same as [abort-on-property-write](#abort-on-property-write), but instead of aborting it starts the debugger.

**It is not supposed to be used in production filter lists!**

**Syntax**
&#x60;&#x60;&#x60;
! Aborts script when it tries to write in property &#x60;window.test&#x60;
example.org#%#//scriptlet(&quot;debug-on-property-write&quot;, &quot;test&quot;)
&#x60;&#x60;&#x60;
[Scriptlet source](/Volumes/dev/scriptlets/src/scriptlets/debug-on-property-write.js)
* * *

### &lt;a id&#x3D;&quot;dir-string&quot;&gt;&lt;/a&gt; ⚡️ dir-string

Wraps the &#x60;console.dir&#x60; API to call the &#x60;toString&#x60; method of the argument.
There are several adblock circumvention systems that detect browser devtools and hide themselves. Therefore, if we force them to think that devtools are open (using this scrciptlet), it will automatically disable the adblock circumvention script.

Related ABP source:
https://github.com/adblockplus/adblockpluscore/blob/6b2a309054cc23432102b85d13f12559639ef495/lib/content/snippets.js#L766

**Syntax**
&#x60;&#x60;&#x60;
example.org#%#//scriptlet(&quot;dir-string&quot;[, times])
&#x60;&#x60;&#x60;
- &#x60;times&#x60; - optional, the number of times to call the &#x60;toString&#x60; method of the argument to &#x60;console.dir&#x60;

**Example**
&#x60;&#x60;&#x60;
! Run 2 times
example.org#%#//scriptlet(&quot;dir-string&quot;, &quot;2&quot;)
&#x60;&#x60;&#x60;
[Scriptlet source](/Volumes/dev/scriptlets/src/scriptlets/dir-string.js)
* * *

### &lt;a id&#x3D;&quot;disable-newtab-links&quot;&gt;&lt;/a&gt; ⚡️ disable-newtab-links

Prevents opening new tabs and windows if there is &#x60;target&#x60; attribute in element.

Related UBO scriptlet:
https://github.com/gorhill/uBlock/wiki/Resources-Library#disable-newtab-linksjs-

**Syntax**
&#x60;&#x60;&#x60;
example.org#%#//scriptlet(&quot;disable-newtab-links&quot;)
&#x60;&#x60;&#x60;
[Scriptlet source](/Volumes/dev/scriptlets/src/scriptlets/disable-newtab-links.js)
* * *

### &lt;a id&#x3D;&quot;google-analytics-ga-scriptlet&quot;&gt;&lt;/a&gt; ⚡️ google-analytics-ga

Mocks old Google Analytics API.

It is mostly used for &#x60;$redirect&#x60; rules.
See [redirect description](#google-analytics-redirect).\

Related UBO scriptlet:
https://github.com/gorhill/uBlock/blob/a94df7f3b27080ae2dcb3b914ace39c0c294d2f6/src/web_accessible_resources/google-analytics_ga.js

**Syntax**
&#x60;&#x60;&#x60;
example.org#%#//scriptlet(&quot;google-analytics-ga&quot;)
&#x60;&#x60;&#x60;
[Scriptlet source](/Volumes/dev/scriptlets/src/scriptlets/google-analytics-ga.js)
* * *

### &lt;a id&#x3D;&quot;google-analytics-scriptlet&quot;&gt;&lt;/a&gt; ⚡️ google-analytics

Mocks Google Analytics API.

It is mostly used for &#x60;$redirect&#x60; rules.
See [redirect description](#google-analytics-redirect).\

Related UBO scriptlet:
https://github.com/gorhill/uBlock/blob/a94df7f3b27080ae2dcb3b914ace39c0c294d2f6/src/web_accessible_resources/google-analytics_analytics.js

**Syntax**
&#x60;&#x60;&#x60;
example.org#%#//scriptlet(&quot;google-analytics&quot;)
&#x60;&#x60;&#x60;
[Scriptlet source](/Volumes/dev/scriptlets/src/scriptlets/google-analytics.js)
* * *

### &lt;a id&#x3D;&quot;googlesyndication-adsbygoogle-scriptlet&quot;&gt;&lt;/a&gt; ⚡️ googlesyndication-adsbygoogle

Mocks Google AdSense API.

It is mostly used for &#x60;$redirect&#x60; rules.
See [redirect description](#googlesyndication-adsbygoogle-redirect).

Related UBO scriptlet:
https://github.com/gorhill/uBlock/blob/a94df7f3b27080ae2dcb3b914ace39c0c294d2f6/src/web_accessible_resources/googlesyndication_adsbygoogle.js

**Syntax**
&#x60;&#x60;&#x60;
example.org#%#//scriptlet(&quot;googlesyndication-adsbygoogle&quot;)
&#x60;&#x60;&#x60;
[Scriptlet source](/Volumes/dev/scriptlets/src/scriptlets/googlesyndication-adsbygoogle.js)
* * *

### &lt;a id&#x3D;&quot;googletagmanager-gtm-scriptlet&quot;&gt;&lt;/a&gt; ⚡️ googletagmanager-gtm

Mocks Google Tag Manager API.

It is mostly used for &#x60;$redirect&#x60; rules.
See [redirect description](#googletagmanager-gtm-redirect).

Related UBO scriptlet:
https://github.com/gorhill/uBlock/blob/a94df7f3b27080ae2dcb3b914ace39c0c294d2f6/src/web_accessible_resources/googletagmanager_gtm.js

**Syntax**
&#x60;&#x60;&#x60;
example.org#%#//scriptlet(&quot;googletagmanager-gtm&quot;)
&#x60;&#x60;&#x60;
[Scriptlet source](/Volumes/dev/scriptlets/src/scriptlets/googletagmanager-gtm.js)
* * *

### &lt;a id&#x3D;&quot;googletagservices-gpt-scriptlet&quot;&gt;&lt;/a&gt; ⚡️ googletagservices-gpt

Mocks Google Publisher Tag API

It is mostly used for &#x60;$redirect&#x60; rules.
See [redirect description](#googletagmanager-gpt-redirect).

Related UBO scriptlet:
https://github.com/gorhill/uBlock/blob/a94df7f3b27080ae2dcb3b914ace39c0c294d2f6/src/web_accessible_resources/googletagservices_gpt.js

**Syntax**
&#x60;&#x60;&#x60;
example.org#%#//scriptlet(&quot;googletagservices-gpt&quot;)
&#x60;&#x60;&#x60;
[Scriptlet source](/Volumes/dev/scriptlets/src/scriptlets/googletagservices-gpt.js)
* * *

### &lt;a id&#x3D;&quot;json-prune&quot;&gt;&lt;/a&gt; ⚡️ json-prune

Removes specified properties from the result of calling JSON.parse and returns the caller

**Syntax**
&#x60;&#x60;&#x60;
example.org#%#//scriptlet(&quot;json-prune&quot;[, propsToRemove [, obligatoryProps]])
&#x60;&#x60;&#x60;

- &#x60;propsToRemove&#x60; - string of space-separated properties to remove
- &#x60;obligatoryProps&#x60; - optional, string of space-separated properties which must be all present for the pruning to occur

**Examples**
1. Removes property &#x60;example&#x60; from the results of JSON.parse call
    &#x60;&#x60;&#x60;
    example.org#%#//scriptlet(&quot;json-prune&quot;, &quot;example&quot;)
    &#x60;&#x60;&#x60;

    For instance, the following call will return &#x60;{ one: 1}&#x60;

    &#x60;&#x60;&#x60;html
    JSON.parse(&#x27;{&quot;one&quot;:1,&quot;example&quot;:true}&#x27;)
    &#x60;&#x60;&#x60;

2. If there are no specified properties in the result of JSON.parse call, pruning will NOT occur
    &#x60;&#x60;&#x60;
    example.org#%#//scriptlet(&quot;json-prune&quot;, &quot;one&quot;, &quot;obligatoryProp&quot;)
    &#x60;&#x60;&#x60;

    For instance, the following call will return &#x60;{ one: 1, two: 2}&#x60;

    &#x60;&#x60;&#x60;html
    JSON.parse(&#x27;{&quot;one&quot;:1,&quot;two&quot;:2}&#x27;)
    &#x60;&#x60;&#x60;

3. A property in a list of properties can be a chain of properties

    &#x60;&#x60;&#x60;
    example.org#%#//scriptlet(&quot;json-prune&quot;, &quot;a.b&quot;, &quot;adpath.url.first&quot;)
    &#x60;&#x60;&#x60;

4. Call with no arguments will log the current hostname and json payload at the console
    &#x60;&#x60;&#x60;
    example.org#%#//scriptlet(&quot;json-prune&quot;)
    &#x60;&#x60;&#x60;
[Scriptlet source](/Volumes/dev/scriptlets/src/scriptlets/json-prune.js)
* * *

### &lt;a id&#x3D;&quot;log-addEventListener&quot;&gt;&lt;/a&gt; ⚡️ log-addEventListener

Logs all addEventListener calls to the console

Related UBO scriptlet:
https://github.com/gorhill/uBlock/wiki/Resources-Library#addeventlistener-loggerjs-

**Syntax**
&#x60;&#x60;&#x60;
example.org#%#//scriptlet(&quot;log-addEventListener&quot;)
&#x60;&#x60;&#x60;
[Scriptlet source](/Volumes/dev/scriptlets/src/scriptlets/log-addEventListener.js)
* * *

### &lt;a id&#x3D;&quot;log-eval&quot;&gt;&lt;/a&gt; ⚡️ log-eval

Logs all &#x60;eval()&#x60; or &#x60;new Function()&#x60; calls to the console

**Syntax**
&#x60;&#x60;&#x60;
example.org#%#//scriptlet(&quot;log-eval&quot;)
&#x60;&#x60;&#x60;
[Scriptlet source](/Volumes/dev/scriptlets/src/scriptlets/log-eval.js)
* * *

### &lt;a id&#x3D;&quot;log-setInterval&quot;&gt;&lt;/a&gt; ⚡️ log-setInterval

Logs all setInterval calls to the console

Related UBO scriptlet:
https://github.com/gorhill/uBlock/wiki/Resources-Library#setinterval-loggerjs-

**Syntax**
&#x60;&#x60;&#x60;
example.org#%#//scriptlet(&quot;log-setInterval&quot;)
&#x60;&#x60;&#x60;
[Scriptlet source](/Volumes/dev/scriptlets/src/scriptlets/log-setInterval.js)
* * *

### &lt;a id&#x3D;&quot;log-setTimeout&quot;&gt;&lt;/a&gt; ⚡️ log-setTimeout

Logs all setTimeout call to the console.

Related UBO scriptlet:
https://github.com/gorhill/uBlock/wiki/Resources-Library#settimeout-loggerjs-

**Syntax**
&#x60;&#x60;&#x60;
example.org#%#//scriptlet(&quot;log-setTimeout&quot;)
&#x60;&#x60;&#x60;
[Scriptlet source](/Volumes/dev/scriptlets/src/scriptlets/log-setTimeout.js)
* * *

### &lt;a id&#x3D;&quot;log&quot;&gt;&lt;/a&gt; ⚡️ log

A simple scriptlet which only purpose is to print arguments to console.
This scriptlet can be helpful for debugging and troubleshooting other scriptlets.
**Example**
&#x60;&#x60;&#x60;
example.org#%#//scriptlet(&quot;log&quot;, &quot;arg1&quot;, &quot;arg2&quot;)
&#x60;&#x60;&#x60;
[Scriptlet source](/Volumes/dev/scriptlets/src/scriptlets/log.js)
* * *

### &lt;a id&#x3D;&quot;metrika-yandex-tag-scriptlet&quot;&gt;&lt;/a&gt; ⚡️ metrika-yandex-tag

Mocks Yandex Metrika API
https://yandex.ru/support/metrica/objects/method-reference.html

It is mostly used for &#x60;$redirect&#x60; rules.
See [redirect description](#scorecardresearch-beacon-redirect).

**Syntax**
&#x60;&#x60;&#x60;
example.org#%#//scriptlet(&quot;metrika-yandex-tag&quot;)
&#x60;&#x60;&#x60;
[Scriptlet source](/Volumes/dev/scriptlets/src/scriptlets/metrika-yandex-tag.js)
* * *

### &lt;a id&#x3D;&quot;metrika-yandex-watch-scriptlet&quot;&gt;&lt;/a&gt; ⚡️ metrika-yandex-watch

Mocks the old Yandex Metrika API.
https://yandex.ru/support/metrica/objects/_method-reference.html

It is mostly used for &#x60;$redirect&#x60; rules.
See [redirect description](#scorecardresearch-beacon-redirect).

**Syntax**
&#x60;&#x60;&#x60;
example.org#%#//scriptlet(&quot;metrika-yandex-watch&quot;)
&#x60;&#x60;&#x60;
[Scriptlet source](/Volumes/dev/scriptlets/src/scriptlets/metrika-yandex-watch.js)
* * *

### &lt;a id&#x3D;&quot;nowebrtc&quot;&gt;&lt;/a&gt; ⚡️ nowebrtc

Disables WebRTC by overriding &#x60;RTCPeerConnection&#x60;. The overriden function will log every attempt to create a new connection.

Related UBO scriptlet:
https://github.com/gorhill/uBlock/wiki/Resources-Library#nowebrtcjs-

**Syntax**
&#x60;&#x60;&#x60;
example.org#%#//scriptlet(&quot;nowebrtc&quot;)
&#x60;&#x60;&#x60;
[Scriptlet source](/Volumes/dev/scriptlets/src/scriptlets/nowebrtc.js)
* * *

### &lt;a id&#x3D;&quot;prevent-addEventListener&quot;&gt;&lt;/a&gt; ⚡️ prevent-addEventListener

Prevents adding event listeners for the specified events and callbacks.

Related UBO scriptlet:
https://github.com/gorhill/uBlock/wiki/Resources-Library#addeventlistener-defuserjs-

**Syntax**
&#x60;&#x60;&#x60;
example.org#%#//scriptlet(&quot;prevent-addEventListener&quot;[, eventSearch[, functionSearch]])
&#x60;&#x60;&#x60;

**Parameters**
- &#x60;eventSearch&#x60; (optional) String or regex matching the event name. If not specified, the scriptlets prevents all event listeners.
- &#x60;functionSearch&#x60; (optional) String or regex matching the event listener function body. If not set, the scriptlet prevents all event listeners with event name matching &#x60;eventSearch&#x60;.

**Examples**
1. Prevent all &#x60;click&#x60; listeners:
&#x60;&#x60;&#x60;
    example.org#%#//scriptlet(&quot;prevent-addEventListener&quot;, &quot;click&quot;)
&#x60;&#x60;&#x60;

2. Prevent &#x27;click&#x27; listeners with the callback body containing &#x60;searchString&#x60;.
&#x60;&#x60;&#x60;
    example.org#%#//scriptlet(&quot;prevent-addEventListener&quot;, &quot;click&quot;, &quot;searchString&quot;)
&#x60;&#x60;&#x60;

    For instance, this listener will not be called:
&#x60;&#x60;&#x60;javascript
    el.addEventListener(&#x27;click&#x27;, () &#x3D;&gt; {
        window.test &#x3D; &#x27;searchString&#x27;;
    });
&#x60;&#x60;&#x60;
[Scriptlet source](/Volumes/dev/scriptlets/src/scriptlets/prevent-addEventListener.js)
* * *

### &lt;a id&#x3D;&quot;prevent-adfly&quot;&gt;&lt;/a&gt; ⚡️ prevent-adfly

Prevents anti-adblock scripts on adfly short links.

Related UBO scriptlet:
https://github.com/gorhill/uBlock/wiki/Resources-Library#adfly-defuserjs-

**Syntax**
&#x60;&#x60;&#x60;
example.org#%#//scriptlet(&quot;prevent-adfly&quot;)
&#x60;&#x60;&#x60;
[Scriptlet source](/Volumes/dev/scriptlets/src/scriptlets/prevent-adfly.js)
* * *

### &lt;a id&#x3D;&quot;prevent-bab&quot;&gt;&lt;/a&gt; ⚡️ prevent-bab

Prevents BlockAdblock script from detecting an ad blocker.

Related UBO scriptlet:
https://github.com/gorhill/uBlock/wiki/Resources-Library#bab-defuserjs-

**Syntax**
&#x60;&#x60;&#x60;
example.org#%#//scriptlet(&quot;prevent-bab&quot;)
&#x60;&#x60;&#x60;
[Scriptlet source](/Volumes/dev/scriptlets/src/scriptlets/prevent-bab.js)
* * *

### &lt;a id&#x3D;&quot;prevent-eval-if&quot;&gt;&lt;/a&gt; ⚡️ prevent-eval-if

Prevents page to use eval matching payload

Related UBO scriptlet:
https://github.com/gorhill/uBlock/wiki/Resources-Library#noeval-ifjs-

**Parameters**
- &#x60;search&#x60; string or regexp matching stringified eval payload

**Examples**
&#x60;&#x60;&#x60;
!
&#x60;&#x60;&#x60;
[Scriptlet source](/Volumes/dev/scriptlets/src/scriptlets/prevent-eval-if.js)
* * *

### &lt;a id&#x3D;&quot;prevent-fab-3.2.0-scriptlet&quot;&gt;&lt;/a&gt; ⚡️ prevent-fab-3.2.0

Prevents execution of the FAB script v3.2.0

Related UBO scriptlet:
https://github.com/gorhill/uBlock/wiki/Resources-Library#fuckadblockjs-320-

**Syntax**
&#x60;&#x60;&#x60;
example.org#%#//scriptlet(&quot;prevent-fab-3.2.0&quot;)
&#x60;&#x60;&#x60;
[Scriptlet source](/Volumes/dev/scriptlets/src/scriptlets/prevent-fab-3.2.0.js)
* * *

### &lt;a id&#x3D;&quot;prevent-popads-net-scriptlet&quot;&gt;&lt;/a&gt; ⚡️ prevent-popads-net

Aborts on property write (PopAds, popns), throws reference error with random id

Related UBO scriptlet:
https://github.com/gorhill/uBlock/wiki/Resources-Library#popadsnetjs-

**Syntax**
&#x60;&#x60;&#x60;
example.org#%#//scriptlet(&quot;prevent-popads-net&quot;)
&#x60;&#x60;&#x60;
[Scriptlet source](/Volumes/dev/scriptlets/src/scriptlets/prevent-popads-net.js)
* * *

### &lt;a id&#x3D;&quot;prevent-setInterval&quot;&gt;&lt;/a&gt; ⚡️ prevent-setInterval

Prevents a &#x60;setInterval&#x60; call if the text of the callback is matching the specified search string/regexp and (optionally) have the specified interval.

Related UBO scriptlet:
https://github.com/gorhill/uBlock/wiki/Resources-Library#setinterval-defuserjs-

**Syntax**
&#x60;&#x60;&#x60;
example.org#%#//scriptlet(&quot;prevent-setInterval&quot;[, &lt;search&gt;[, &lt;interval&gt;]])
&#x60;&#x60;&#x60;

**Parameters**
- &#x60;search&#x60; (optional) string or regular expression that must match the stringified callback . If not set, prevents all &#x60;setInterval&#x60; calls.
- &#x60;interval&#x60; (optional) must be an integer. If set, it matches the interval passed to the &#x60;setInterval&#x60; call.

**Example**

1. Prevents &#x60;setInterval&#x60; calls if the callback contains &#x60;value&#x60; and the interval is set to &#x60;300&#x60;.
    &#x60;&#x60;&#x60;
    example.org#%#//scriptlet(&quot;prevent-setInterval&quot;, &quot;value&quot;, &quot;300&quot;)
    &#x60;&#x60;&#x60;

    For instance, the followiing call will be prevented:
    &#x60;&#x60;&#x60;javascript
    setInterval(function () {
        window.test &#x3D; &quot;value&quot;;
    }, 300);
    &#x60;&#x60;&#x60;

2. Prevents &#x60;setInterval&#x60; calls if the callback matches &#x60;/\.test/&#x60; regardless of the interval.
    &#x60;&#x60;&#x60;
    example.org#%#//scriptlet(&quot;prevent-setInterval&quot;, &quot;/\.test/&quot;)
    &#x60;&#x60;&#x60;

    For instance, the followiing call will be prevented:
    &#x60;&#x60;&#x60;javascript
    setInterval(function () {
        window.test &#x3D; &quot;value&quot;;
    }, 100);
    &#x60;&#x60;&#x60;
[Scriptlet source](/Volumes/dev/scriptlets/src/scriptlets/prevent-setInterval.js)
* * *

### &lt;a id&#x3D;&quot;prevent-setTimeout&quot;&gt;&lt;/a&gt; ⚡️ prevent-setTimeout

Prevents a &#x60;setTimeout&#x60; call if the text of the callback is matching the specified search string/regexp and (optionally) have the specified delay.

Related UBO scriptlet:
https://github.com/gorhill/uBlock/wiki/Resources-Library#settimeout-defuserjs-

**Syntax**
&#x60;&#x60;&#x60;
example.org#%#//scriptlet(&quot;prevent-setTimeout&quot;[, &lt;search&gt;[, &lt;delay&gt;]])
&#x60;&#x60;&#x60;

**Parameters**
- &#x60;search&#x60; (optional) string or regular expression that must match the stringified callback . If not set, prevents all &#x60;setTimeout&#x60; calls.
- &#x60;delay&#x60; (optional) must be an integer. If set, it matches the delay passed to the &#x60;setTimeout&#x60; call.

**Examples**

1. Prevents &#x60;setTimeout&#x60; calls if the callback contains &#x60;value&#x60; and the delay is set to &#x60;300&#x60;.
    &#x60;&#x60;&#x60;
    example.org#%#//scriptlet(&quot;prevent-setTimeout&quot;, &quot;value&quot;, &quot;300&quot;)
    &#x60;&#x60;&#x60;

    For instance, the followiing call will be prevented:
    &#x60;&#x60;&#x60;javascript
    setTimeout(function () {
        window.test &#x3D; &quot;value&quot;;
    }, 300);
    &#x60;&#x60;&#x60;

2. Prevents &#x60;setTimeout&#x60; calls if the callback matches &#x60;/\.test/&#x60; regardless of the delay.
    &#x60;&#x60;&#x60;bash
    example.org#%#//scriptlet(&quot;prevent-setTimeout&quot;, &quot;/\.test/&quot;)
    &#x60;&#x60;&#x60;

    For instance, the followiing call will be prevented:
    &#x60;&#x60;&#x60;javascript
    setTimeout(function () {
        window.test &#x3D; &quot;value&quot;;
    }, 100);
    &#x60;&#x60;&#x60;
[Scriptlet source](/Volumes/dev/scriptlets/src/scriptlets/prevent-setTimeout.js)
* * *

### &lt;a id&#x3D;&quot;prevent-window-open&quot;&gt;&lt;/a&gt; ⚡️ prevent-window-open

Prevents &#x60;window.open&#x60; calls when URL either matches or not matches the specified string/regexp. Using it without parameters prevents all &#x60;window.open&#x60; calls.

Related UBO scriptlet:
https://github.com/gorhill/uBlock/wiki/Resources-Library#windowopen-defuserjs-

**Syntax**
&#x60;&#x60;&#x60;
example.org#%#//scriptlet(&quot;prevent-window-open&quot;[, &lt;match&gt;[, &lt;search&gt;]])
&#x60;&#x60;&#x60;

**Parameters**
- &#x60;match&#x60; (optional) defaults to &quot;matching&quot;, any positive number for &quot;matching&quot;, 0 or any string for &quot;not matching&quot;,
- &#x60;search&#x60; (optional) string or regexp for matching the URL passed to &#x60;window.open&#x60; call.

**Example**

1. Prevent all &#x60;window.open&#x60; calls:
&#x60;&#x60;&#x60;
    example.org#%#//scriptlet(&quot;prevent-window-open&quot;)
&#x60;&#x60;&#x60;

2. Prevent &#x60;window.open&#x60; for all URLs containing &#x60;example&#x60;:
&#x60;&#x60;&#x60;
    example.org#%#//scriptlet(&quot;prevent-window-open&quot;, &quot;1&quot;, &quot;example&quot;)
&#x60;&#x60;&#x60;

3. Prevent &#x60;window.open&#x60; for all URLs matching RegExp &#x60;/example\./&#x60;:
&#x60;&#x60;&#x60;
    example.org#%#//scriptlet(&quot;prevent-window-open&quot;, &quot;1&quot;, &quot;/example\./&quot;)
&#x60;&#x60;&#x60;

4. Prevent &#x60;window.open&#x60; for all URLs **NOT** containing &#x60;example&#x60;:
&#x60;&#x60;&#x60;
    example.org#%#//scriptlet(&quot;prevent-window-open&quot;, &quot;0&quot;, &quot;example&quot;)
&#x60;&#x60;&#x60;
[Scriptlet source](/Volumes/dev/scriptlets/src/scriptlets/prevent-window-open.js)
* * *

### &lt;a id&#x3D;&quot;remove-attr&quot;&gt;&lt;/a&gt; ⚡️ remove-attr

Removes attributes from DOM nodes. Will run only once after page load.

Related UBO scriptlet:
https://github.com/gorhill/uBlock/wiki/Resources-Library#remove-attrjs-

**Syntax**
&#x60;&#x60;&#x60;
example.org#%#//scriptlet(&quot;remove-attr&quot;, attrs[, selector])
&#x60;&#x60;&#x60;

- &#x60;attrs&#x60; - required, attribute or list of attributes joined by |
- &#x60;selector&#x60; - optional, CSS selector, specifies nodes from which attributes will be removed

**Examples**
1.  Removes by attribute
    &#x60;&#x60;&#x60;
    example.org#%#//scriptlet(&quot;remove-attr&quot;, &quot;example|test&quot;)
    &#x60;&#x60;&#x60;

    &#x60;&#x60;&#x60;html
    &lt;!-- before  --&gt;
    &lt;div example&#x3D;&quot;true&quot; test&#x3D;&quot;true&quot;&gt;Some text&lt;/div&gt;

    &lt;!-- after --&gt;
    &lt;div&gt;Some text&lt;/div&gt;
    &#x60;&#x60;&#x60;

2. Removes with specified selector
    &#x60;&#x60;&#x60;
    example.org#%#//scriptlet(&quot;remove-attr&quot;, &quot;example&quot;, &quot;.inner&quot;)
    &#x60;&#x60;&#x60;

    &#x60;&#x60;&#x60;html
    &lt;!-- before --&gt;
    &lt;div class&#x3D;&quot;wrapper&quot; example&#x3D;&quot;true&quot;&gt;
        &lt;div class&#x3D;&quot;inner&quot; example&#x3D;&quot;true&quot;&gt;Some text&lt;/div&gt;
    &lt;/div&gt;

    &lt;!-- after --&gt;
    &lt;div class&#x3D;&quot;wrapper&quot; example&#x3D;&quot;true&quot;&gt;
        &lt;div class&#x3D;&quot;inner&quot;&gt;Some text&lt;/div&gt;
    &lt;/div&gt;
    &#x60;&#x60;&#x60;
[Scriptlet source](/Volumes/dev/scriptlets/src/scriptlets/remove-attr.js)
* * *

### &lt;a id&#x3D;&quot;remove-cookie&quot;&gt;&lt;/a&gt; ⚡️ remove-cookie

Removes current page cookies by passed string matching with name. For current domain and subdomains. Runs on load and before unload.

Related UBO scriptlet:
https://github.com/gorhill/uBlock/wiki/Resources-Library#cookie-removerjs-

**Syntax**
&#x60;&#x60;&#x60;
example.org#%#//scriptlet(&quot;remove-cookie&quot;[, match])
&#x60;&#x60;&#x60;

**Parameters**
- &#x60;match&#x60; (optional) String or regex matching the cookie name. If not specified all accessible cookies will be removed.

**Examples**
1. Removes all cookies:
&#x60;&#x60;&#x60;
    example.org#%#//scriptlet(&quot;remove-cookie&quot;)
&#x60;&#x60;&#x60;

2. Removes cookies which name contains &#x60;example&#x60; string.
&#x60;&#x60;&#x60;
    example.org#%#//scriptlet(&quot;remove-cookie&quot;, &quot;example&quot;)
&#x60;&#x60;&#x60;

    For instance this cookie will be removed
    &#x60;&#x60;&#x60;javascript
    document.cookie &#x3D; &#x27;__example&#x3D;randomValue&#x27;;
    &#x60;&#x60;&#x60;
[Scriptlet source](/Volumes/dev/scriptlets/src/scriptlets/remove-cookie.js)
* * *

### &lt;a id&#x3D;&quot;scorecardresearch-beacon-scriptlet&quot;&gt;&lt;/a&gt; ⚡️ scorecardresearch-beacon

Mocks Scorecard Research API.

It is mostly used for &#x60;$redirect&#x60; rules.
See [redirect description](#scorecardresearch-beacon-redirect).

Related UBO scriptlet:
https://github.com/gorhill/uBlock/blob/a94df7f3b27080ae2dcb3b914ace39c0c294d2f6/src/web_accessible_resources/scorecardresearch_beacon.js

**Syntax**
&#x60;&#x60;&#x60;
example.org#%#//scriptlet(&quot;scorecardresearch-beacon&quot;)
&#x60;&#x60;&#x60;
[Scriptlet source](/Volumes/dev/scriptlets/src/scriptlets/scorecardresearch-beacon.js)
* * *

### &lt;a id&#x3D;&quot;set-constant&quot;&gt;&lt;/a&gt; ⚡️ set-constant

Creates a constant property and assigns it one of the values from the predefined list.

&gt; Actually, it&#x27;s not a constant. Please note, that it can be rewritten with a value of a different type.

Related UBO scriptlet:
https://github.com/gorhill/uBlock/wiki/Resources-Library#set-constantjs-

**Syntax**
&#x60;&#x60;&#x60;
example.org#%#//scriptlet(&quot;set-constant&quot;, &lt;property&gt;, &lt;value&gt;)
&#x60;&#x60;&#x60;

**Parameters**
- &#x60;property&#x60; (required) path to a property (joined with &#x60;.&#x60; if needed). The property must be attached to &#x60;window&#x60;.
- &#x60;value&#x60; (required). Possible values:
    - positive decimal integer &#x60;&lt;&#x3D; 32767&#x60;
    - one of the predefined constants:
        - &#x60;undefined&#x60;
        - &#x60;false&#x60;
        - &#x60;true&#x60;
        - &#x60;null&#x60;
        - &#x60;noopFunc&#x60; - function with empty body
        - &#x60;trueFunc&#x60; - function returning true
        - &#x60;falseFunc&#x60; - function returning false
        - &#x60;&#x27;&#x27;&#x60; - empty string

**Examples**
&#x60;&#x60;&#x60;
! window.firstConst &#x3D;&#x3D;&#x3D; false // this comparision will return true
example.org#%#//scriptlet(&quot;set-constant&quot;, &quot;firstConst&quot;, &quot;false&quot;)

! window.secondConst() &#x3D;&#x3D;&#x3D; true // call to the secondConst will return true
example.org#%#//scriptlet(&quot;set-constant&quot;, &quot;secondConst&quot;, &quot;trueFunc&quot;)
&#x60;&#x60;&#x60;
[Scriptlet source](/Volumes/dev/scriptlets/src/scriptlets/set-constant.js)
* * *

### &lt;a id&#x3D;&quot;set-popads-dummy-scriptlet&quot;&gt;&lt;/a&gt; ⚡️ set-popads-dummy

Sets static properties PopAds and popns.

Related UBO scriptlet:
https://github.com/gorhill/uBlock/wiki/Resources-Library#popads-dummyjs-

**Syntax**
&#x60;&#x60;&#x60;
example.org#%#//scriptlet(&quot;set-popads-dummy&quot;)
&#x60;&#x60;&#x60;
[Scriptlet source](/Volumes/dev/scriptlets/src/scriptlets/set-popads-dummy.js)
* * *


## <a id="redirect-resources"></a> Redirect resources

AdGuard is able to redirect web requests to a local "resource".

### <a id="redirect-syntax"></a> Syntax

AdGuard uses the same filtering syntax as [uBlock Origin](https://github.com/gorhill/uBlock/wiki/Static-filter-syntax#redirect). Also, it is compatible with ABP `$rewrite` modifier.

`$redirect` is a modifier for the [basic filtering rules](https://kb.adguard.com/en/general/how-to-create-your-own-ad-filters#basic-rules-syntax) so rules with this modifier support all other basic modifiers like `$domain`, `$third-party`, `$script`, etc.

The value of the `$redirect` modifier must be the name of the resource, that will be used for redirection. See the list of resources [below](#available-resources).

**Examples**
* `||example.org/script.js$script,redirect=noopjs` -- redirects all requests to `script.js` to the resource named `noopjs`.
* `||example.org/test.mp4$media,redirect=noopmp4-1s` -- redirects all requests to `test.mp4` to the resource named `noopmp4-1s`.

> `$redirect` rules priority is higher than the regular basic blocking rules' priority. This means that if there's a basic blocking rule (even with `$important` modifier), `$redirect` rule will prevail over it. If there's a whitelist (`@@`) rule matching the same URL, it will disable redirecting as well (unless the `$redirect` rule is also marked as `$important`).

> uBlock Origin specifies additional resource name `none` that can disable other redirect rules. AdGuard does not support it, use `$badfilter` to disable specific rules.

## <a id="available-resources"></a> Available redirect resources

### <a id="1x1-transparent"></a> ⚡️ 1x1-transparent.gif

**Example**
```
||example.org^$image,redirect=1x1-transparent.gif
```
[Redirect source](./src/redirects/static-redirects.yml)
* * *

### <a id="2x2-transparent"></a> ⚡️ 2x2-transparent.png

**Example**
```
||example.org^$image,redirect=2x2-transparent.png
```
[Redirect source](./src/redirects/static-redirects.yml)
* * *

### <a id="3x2-transparent"></a> ⚡️ 3x2-transparent.png

**Example**
```
||example.org^$image,redirect=3x2-transparent.png
```
[Redirect source](./src/redirects/static-redirects.yml)
* * *

### <a id="32x32-transparent"></a> ⚡️ 32x32-transparent.png

**Example**
```
||example.org^$image,redirect=32x32-transparent.png
```
[Redirect source](./src/redirects/static-redirects.yml)
* * *

### <a id="noopframe"></a> ⚡️ noopframe

**Example**
```
||example.com^$subdocument,redirect=noopframe,domain=example.org
```
[Redirect source](./src/redirects/static-redirects.yml)
* * *

### <a id="noopcss"></a> ⚡️ noopcss

**Example**
```
||example.org^$stylesheet,redirect=noopcss
```
[Redirect source](./src/redirects/static-redirects.yml)
* * *

### <a id="noopjs"></a> ⚡️ noopjs

**Example**
```
||example.org^$script,redirect=noopjs
```
[Redirect source](./src/redirects/static-redirects.yml)
* * *

### <a id="nooptext"></a> ⚡️ nooptext

**Example**
```
||example.org^$xmlhttprequest,redirect=nooptext
```
[Redirect source](./src/redirects/static-redirects.yml)
* * *

### <a id="noopvast-2-0"></a> ⚡️ noopvast-2.0

Redirects request to an empty [VAST](https://en.wikipedia.org/wiki/Video_Ad_Serving_Template) response.

**Example**
```
||example.org^$xmlhttprequest,redirect=noopvast-2.0
```
[Redirect source](./src/redirects/static-redirects.yml)
* * *

### <a id="noopvast-3-0"></a> ⚡️ noopvast-3.0

Redirects request to an empty [VAST](https://en.wikipedia.org/wiki/Video_Ad_Serving_Template) response.

**Example**
```
||example.org^$xmlhttprequest,redirect=noopvast-3.0
```
[Redirect source](./src/redirects/static-redirects.yml)
* * *

### <a id="noopmp3-01s"></a> ⚡️ noopmp3-0.1s

**Example**
```
||example.org^$media,redirect=noopmp3-0.1s
```
[Redirect source](./src/redirects/static-redirects.yml)
* * *

### <a id="noopmp4-1s"></a> ⚡️ noopmp4-1s

**Example**
```
||example.org^$media,redirect=noopmp4-1s
```
[Redirect source](./src/redirects/static-redirects.yml)
* * *

### &lt;a id&#x3D;&quot;google-analytics-ga-redirect&quot;&gt;&lt;/a&gt; ⚡️ google-analytics-ga

Mocks old Google Analytics API.

**Example**
&#x60;&#x60;&#x60;
||example.org/index.js$script,redirect&#x3D;google-analytics-ga
&#x60;&#x60;&#x60;
[Redirect source](/Volumes/dev/scriptlets/src/scriptlets/google-analytics-ga.js)
* * *

### &lt;a id&#x3D;&quot;google-analytics-redirect&quot;&gt;&lt;/a&gt; ⚡️ google-analytics

Mocks Google Analytics API.

**Example**
&#x60;&#x60;&#x60;
||example.org/index.js$script,redirect&#x3D;google-analytics
&#x60;&#x60;&#x60;
[Redirect source](/Volumes/dev/scriptlets/src/scriptlets/google-analytics.js)
* * *

### &lt;a id&#x3D;&quot;googlesyndication-adsbygoogle-redirect&quot;&gt;&lt;/a&gt; ⚡️ googlesyndication-adsbygoogle

Mocks Google AdSense API.

**Example**
&#x60;&#x60;&#x60;
||example.org/index.js$script,redirect&#x3D;googlesyndication-adsbygoogle
&#x60;&#x60;&#x60;
[Redirect source](/Volumes/dev/scriptlets/src/scriptlets/googlesyndication-adsbygoogle.js)
* * *

### &lt;a id&#x3D;&quot;googletagmanager-gtm-redirect&quot;&gt;&lt;/a&gt; ⚡️ googletagmanager-gtm

Mocks Google Tag Manager API.

**Example**
&#x60;&#x60;&#x60;
||example.org/index.js$script,redirect&#x3D;googletagmanager-gtm
&#x60;&#x60;&#x60;
[Redirect source](/Volumes/dev/scriptlets/src/scriptlets/googletagmanager-gtm.js)
* * *

### &lt;a id&#x3D;&quot;googletagservices-gpt-redirect&quot;&gt;&lt;/a&gt; ⚡️ googletagservices-gpt

Mocks Google Publisher Tag API.

**Example**
&#x60;&#x60;&#x60;
||example.org/index.js$script,redirect&#x3D;googletagservices-gpt
&#x60;&#x60;&#x60;
[Redirect source](/Volumes/dev/scriptlets/src/scriptlets/googletagservices-gpt.js)
* * *

### &lt;a id&#x3D;&quot;metrika-yandex-tag-redirect&quot;&gt;&lt;/a&gt; ⚡️ metrika-yandex-tag

Mocks Yandex Metrika API.
https://yandex.ru/support/metrica/objects/method-reference.html

**Example**
&#x60;&#x60;&#x60;
||example.org/index.js$script,redirect&#x3D;metrika-yandex-watch
&#x60;&#x60;&#x60;
[Redirect source](/Volumes/dev/scriptlets/src/scriptlets/metrika-yandex-tag.js)
* * *

### &lt;a id&#x3D;&quot;metrika-yandex-watch-redirect&quot;&gt;&lt;/a&gt; ⚡️ metrika-yandex-watch

Mocks the old Yandex Metrika API.
https://yandex.ru/support/metrica/objects/_method-reference.html

**Example**
&#x60;&#x60;&#x60;
||example.org/index.js$script,redirect&#x3D;metrika-yandex-watch
&#x60;&#x60;&#x60;
[Redirect source](/Volumes/dev/scriptlets/src/scriptlets/metrika-yandex-watch.js)
* * *

### &lt;a id&#x3D;&quot;noeval.js&quot;&gt;&lt;/a&gt; ⚡️ noeval.js

Redirects request to the source which sets static properties to PopAds and popns objects

Prevents page to use eval.
Notifies about attempts in the console

Related UBO scriptlets:
https://github.com/gorhill/uBlock/wiki/Resources-Library#noevaljs-
https://github.com/gorhill/uBlock/wiki/Resources-Library#silent-noevaljs-

**Example**
&#x60;&#x60;&#x60;
||example.org/index.js$script,redirect&#x3D;noeval.js
&#x60;&#x60;&#x60;
[Redirect source](/Volumes/dev/scriptlets/src/scriptlets/noeval.js)
* * *

### &lt;a id&#x3D;&quot;prevent-fab-3.2.0-redirect&quot;&gt;&lt;/a&gt; ⚡️ prevent-fab-3.2.0

Redirects fuckadblock script to the source js file

**Example**
&#x60;&#x60;&#x60;
\*\/fuckadblock-$script,redirect&#x3D;prevent-fab-3.2.0
&#x60;&#x60;&#x60;
[Redirect source](/Volumes/dev/scriptlets/src/scriptlets/prevent-fab-3.2.0.js)
* * *

### &lt;a id&#x3D;&quot;prevent-popads-net-redirect&quot;&gt;&lt;/a&gt; ⚡️ prevent-popads-net

Redirects request to the source which sets static properties to PopAds and popns objects

**Example**
&#x60;&#x60;&#x60;
||popads.net/pop.js$script,redirect&#x3D;prevent-popads-net
&#x60;&#x60;&#x60;
[Redirect source](/Volumes/dev/scriptlets/src/scriptlets/prevent-popads-net.js)
* * *

### &lt;a id&#x3D;&quot;scorecardresearch-beacon-redirect&quot;&gt;&lt;/a&gt; ⚡️ scorecardresearch-beacon

Mocks Scorecard Research API.

**Example**
&#x60;&#x60;&#x60;
||example.org/index.js$script,redirect&#x3D;scorecardresearch-beacon
&#x60;&#x60;&#x60;
[Redirect source](/Volumes/dev/scriptlets/src/scriptlets/scorecardresearch-beacon.js)
* * *

### &lt;a id&#x3D;&quot;set-popads-dummy-redirect&quot;&gt;&lt;/a&gt; ⚡️ set-popads-dummy

Redirects request to the source which sets static properties to PopAds and popns objectss

**Example**
&#x60;&#x60;&#x60;
||popads.net^$script,redirect&#x3D;set-popads-dummy,domain&#x3D;example.org
&#x60;&#x60;&#x60;
[Redirect source](/Volumes/dev/scriptlets/src/scriptlets/set-popads-dummy.js)
* * *


## <a id="how-to-build"></a> How to build

Install dependencies
```
yarn install
```

Build for Extension
```
yarn build
```

Build for Corelibs
```
yarn corelibs
```

Build dev (rebuild js files on every change)
```
yarn watch
```

Run node testing
```
yarn test
```

Run tests gui
```
yarn gui-test
```


To run browserstack tests create `.env` file or rename `.env-example`.

Fill in <username> and <key> with data from your Browserstack profile.
Run next command
```
yarn browserstack
```

### Build output

#### Scriptlets library

`dist/scriptlets.js`

Creates a global variable `scriptlets`.

```javascript
/**
* Returns scriptlet code
*
* @param {Source} source
* @returns {string}
*/
scriptlets.invoke(source)
```

#### Corelibs library

`dist/scriptlets.corelibs.json`

File example
```
{
    "version": "1.0.0",
    "scriptlets": [
        {
            "names": [
                "abort-on-property-read",
                "ubo-abort-on-property-read.js",
                "abp-abort-on-property-read"
            ],
            "scriptlet": "function() { ...code... }"
        },
    ]
}
```

Schema
```
{
    "type": "object",
    "properties": {
        "version": {
            "type": "string"
        },
        "scriptlets": {
            "type": "array",
            "items": {
                "type": "object",
                "properties": {
                    "names": {
                        "type": "array",
                        "items": {
                            "type": "string"
                        }
                    },
                    "scriptlet": {
                        "type": "string"
                    }
                },
            }
        }
    }
}
```

#### Redirects library
```
dist/redirects.js
dist/redirects.yml
```

Creates a global variable `Redirects`.

```javascript
// Usage

/**
 * Converts rawYaml into JS object with sources titles used as keys
 */
const redirects = new Redirects(rawYaml)

/**
 * Returns redirect source object by title
 */
const redirect = redirect.getRedirect('noopjs');

/**
 * Redirect - object with following props
 * {
 *      title: 1x1-transparent.gif
 *      comment: http://probablyprogramming.com/2009/03/15/the-tiniest-gif-ever
 *      contentType: image/gif;base64
 *      content: R0lGODlhAQABAAAAACH5BAEKAAEALAAAAAABAAEAAAICTAEAOw==
 * }
 */
```

## <a id="browser-compatibility"> Browser Compatibility
| Chrome | Edge | Firefox | IE | Opera | Safari |
|--|--|--|--|--|--|
| 55 | 15 | 52 | 11 | 42 | 10 |