```
$ script/noderepljs 
ClojureScript Node.js REPL server listening on 57389
To quit, type: :cljs/quit
cljs.user=> (require 'cljs.js)                              
nil
cljs.user=> (cljs.js/eval-str (cljs.js/empty-state) "(+ 1 2)" nil {:eval cljs.js/js-eval} identity)
{:ns cljs.user, :value 3}
```