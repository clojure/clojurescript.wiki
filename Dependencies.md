Every non-trivial ClojureScript application will eventually need to consume code created by others. ClojureScript developers can of course take advantage of code authored using ClojureScript. However, ClojureScript developers can also consume arbitrary JavaScript code, whether or not it was written with ClojureScript in mind.

This guide assumes you've worked through the [[Quick Start|Quick-Start]] guide, and are equipped with the dependencies introduced there.

# Consuming JavaScript Code

While you can consume any JavaScript code, the optimal mechanism for including that code is not always the same. The following sections explore the various options for utilizing third party JavaScript code.

## Closure Library

The easiest JavaScript code to consume is that of Google's [Closure Library](https://github.com/google/closure-library) (GCL), which is automatically bundled with ClojureScript. GCL is a massive collection of JavaScript code organized into namespaces much like ClojureScript code itself. Thus, you can require a namespace from GCL in the same fashion as a ClojureScript namespace. The following example demonstrates basic usage:

    (ns hello-world.core
      (:require [goog.dom :as dom]
                [goog.dom.classes :as classes]
                [goog.events :as events])
      (:import [goog Timer]))
    
    (let [element (dom/createDom "div" "some-class" "Hello, World!")]
      (classes/enable element "another-class" true)
    
      (-> (dom/getDocument)
          .-body
          (dom/appendChild element)))

    (doto (Timer. 1000)
      (events/listen "tick" #(.warn js/console "still here!"))
      (.start))

## External JavaScript Libraries

In cases where GCL doesn't contain the functionality you want, or you'd otherwise like to take advantage of a third party JavaScript library, you can use the code directly.

Let's consider the case where we want to use a fancy JavaScript library called yayQuery. To utilize a JavaScript library, simply reference the JavaScript as normal. Whether the file is loaded externally or inline makes no difference, both will be applied in the same fashion at runtime. To make things simple, we'll define this library inline:

    <script type="text/javascript">
      yayQuery = function() {
        var yay = {};
        yay.sayHello = function(message) {
          console.log(message);
        }
        yay.getMessage = function() {
          return 'Hello, world!';
        }
        return yay;
      };
    </script>

To use this library from ClojureScript, we can simply refer to the symbols directly. If you build the following code  using `{:optimizations :none}`, everything will work fine and you will see a message in your JavaScript console.

    (ns hello-world.core)
    
    (let [yay (js/yayQuery)]
      (.sayHello yay (.getMessage yay)))

While this works fine with unoptimized code, it will fail when we use advanced optimizations. Try compiling the same code with `{:optimizations :advanced}` and reload your browser. You will receive an error message.

Discussion of call-by-name

Discussion of externs

## Bundling JavaScript Code

Discuss advanced mode compilation.

## CLJSJS

Integrating libraries packaged with CLJSJS.

# Consuming ClojureScript Code

## Using Libraries Directly

How to compile ClojureScript JARs without external tooling.

## Using Leiningen

Explanation of Maven/Leiningen.