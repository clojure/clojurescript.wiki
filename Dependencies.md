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

Using explicitly referenced JavaScript code, discussion of externs.

## Bundling JavaScript Code

Discuss advanced mode compilation.

## CLJSJS

Integrating libraries packaged with CLJSJS.

# Consuming ClojureScript Code

## Using Libraries Directly

How to compile ClojureScript JARs without external tooling.

## Using Leiningen

Explanation of Maven/Leiningen.