ClojureScript is a dialect of Clojure that targets JavaScript as a deployment platform. 

## Read These First ##

* [[Quick Start]]
* [[Differences from Clojure]]
* [[Reporting Issues]]
* [[Rationale]]
* [Rich's Slides](https://github.com/downloads/clojure/clojurescript/clojurescript%20slides.pdf)
* [Rich Hickey Unveils ClojureScript (video, 1.5 hr.)](http://www.youtube.com/watch?v=tVooR-dF_Ag)

## Tutorials ##
* [modern-cljs](http://github.com/magomimmo/modern-cljs)
* [ClojureScript Tutorial](http://www.niwi.be/cljs-workshop/) : steps >= 3 currently don't work with latest ClojureScript
* [ClojureScript Unraveled](http://funcool.github.io/clojurescript-unraveled/)
* [ClojureScript Made Easy](http://clojurescriptmadeeasy.com/) (blog)
* [Getting started with Figwheel](https://github.com/bhauman/lein-figwheel/wiki/Quick-Start)
* [Reagent Phonecat](https://github.com/vvvvalvalval/reagent-phonecat-tutorial/wiki) : official AngularJS 1.X tutorial, re-written for ClojureScript + Reagent.

## Online Clojurescript REPLs ##
* [KLIPSE] (http://app.klipse.tech)
* [clojurescript.io] (http://clojurescript.io/)
* [clojurescript.net] (http://clojurescript.net/)

## Project Templates ##

### Leiningen
* [mies](https://github.com/swannodette/mies) Minimal ClojureScript project template
* [figwheel-template](https://github.com/bhauman/figwheel-template) A Leinigen template for live coding with figwheel (includes Reagent and Om varients)
* [chestnut](https://github.com/plexus/chestnut) Application template for ClojureScript/Om with live reloading
* [cljs-start](https://github.com/magomimmo/cljs-start) A lein template for creating ClojureScript lib with batteries included
* [mala](https://github.com/priyatam/mala) A lein template for building UIs in 100% Clojurescript, with Om, Garden, and curated libs 
* [reagent-template](https://github.com/reagent-project/reagent-template) A Leiningen template for projects using Reagent
* [re-frame-template](https://github.com/Day8/re-frame-template) Leiningen template for reagent web app based on the re-frame pattern. Includes figwheel and optionally re-com and secretary
* [descjop](https://github.com/karad/lein_template_descjop) A Leiningen template for Web based desktop application with Electron(atom-shell) and others
* [electron-template](https://github.com/ducky427/electron-template) A Leiningen template for creating Electron based ClojureScript projects with support for Reagent

### Boot
* [tenzing](https://github.com/martinklepsch/tenzing) Clojurescript application template using Boot
* [jamal](https://github.com/pandeiro/jamal) Basic ClojureScript frontend repo with testing using Boot
* [saapas](https://github.com/Deraen/saapas) A complete frontend and backend example using Boot

## Getting Help ##

### Chat ###
* IRC: `#clojurescript` on [freenode.net](https://freenode.net/)
* Slack: `#clojurescript` on [clojurians](http://clojurians.slack.com/)
  * [you can get invite here](http://clojurians.net/)
  * [searchable chat logs](http://clojurians-log.mantike.pro/clojurescript/index.html)

### Mailing Lists ###
* [ClojureScript user mailing list](http://groups.google.com/group/clojurescript)
* [Clojure mailing list](http://groups.google.com/group/clojure)

## Reference ##
* [[Compiler Options]] documents all of the options to compiler
* [[REPL Options]] options to REPLs, only covers differences from compiler options
* [[Dependencies]], managing various kinds of dependencies
* [[Packaging Foreign Dependencies]], how to package non-Closure compatible JavaScript libraries.
* Usage of [[Google Closure]]
* Using [[Google Closure Library]] in ClojureScript
* [[Testing]]
* [[Optional Self-Hosting]]
* [[Compile Time Type Checking]]

## External References ##
* Clojurescript [API Reference], and [offline docset] in Dash format
[API Reference]:https://github.com/cljsinfo/cljs-api-docs/blob/catalog/INDEX.md
[offline docset]:https://github.com/cljsinfo/cljs-api-docs#offline-docset-for-dash

## Tips & Tricks
* [[Common Problems]]
* [[Advanced Compilation]]
* [Performance Optimization](https://github.com/alexkehayias/chocolatier#tips)

## Tooling
* [[Running REPLs]], without lein-cljsbuild

## Tools

### Editors
* [[Sublime Text 2]]
* [[Atom]]
* [[Cursive]]
* [[Emacs & Inferior Clojure Interaction Mode]]
* [Emacs & Inferior Clojure Interaction Mode w/Figwheel](https://github.com/bhauman/lein-figwheel/wiki/Running-figwheel-with-Emacs-Inferior-Clojure-Interaction-Mode)
* [[Vim]]
* [[Light Table]]

### Leiningen plugins
* [[lein-cljsbuild]]: Allows you to easily build ClojureScript projects with multiple targets
* [lein-npm](http://github.com/bodil/lein-npm): For Node.js based projects, allows you to work with [NPM](https://npmjs.org/) dependencies.
* [figwheel](https://github.com/bhauman/lein-figwheel) Live coding support
* [cljsasset](https://github.com/pbostrom/lein-cljsasset) CSS asset support

### REPLs
* [lein-figwheel](https://github.com/bhauman/lein-figwheel) launches a REPL
* [austin](http://github.com/cemerick/austin), (**warning**: inactive development)
* [weasel](https://github.com/tomjakubowski/weasel) (**warning**: inactive development)
* [[Remote REPL]]: REPL to a remote machine

### Learning Tools
* [Planck](http://planck-repl.org) Stand-alone OS X ClojureScript REPL
* [Replete](https://itunes.apple.com/us/app/replete/id1013465639?ls=1&mt=8) ClojureScript REPL iOS app
* [Replify](https://github.com/priyatam/replify) Standalone Clojurescript REPL and minimalist build tool
* [Mancy](https://github.com/princejwesley/Mancy) Electron based NodeJS REPL with ClojureScript Support + (Data Visualisation, Transpiled JS View & more…)

## Compatible Clojure Contrib libraries
* [core.async](https://github.com/clojure/core.async), Communicating Sequential Processes
* [core.logic](https://github.com/clojure/core.logic), miniKanren implementation
* [core.match](https://github.com/clojure/core.match), Efficient pattern matching
* [core.rrb-vector](https://github.com/clojure/core.rrb-vector), concatenation and non-view slicing for vectors
* [data.avl](https://github.com/clojure/data.avl), sorted maps and sets with O(log n) rank queries and splits
* [test.check](https://github.com/clojure/test.check), QuickCheck style property based testing 
* [tools.reader](https://github.com/clojure/tools.reader), portable Clojure(Script) reader

## Libraries

### Dom Manipulation

* [domina](https://github.com/levand/domina), DOM utilities
* [dommy](https://github.com/Prismatic/dommy), DOM utilities
* [freactive](https://github.com/aaronc/freactive), reactive DOM library

### React Wrappers

* [om](https://github.com/omcljs/om/), React bindings and state management
* [om-tools](https://github.com/Prismatic/om-tools), Om extensions
* [reagent](https://github.com/reagent-project/reagent), React bindings
* [reagent-forms](https://github.com/yogthos/reagent-forms), Forms for Reagent
* [quiescent](https://github.com/levand/quiescent), React bindings
* [reacl](https://github.com/active-group/reacl), React bindings
* [rum](https://github.com/tonsky/rum), React bindings
* [brutha](https://github.com/weavejester/brutha) Simple ClojureScript interface to React
* [sablono](https://github.com/r0man/sablono) Hiccup style wrapper for React DOM Elements
* [cljs-react-reload](https://github.com/bhauman/cljs-react-reload) Writing reloadable React Classes

### HTML Templating

* [sablono](https://github.com/r0man/sablono), Hiccup style HTML generation for React
* [sablono-tools](https://github.com/framed-data/sablono-tools), Enlive-style selector-based templating and transformations for Sablono 
* [kioo](https://github.com/ckirkendall/kioo), Enlive style HTML generation
* [hipo](https://github.com/jeluard/hipo/), Hiccup style templating
* [enfocus](https://github.com/ckirkendall), Enlive templating for ClojureScript
* [hickory](https://github.com/davidsantiago/hickory) parses HTML into Hiccup vectors

### CSS Generation

* [garden](https://github.com/noprompt/garden), CSS generation
* [mesh](https://github.com/facjure/mesh), Responsive Grid & Typography library built on Garden

### Graphics

* [apogee](https://github.com/liebke/apogee) SVG charting
* [gamma](https://github.com/kovasb/gamma) GLSL DSL
* [quil](https://clojars.org/quil), Processing for Clojure & ClojureScript
* [thi.ng/geom](https://github.com/thi-ng/geom) Geometry primitives, mesh operations, SVG & WebGL rendering  (CLJX)
* [thi.ng/color](https://github.com/thi-ng/color) Color space conversion & manipulation (CLJX)
* [thi.ng/tweeny](https://github.com/thi-ng/tweeny) Interpolation of arbitrary nested value maps (CLJX)

### Client-side Routing

* [secretary](https://github.com/gf3/secretary), Routing
* [bidi](https://github.com/juxt/bidi), Routing
* [silk](https://github.com/DomKM/silk), Routing

### Networking

* [klozzer] (https://github.com/ashercoren/klozzer), Http Caching and File System Api with core.async
* [s3-cljs] (https://github.com/viebel/s3-cljs), aws s3 sdk wrapper
* [sente](https://github.com/ptaoussanis/sente), core.async + websockets
* [cljs-ajax](https://github.com/JulianBirch/cljs-ajax) simple Ajax client for ClojureScript
* [cljs-http](https://github.com/r0man/cljs-http) a ClojureScript HTTP library
* [happy](https://github.com/jeluard/happy) a Clojure(Script) HTTP async client library
* [clj-browserchannel](https://github.com/diligenceengine/clj-browserchannel) Real-time, bi-directional communication between ClojureScript and Clojure
* [chord](https://github.com/james-henderson/chord), core.async + WebSockets
* [matchbox](https://github.com/crisptrutski/matchbox), Firebase client for Clojure(Script)

### Data formats

* [transit-cljs](https://github.com/cognitect/transit-cljs), efficient, extensible data exchange format

### Datastores

* [datascript](https://github.com/tonsky/datascript), Datomic-like in-memory database
* [konserve](https://github.com/ghubber/konserve), KV store protocol
* [hodgepodge](https://github.com/dialelo/hodgepodge) A idiomatic interface to local and session storage
* [thi.ng/trio](http://thi.ng/trio) Non-RDF triplestores & SPARQL like query engine (CLJX)

### iOS/Android
* [Ambly](https://github.com/omcljs/ambly)
* [natal](https://github.com/dmotz/natal)
* [goby](https://github.com/mfikes/goby)

### FRP

* [reagi](https://github.com/weavejester/reagi) An FRP library for Clojure and ClojureScript
* [zelkova](https://github.com/jamesmacaulay/zelkova) Elm-style FRP for Clojure and ClojureScript
* [re-frame](https://github.com/Day8/re-frame) A Reagent Framework For Writing SPAs, in Clojurescript.

### Misc

* [purnam](https://github.com/purnam/purnam) is a clojurescript library designed to provide better clojurescript/javascript interop, testing and documentation tools to the programmer.
* [cuerdas](https://github.com/funcool/cuerdas), string manipulation
* [schema](https://github.com/prismatic/schema), Validation & contracts 
* [bardo](https://github.com/pleasetrythisathome/bardo), transitions
* [lucuma](https://github.com/jeluard/lucuma/), WebComponents
* [differ](https://github.com/Skinney/differ), data structure diffing
* [component-cljs](https://github.com/quile/component-cljs), port of Stuart Sierra's Component library
* [cats](https://github.com/niwibe/cats), Monads
* [lively](https://github.com/immoh/lively), Client-side live programming support
* [patterny](http://wilker-dev.com/patterny/), Extract imagine patterns
* [phalanges](https://github.com/spellhouse/phalanges), Keyboard events
* [keybind](https://github.com/piranha/keybind), Key bindings
* [cljs-time](https://github.com/andrewmcveigh/cljs-time), Date/time lib (almost) consistent API with clj-time
* [cljs-promises](https://github.com/jamesmacaulay/cljs-promises), Promises
* [markdown-clj](https://github.com/yogthos/markdown-clj) extensible Clojure/Script Markdown parser
* [json-html](https://github.com/yogthos/json-html) generates a DOM node with a human representation of the JSON/EDN encoded data
* [historian](https://github.com/reagent-project/historian) a drop-in atom-state-management (UNDOs!!) for your clojurescript projects
* [thi.ng/validate](https://github.com/thi-ng/validate) Schema based validation of nested data (CLJX)
* [clara](https://github.com/rbrush/clara-rules) Rete-based rule engine

### Testing

* [cljs.test](https://github.com/clojure/clojurescript/blob/master/src/main/cljs/cljs/test.cljs), a port of clojure.test built-in to the standard library
* DEPRECATED: [clojurescript.test](http://github.com/cemerick/clojurescript.test) a port of clojure.test that pre-dates the built-in version
* [clairvoyant](https://github.com/spellhouse/clairvoyant), tracing
* [purnam.test](http://purnam.github.io/purnam/#purnam-test), provides macros for testing with the karma test runner, works with async tests.
* [speclj](https://github.com/slagyr/speclj) A TDD/BDD framework for Clojure and Clojurescript, based on RSpec.

## Feedback ##

ClojureScript does not take pull requests. Please follow the links below to contribute to ClojureScript.

* [Bug Reports](http://dev.clojure.org/jira/browse/CLJS)
* [Design Docs](http://dev.clojure.org/display/design/Home)
* [Dev Mailing List](http://groups.google.com/group/clojure-dev) - membership restricted to those who have submitted a signed [Clojure CA](http://clojure.org/contributing) (Contributor Agreement)
* [ClojureScript Mailing List](http://groups.google.com/group/clojurescript)
* Become a [Contributor](http://clojure.org/contributing)

## Additional Information ##

* [[Developers]]
* [[FAQ (for JavaScript developers)]]
* [[Source Maps]]
* [[The REPL and Evaluation Environments]]