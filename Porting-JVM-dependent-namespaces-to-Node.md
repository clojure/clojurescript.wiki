There are a number of Clojure JVM utility libraries/namespaces that are totally dependent on their underlying Java libraries, for example `clojure.java.io`. Whenever somebody ports a Clojure JVM library to ClojureScript on Node the functionality of those utility libraries needs to be reproduced as well. Instead of doing the work ad-hoc for each port, we could work on the equivalent `clojure.node.io` namespaces. Another example is `clojure.java.shell`.

Work towards `clojure.node.io`:

1. What is the desired behavior of an `io` utility namespaces opposite to platform dependent implementations?
2. What is the underlying node library to use?