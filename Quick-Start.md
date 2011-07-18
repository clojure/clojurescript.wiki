Run the following three commands to get ClojureScript and the Google libraries it depends on.

    $ git clone git@github.com:clojure/clojurescript.git
    $ cd clojurescript
    $ script/bootstrap

There are a few notable tools which come with ClojureScript:

### Local Clojure REPL

`script/repl`

Start a properly-classpathed Clojure repl. From within this repl, start a ClojureScript repl by executing the following:

```clj
(require '[cljs.compiler :as comp])
(def jse (comp/repl-env))
(comp/repl jse)
```

### Local ClojureScript REPL

`script/repljs`

Start a ClojureScript repl.

In this mode, ClojureScript code will be compiled into JavaScript and executed by the JDK's embedded JavaScript engine.

### ClojureScript Compiler

`bin/cljsc`

Compile ClojureScript source files or projects to runnable JavaScript. To run this tool from anywhere other than the ClojureScript root directory, it is convenient to set a CLOJURESCRIPT_HOME environment variable pointing to the ClojureScript root directory and to add $CLOJURESCRIPT_HOME/bin to your path.

The first argument to `cljsc` is a ClojureScript file or a root directory containing any number of ClojureScript files. The second optional argument is a Clojure map of options, many of which are demonstrated below.

## Using ClojureScript on a Web Page

The following example shows the basic steps involved in creating a ClojureScript application and running it from a web page. The example assumes that you are working in the ClojureScript root directory.

First, write some ClojureScript code. In the example below, a function is created which will be called from JavaScript in a web page. The `:export` metadata ensures that this function name is not minified. The JavaScript function will be available as `hello.greet`.

```clj
(ns hello)
(defn ^:export greet [n]
  (str "Hello " n))
```

Next, compile ClojureScript to JavaScript creating a single runnable file.

    $ bin/cljsc hello.cljs {:optimizations :advanced} > hello.js

Finally, host this JavaScript in a HTML page and call the `hello.greet` function.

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

To run ClojureScript on Node.js, create an entry point function and set the var `*main-cli-fn*` to the name of this function. See the [Node.js wiki](https://github.com/joyent/node/wiki/Installation) to get Node.js. The example below shows how a functional programmer might print "Hello World".

```clj
(ns nodehello)

(defn -main [& args]
  (println (apply str (map [\ "world" "hello"] [2 0 1]))))

(set! *main-cli-fn* -main)
```

Save this to a file named `nodehello.cljs` and then run the following commands to compile and run.

    $ bin/cljsc nodehello.cljs {:optimizations :advanced :target :nodejs} > nodehello.js
    $ node nodehello.js

Note on some platforms (such as ubuntu) the `node` command may be named `nodejs`. Another example is available in `samples/nodels.cljs`, but it currently only works with simple optimizations:

    $ bin/cljsc samples/nodels.cljs {:target :nodejs} > nodels.js
    $ node nodels.js docs samples

## More about Compiling

Note: This section assumes that you have set the CLOJURESCRIPT_HOME environment variable and have `cljsc` on your path. All examples show how to compile the project in samples/hello.

The `cljsc` tool supports three levels of optimization and a development mode where no optimization is performed and each input JavaScript file is kept separate. This section will give a quick overview of how to use each mode. More detailed documentation will appear elsewhere.

### Development Mode

While developing a new application, leave out the `:optimizations` option. This will compile all JavaScript into the working directory, which defaults to `out` and write a "dependencies" file to `hello.js`.

    $ cljsc src > hello.js

To host this application in a web page, pull in `base.js`, `hello.js` and then `goog.require` the main namespace.

```html
<script type="text/javascript" src="out/goog/base.js"></script>
<script type="text/javascript" src="hello.js"></script>
<script>
  goog.require('hello.core');
</script>
```

### Production Mode

When ready to deploy, compile the file with advanced optimizations.

    $ cljsc src {:optimizations :advanced} > hello.js

In this situation, only one script tag is required which will pull in the `hello.js` file:

```html
<script type="text/javascript" src="hello.js"></script>
```

The other types of optimizations: `:whitespace` and `:simple` each produce less optimized but more readable code.

    $ cljsc src {:optimizations :simple :pretty-print true} > hello.js

The command above has the same effect as the one below. `:output-dir`, the location where compiled JavaScript files are stored, defaults to `out`. When `:output-to` is not set, compiled output is printed to standard out.

    $ cljsc src {:optimizations :simple :pretty-print true :output-dir \"out\" :output-to \"hello.js\"}

## Comments


