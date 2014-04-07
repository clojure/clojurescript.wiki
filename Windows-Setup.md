Depending on how one plans to work with ClojureScript on Windows, one will either need to make a few modifications to the command-line scripts or manually perform the setup steps included in the bootstrap script.

### MinGW
If you are using MinGW (e.g., the Git Bash install on Windows) you can follow the standard [quickstart](https://github.com/clojure/clojurescript/wiki/Quick-Start) instructions.

### Cygwin
`script\bootstrap` should work without changes. Run this script to get all of the ClojureScript dependencies.
If you get "\r command not found" error make sure you github line endings are setup as per [Github Line endings](http://help.github.com/line-endings/)

The other scripts that are typically used, `bin/cljsc`, `script/repl` and `script/repljs` should work after making one small modification: **everywhere a Java classpath is defined, change the colons to semicolons**.

Append the following line to `script/setup_classpath.sh` and `script/run` should launch without issues.

    if [ [ `uname` == CYGWIN* ] ]; then
      CLJSC_CP=`cygpath -mp ${CLJSC_CP}`
    fi

For example, in `bin/cljsc`, change the line:

    for next in lib/*: src/clj: src/cljs; do

to

    for next in lib/*\; src/clj\; src/cljs; do

### Windows Command Prompt

Batch files are included for `cljsc`, `repl` and `repljs`. The `script\bootstrap` file is more difficult to port to a batch file. For now, the work that bootstrap does will need to be performed manually.

In the ClojureScript directory do the following:

* Create a `lib` directory
* Download a Clojure 1.3 jar file and put it in the `lib` directory
  * http://repo1.maven.org/maven2/org/clojure/clojure/1.3.0-beta1/clojure-1.3.0-beta1.zip
* Download the CloSure library and unpack it into `closure/library`
  * http://closure-library.googlecode.com/files/closure-library-20110323-r790.zip
* Create a goog.jar file and copy to `lib`

```
cd closure\library\closure
jar cf goog.jar goog
copy goog.jar ..\..\..\lib
```

* Download the Clo**S**ure Compiler and copy the `compiler.jar` file into `lib`
  * http://closure-compiler.googlecode.com/files/compiler-latest.zip
* Download Guava and copy the `guava-x.x.x.jar` file into `lib`
  * http://code.google.com/p/guava-libraries/
* Download Rhino and copy the `js.jar` file into `lib`
  * ftp://ftp.mozilla.org/pub/mozilla.org/js/rhino1_7R3.zip
* Download data.json and copy `data.json-x.x.x.jar` file into `lib`
  * http://mirrors.ibiblio.org/maven2/org/clojure/data.json/

See the [[Quick Start]] page for general instructions about getting started with ClojureScript.

#### Server JVM Error

Some workstation or server will not come with server JVM after you install JDK on it. When you run server JVM by 'java -server MyApp', you will get the error such as:

    Error: no `server' JVM at `C:\Program Files\Java\jre1.6.0\bin\server\jvm.dll'.

Installing JDK 8 will fix this problem, as it includes server/jvm.dll in the JRE. Otherwise, there is a little trick to get the server JVM up and running:

    Copy 'server' folder from the JDK's JRE's bin folder (example: C:\Program Files\Java\jdk1.6.0\jre\bin\server)
    Paste the 'server' folder to JRE's bin folder(example: C:\Program Files\Java\jre1.6.0\bin)
    Done
* http://thiamteck.blogspot.com/2007/10/error-no-server-jvm-at.html)

> *Is creating a frankenstein's monster of JRE's a good idea?  A simpler solution is to just put the jdk\bin folder on the front of your path.*

### Please Contribute

There is not a lot of Windows use on the core team so the quality of Windows support will be community driven. If you work on Windows, use ClojureScript and have signed a CA, [then please contribute if you think this could be better](http://clojure.org/contributing).