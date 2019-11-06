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
        * [google-analytics-ga](#google-analytics-ga)
        * [google-analytics](#google-analytics)
        * [googlesyndication-adsbygoogle](#googlesyndication-adsbygoogle)
        * [googletagmanager-gtm](#googletagmanager-gtm)
        * [googletagservices-gpt](#googletagservices-gpt)
        * [index](#index)
        * [json-prune](#json-prune)
        * [log-addEventListener](#log-addEventListener)
        * [log-eval](#log-eval)
        * [log-setInterval](#log-setInterval)
        * [log-setTimeout](#log-setTimeout)
        * [log](#log)
        * [metrika-yandex-tag](#metrika-yandex-tag)
        * [metrika-yandex-watch](#metrika-yandex-watch)
        * [noeval](#noeval)
        * [nowebrtc](#nowebrtc)
        * [prevent-addEventListener](#prevent-addEventListener)
        * [prevent-adfly](#prevent-adfly)
        * [prevent-bab](#prevent-bab)
        * [prevent-eval-if](#prevent-eval-if)
        * [prevent-fab-3.2.0](#prevent-fab-3.2.0)
        * [prevent-popads-net](#prevent-popads-net)
        * [prevent-setInterval](#prevent-setInterval)
        * [prevent-setTimeout](#prevent-setTimeout)
        * [prevent-window-open](#prevent-window-open)
        * [remove-attr](#remove-attr)
        * [remove-cookie](#remove-cookie)
        * [scorecardresearch-beacon](#scorecardresearch-beacon)
        * [set-constant](#set-constant)
        * [set-popads-dummy](#set-popads-dummy)

    * [Scriptlets compatibility table](./wiki/compatibility-table.md#scriptlets)
* [Redirect resources](#redirect-resources)
    * [Syntax](#redirect-syntax)
    * [Available redirect resources](#available-resources)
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
        * [google-analytics-ga](#google-analytics-ga)
        * [google-analytics](#google-analytics)
        * [googlesyndication-adsbygoogle](#googlesyndication-adsbygoogle)
        * [googletagmanager-gtm](#googletagmanager-gtm)
        * [googletagservices-gpt](#googletagservices-gpt)
        * [index](#index)
        * [json-prune](#json-prune)
        * [log-addEventListener](#log-addEventListener)
        * [log-eval](#log-eval)
        * [log-setInterval](#log-setInterval)
        * [log-setTimeout](#log-setTimeout)
        * [log](#log)
        * [metrika-yandex-tag](#metrika-yandex-tag)
        * [metrika-yandex-watch](#metrika-yandex-watch)
        * [noeval](#noeval)
        * [nowebrtc](#nowebrtc)
        * [prevent-addEventListener](#prevent-addEventListener)
        * [prevent-adfly](#prevent-adfly)
        * [prevent-bab](#prevent-bab)
        * [prevent-eval-if](#prevent-eval-if)
        * [prevent-fab-3.2.0](#prevent-fab-3.2.0)
        * [prevent-popads-net](#prevent-popads-net)
        * [prevent-setInterval](#prevent-setInterval)
        * [prevent-setTimeout](#prevent-setTimeout)
        * [prevent-window-open](#prevent-window-open)
        * [remove-attr](#remove-attr)
        * [remove-cookie](#remove-cookie)
        * [scorecardresearch-beacon](#scorecardresearch-beacon)
        * [set-constant](#set-constant)
        * [set-popads-dummy](#set-popads-dummy)
        * [redirects](#redirects)
        * [scriptlet-redirects.yml](#scriptlet-redirects.yml)
        * [static-redirects.yml](#static-redirects.yml)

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
### <a id="abort-on-property-read"></a> abort-on-property-read

Abort property reading even if it doesn't exist in execution moment

Related UBO scriptlet:
https://github.com/gorhill/uBlock/wiki/Resources-Library#abort-on-property-readjs-

Related ABP source:
https://github.com/adblockplus/adblockpluscore/blob/6b2a309054cc23432102b85d13f12559639ef495/lib/content/snippets.js#L864

**Syntax**
```
example.org#%#//scriptlet("abort-on-property-write", <property>)
```

**Parameters**
- `property` (required) path to a property (joined with `.` if needed). The property must be attached to `window`.

**Examples**
```
! 1. Aborts all inline scripts trying to access `window.alert`
utils.escape('<script></script>')
// => '&lt;script&gt;&lt;/script&gt;'

! 2. Aborts all inline scripts trying to access `window.alert`
example2.escape('<script></script>')
```
[Scriptlet source](../src/scriptlets/abort-on-property-read.js)
* * *
### <a id="abort-on-property-write"></a> abort-on-property-write

Abort property writing

Related UBO scriptlet:
https://github.com/gorhill/uBlock/wiki/Resources-Library#abort-on-property-writejs-

Related ABP source:
https://github.com/adblockplus/adblockpluscore/blob/6b2a309054cc23432102b85d13f12559639ef495/lib/content/snippets.js#L896

**Syntax**
```
example.org#%#//scriptlet("abort-on-property-write", <property>)
```

**Parameters**
- `property` (required) path to a property (joined with `.` if needed). The property must be attached to `window`.

**Examples**
```
! Aborts all inline scripts trying to access `window.alert`
utils.escape('<script></script>')
// => '&lt;script&gt;&lt;/script&gt;'
```
[Scriptlet source](../src/scriptlets/abort-on-property-write.js)
* * *

## <a id="redirect-resources"></a> Redirect resources
### <a id="abort-on-property-read"></a> abort-on-property-read

Abort property reading even if it doesn't exist in execution moment

Related UBO scriptlet:
https://github.com/gorhill/uBlock/wiki/Resources-Library#abort-on-property-readjs-

Related ABP source:
https://github.com/adblockplus/adblockpluscore/blob/6b2a309054cc23432102b85d13f12559639ef495/lib/content/snippets.js#L864

**Syntax**
```
example.org#%#//scriptlet("abort-on-property-write", <property>)
```

**Parameters**
- `property` (required) path to a property (joined with `.` if needed). The property must be attached to `window`.

**Examples**
```
! 1. Aborts all inline scripts trying to access `window.alert`
utils.escape('<script></script>')
// => '&lt;script&gt;&lt;/script&gt;'

! 2. Aborts all inline scripts trying to access `window.alert`
example2.escape('<script></script>')
```
[Scriptlet source](../src/scriptlets/abort-on-property-read.js)
* * *
### <a id="abort-on-property-write"></a> abort-on-property-write

Abort property writing

Related UBO scriptlet:
https://github.com/gorhill/uBlock/wiki/Resources-Library#abort-on-property-writejs-

Related ABP source:
https://github.com/adblockplus/adblockpluscore/blob/6b2a309054cc23432102b85d13f12559639ef495/lib/content/snippets.js#L896

**Syntax**
```
example.org#%#//scriptlet("abort-on-property-write", <property>)
```

**Parameters**
- `property` (required) path to a property (joined with `.` if needed). The property must be attached to `window`.

**Examples**
```
! Aborts all inline scripts trying to access `window.alert`
utils.escape('<script></script>')
// => '&lt;script&gt;&lt;/script&gt;'
```
[Scriptlet source](../src/scriptlets/abort-on-property-write.js)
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
