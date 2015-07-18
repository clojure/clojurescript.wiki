1. Does bootstrapped ClojureScript mean that I'll be able to develop ClojureScript without the JVM?

It is not a goal of bootstrapped ClojureScript to eliminate the JVM. 

* The JVM is used by Google Closure Compiler.
* The JVM implementation is efficient. As things stand now it usually leads to faster reading, analysis, and compilation than most JavaScript engines.
* Much of the existing ClojureScript compiler infrastructure relies on Java-based file I/O and use of the classpath.
* While there may be advantages to a completely JVM-free implementation, developing and maintaining such a thing is not free.

Having said that, there is nothing preventing the creation of development tools (REPLs, IDEs, _etc_.) that make use of bootstrapped ClojureScript without a JVM present.