# Introducing ClojureScript

The Clojure/core team is proud to introduce an important addition to the Clojure language ecosystem. **ClojureScript** is a new compiler for Clojure that targets JavaScript. 


## Why JavaScript

The Clojure language originally chose to build on the Java Virtual Machine beacause of its reach and power on server platforms. For non-server platforms, nothing has greater reach than JavaScript. Far from just Web browsers, JavaScript can be found in mobile devices, set-top boxes, and desktop applications. JavaScript has even made inroads on the server in databases and web servers. A lot of work has gone into making JavaScript engines performant, including JIT-compilation into native code.

But JavaScript's weakness remains the language itself. Although it has some powerful features such as first-class functions, JavaScript is noted more for its flaws than for its strengths. It was never designed to be a language for large applications.

What if we had a modern, robust, powerful language that could reach to all the places that JavaScript does? This is the goal of ClojureScript.


## Where We Are

Try it out!  Follow the Quick Start instructions on the [ClojureScript wiki](https://github.com/clojure/clojurescript/wiki).

ClojureScript is currently in Alpha status. The compiler and core libraries are usable for developing applications, but expect to find bugs and missing pieces of functionality. ClojureScript aims to be a complete implementation of the Clojure language, but some parts of the language have not yet been implemented.

Some parts of the Clojure language have no direct analog in ClojureScript, in particular the concurrency primitives, since JavaScript is single-threaded. There may also be edge cases where the requirements of the JavaScript environment force ClojureScript to have slightly different semantics from Clojure. We will try to document these differences as we find them.

Obviously, any code making interop calls to Java, as most existing Clojure libraries do, will not work in ClojureScript. Code written in pure Clojure will **probably** work in ClojureScript with minor adjustments.


## The Relationship to Google Closure

Google has led the way in developing rich client-side applications in JavaScript. Because Google needs the Web to succeed as an application-delivery platform, they have released some of their JavaScript tools as open source under the name **Closure**. The homonymic name clash is unfortunate, but not something we can do anything about.

[Google Closure](http://code.google.com/closure/) is a suite of tools for delivering complex JavaScript applications to memory-constrained devices over slow connections. It consists of three parts: a large library of JavaScript classes and functions, a client-side templating system, and an optimizing JavaScript compiler. These parts are designed to work in symbiosis.

The Google Closure compiler is a sophisticated JavaScript compiler that performs whole-program analysis to inline and rearrange code for optimal performance on modern JavaScript runtimes. Most importantly, it eliminates unused or unreachable code. The Google Closure compiler makes it possible to have a large library of JavaScript functions written in a clear and straightforward manner, without concern for code size, and then deliver minified versions of just the code needed by an application. However, taking full advantage of the Google Closure compiler requires adherance to strict conventions for JavaScript source code.

The ClojureScript compiler emits JavaScript which follows Google Closure's code conventions, and then invokes the Google Closure compiler to generate compact, optimized JavaScript for delivery to clients. ClojureScript also makes use of the Google Closure library for capabilities such as event handling, DOM manipulation, and user interface widgets.

It is possible to use ClojureScript with JavaScript libraries other than Google Closure, but those libraries typically do not follow the conventions of the Google Closure compiler and therefore will not be able to take full advantage of its optimizations.


## What ClojureScript is Not

**ClojureScript is not Clojure implemented in JavaScript.**

The Clojure community has explored ways of producing JavaScript from Clojure in the past. One early attempt by Chris Houser, also called ClojureScript, used JavaScript as a implementation language for the core data structures and compiler, the way the current version of Clojure uses Java. 

The new ClojureScript does not take this approach. Instead, ClojureScript is written entirely in **Clojure**, as a compiler which emits JavaScript. Therefore, ClojureScript does not aim to provide a complete development environment in JavaScript. There is no `eval` and no runtime access to the ClojureScript compiler from within ClojureScript. 

**ClojureScript is not JavaScript with Clojure syntax.**

Another approach sometimes used to overcome JavaScript's syntactic shortcomings is to layer another syntax on top of it while keeping all the language semantics. [Parenscript](http://common-lisp.net/project/parenscript/) and [CoffeeScript](http://jashkenas.github.com/coffee-script/) are examples of this approach.

ClojureScript has the same language semantics as Clojure, not JavaScript. The ClojureScript compiler emits JavaScript, similar to the way the Clojure compiler emits Java bytecode.


## How We Got Here

ClojureScript was initially developed by Rich Hickey, creator of Clojure. Members of the Clojure/core team, along with others invited from the Clojure community, have participated in the development of the compiler.
