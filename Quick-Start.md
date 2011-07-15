!! this is an outline and work in progress !!

Run the following three commands to get ClojureScript and the Google libraries it depends on.

    $ git clone git@github.com:relevance/clojurescript.git
    $ cd clojurescript
    $ script/bootstrap

Finally, copy a Clojure 1.3 jar file to the `lib` directory.

TODO: Modify script/bootstrap to get Clojure 1.3 and delete the above line. Or delete this TODO.

There are a few notable tools that come with ClojureScript:

`script/repl`

Start a properly-classpathed Clojure repl. From within this repl you can start a ClojureScript repl by executing the following:

```clj
(require '[cljs.compiler :as comp])
(def jse (comp/repl-env))
(comp/repl jse)
```

`script/repljs`

Start a ClojureScript repl.

`bin/cljsc`

Compile ClojureScript source files or projects to runnable JavaScript. To run this tool from anywhere other than the ClojureScript root directory, it is convenient to set a CLOJURESCRIPT_HOME environment variable pointing to the ClojureScript root directory and to add $CLOJURESCRIPT_HOME/bin to your path.

The first argument to `cljsc` is a ClojureScript file or a root directory containing any number of ClojureScript files. The second optional argument is a Clojure map of options, many of which are demonstrated below.

## Using ClojureScript on a Web Page

To write a simple Hello World example, we first create a ClojureScript file named hello.cljs containing the following code.

```clj
(ns hello)
(defn ^:export greet [n]
  (str "Hello " n))
```

Next, we compile it to JavaScript.

    $ bin/cljsc hello.cljs {:optimizations :advanced} > hello.js

Finally, create an HTML page to host it.

```html
<html>
  <head></head>
  <body>
    <script type="text/javascript" src="hello.js"></script>
    <script>
      alert(hello.greet("ClojureScript"));
    </script>
  </body>
</html>
```

## Running ClojureScript on Node.js

ClojureScript compiles to JavaScript and can run anywhere JavaScript can run. Here is a simple "Hello World" app which runs on Node.js.

```clj
(ns nodehello)

(defn -main [& args]
  (println (apply str (map [\ "world" "hello"] [2 0 1]))))

(set! *main-cli-fn* -main)
```

Save the above ClojureScript code to a file named nodehello.cljs and then run the following commands to compile and run.

    $ bin/cljsc nodehello.cljs \
      {:optimizations :advanced :pretty-print true :target :nodejs} \
      > nodehello.js
    $ nodejs nodehello.js

## More about Compiling

Note: This section assumes you have set the CLOJURESCRIPT_HOME environment variable and have `cljsc` on your path.

The `cljsc` tool supports three levels of optimization and a development mode where no optimization is performed and each input JavaScript file is kept separate. This section will give a quick overview of how to use each mode. More detailed documentation will appear elsewhere.

...to be continued



