ClojureScript projects always auto-include the [Google Closure Library](https://developers.google.com/closure/library/), a massive library built and used by Google on many of their products (Gmail, Docs, etc).  It has low-level utilities for DOM manipulation, server communication, animation, data structures, unit testing, rich-text editing, and UI widgets/controls.

- [Google Closure Library API Reference](http://google.github.io/closure-library/api/)
- [Closure Cheatsheet](http://www.closurecheatsheet.com/) - abridged API with usage examples

## Try the wrapper libraries first!

You may first want to consider the following ClojureScript libraries which wrap
some functionality from Google Closure Library.  Their source code also serves
as good examples of how to use Closure directly.

| ClojureScript wrapper | Closure Libraries |
|-----------------------|-----------------|
| __[cljs-time]__ | [goog.date] |
| __[cljs-http]__ | [goog.net], [goog.uri] |
| __[cljs-ajax]__ | [goog.net], [goog.uri], [goog.json] |
| __[cuerdas]__ | [goog.string] |
| __[clojure.browser.dom]__\* | [goog.dom] |
| __[clojure.browser.net]__\* | [goog.net] |
| __[clojure.browser.event]__\* | [goog.events] |

_\* included in ClojureScript's core library_

[cljs-time]:https://github.com/andrewmcveigh/cljs-time
[cljs-http]:https://github.com/r0man/cljs-http
[cljs-ajax]:https://github.com/JulianBirch/cljs-ajax
[cuerdas]:https://funcool.github.io/cuerdas/latest/
[clojure.browser.dom]:https://github.com/cljsinfo/cljs-api-docs/tree/catalog#clojurebrowserdom
[clojure.browser.net]:https://github.com/cljsinfo/cljs-api-docs/tree/catalog#clojurebrowsernet
[clojure.browser.event]:https://github.com/cljsinfo/cljs-api-docs/tree/catalog#clojurebrowserevent

[goog.date]:http://google.github.io/closure-library/api/namespace_goog_date.html
[goog.uri]:http://google.github.io/closure-library/api/class_goog_Uri.html
[goog.net]:http://google.github.io/closure-library/api/namespace_goog_net.html
[goog.json]:http://google.github.io/closure-library/api/namespace_goog_json.html
[goog.dom]:http://google.github.io/closure-library/api/namespace_goog_dom.html
[goog.events]:http://google.github.io/closure-library/api/namespace_goog_events.html
[goog.string]:http://google.github.io/closure-library/api/namespace_goog_string.html


## Using Google Closure directly

Some helpful blog posts:

- [ClojureScript Made Easy - Don't forget about Google Closure](http://clojurescriptmadeeasy.com/blog/do-not-forget-about-google-closure.html)
- [ClojureScript Made Easy - When do I use :require vs :import?](http://clojurescriptmadeeasy.com/blog/when-do-i-use-require-vs-import.html)

To use Google Closure in your ClojureScript code, the rule is to use:

- `:import` for Closure classes and enums
- `:require` for everything else

## Import a class

```clj
(ns example.core
  (:import goog.Uri))
```

```clj
;; in REPL
(import 'goog.Uri)
(Uri. "http://example.com")
;;=> #<http://example.com>
```

## Import an enum

```clj
(ns example.core
  (:import [goog.events EventType]))
```

```clj
;; in REPL
(import '[goog.events EventType])
EventType.CLICK
;;=> "click"
```

## Requiring a function

```clj
(ns example.core
  (:require [goog.math :as math]))
```

```clj
;; in REPL
(require '[goog.math :as math]])
(math/clamp -1 0 5)
;;=> 0
```

 <table>
<tr><td>:warning:</td><td>Sometimes symbols are __not auto-included__ when requiring their parent namespace.  This happens when those symbols are in their own file and require specific inclusion</td></tr></table>

```clj
(ns example.core
  (:require
    [goog.string :as gstring]
    goog.string.format))
```

```clj
;; in REPL
(require '[goog.string :as gstring])
(require 'goog.string.format)

(goog.string.format "%05d" 123)
;;=> 00123

;; or use the alias
(gstring/format "%05d" 123)
;;=> 00123
```

## Searching for Examples

You can look for `cljs` files on Github that use `goog.dom` with the following search:

 <pre>
Search GitHub: "[goog.dom extension:cljs](https://github.com/search?utf8=%E2%9C%93&q=goog.dom+extension%3Acljs&type=Code&ref=searchresults)"
</pre>

Or you can search Google Closure Library on Github for keywords pertaining to a function it might have:

 <pre>
Search Closure Library on Github: "[hours minutes](https://github.com/google/closure-library/search?utf8=%E2%9C%93&q=hours+minutes)"
</pre>

