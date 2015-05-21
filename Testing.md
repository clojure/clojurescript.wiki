ClojureScript now ships with a port of `clojure.test` in the form of `cljs.test`. It attempts to preserve most of the functionality provided by `clojure.test` along with enhancements for asynchronous testing in a single threaded environment.

Most of the functionality is provided via macros as `cljs.test` relies on compiler reflection and static vars to provide most of its functionality.

For example your ns form will probably look something like the following.

```cljs
(ns my-project.tests
  (:require [cljs.test :refer-macros [deftest is testing run-tests]]))
```

## Writing Tests

You can write a test making one assertion with `deftest` and `is` same as with `clojure.test`:

```cljs
(deftest test-numbers
  (is (= 1 1))
```

## Running Tests



## Fixtures

## Async Testing