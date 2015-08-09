ClojureScript can easily leverage Google Closure for compile time type checking. This is done simply via ClojureScript docstrings which are compiled into [JSDoc](http://usejsdoc.org) style comment blocks. Google Closure supports many useful kinds of [type annotation](https://developers.google.com/closure/compiler/docs/js-for-compiler?hl=en). For example you can write a function that takes non-nullable Object.

```clj
(defn foo 
  "@param {!Object} x
  [x] x)
```

If Closure can infer that some invoke may pass null, this will result in a compile time type error.

## Protocols

Protocols all emit an `@interface` annotation. Any `deftype` or `defrecord` that implements some protocol will have it's JSDoc annotation extended with `@implement` for that protocol.

```clj
(defn bar
  "@param {IVector}"
  [x] x)
```