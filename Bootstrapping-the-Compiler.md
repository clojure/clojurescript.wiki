> **DEPRECATION NOTICE**: Please do not edit this wiki. Instead submit pull requests to
> https://github.com/clojure/clojurescript-site
>
> The up to date version of this  page can be found at https://clojurescript.org/reference/bootstrapping

See https://github.com/swannodette/cljs-bootstrap

Current status:

* ClojureScript can now compile both its analyzer & compiler w/o errors. Can eval non-trivial ClojureScript exprs from within the JS host. 

* Performance reading, analysis & compilation within bootstrapped ClojureScript has been optimized to be roughly within a factor of 2 of ClojureScript JVM (varying perf between engines).

* Master is successfully being used in various contexts:
  - [cljs-bootstrap](https://github.com/swannodette/cljs-bootstrap) 
  - [Node.js REPL](https://twitter.com/bus_kanaka/status/616026801412804608) 
  - [Browser REPL](http://clojurescript.net) 
  - [iOS REPL: Replete](https://github.com/mfikes/replete)
  - [Android REPL: Replicator](https://github.com/tahmidsadik112/Replicator)
  - [Desktop REPL: Planck](https://github.com/mfikes/planck)
  - [QuilFiddle](http://jellea.github.io/QuilFiddle/)
  - [SessionRepl](http://session-repl.com)
  - [Threejs playground](http://roman01la.github.io/threejs-cljs-playground/)
  - [Library for bootstrapped REPLs: Replumb](https://github.com/ScalaConsultants/replumb)
  - [A clojurescript web repl: KLIPSE](http://app.klipse.tech)
  - [Desktop REPL: Lumo](https://github.com/anmonteiro/lumo)
  - [Embeddable clojurescript repl: KLIPSE plugin](https://github.com/viebel/klipse)
  - [Musical live coding environment: Klangmeister](http://ctford.github.io/klangmeister/)

The following enumerates the remaining tasks:

* Ensure perf is good.
* Ensure defects are addressed. Many have `bootstrap` label: [JIRA Query](http://dev.clojure.org/jira/secure/IssueNavigator.jspa?reset=true&jqlQuery=project+%3D+10040+AND+labels+%3D+bootstrap)
* Determine if shared bootstrap REPL code will be included and implement.

_\* you can use the [CLJS API reference] to help identify imported macros and related Clojure types_

[CLJS API reference]:https://github.com/cljsinfo/api-refs/tree/catalog#-clojurescript-api-reference

#### cljs-in-cljs from 2012

As a point of reference, https://github.com/kanaka/clojurescript is a previous project to bootstrap the ClojureScript compiler. It is fairly dated since it was forked from the main tree on Nov 16th, 2012, however, it was self-hosting and allowed for a fully browser-based REPL (original version of http://clojurescript.net/). A presentation of the project from Clojure West 2013 is here: http://www.infoq.com/presentations/cljs-in-cljs