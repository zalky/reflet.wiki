
Reflet configuration is fairly straight forward. A fully functioning
system, minus the debugger, can be configured in a single event.

At minimum this event must provide the Reflet graph db with a set of
unique attributes (see the [[References and Application Design]] and
the [[Multi Model DB]] documents to see what unique attributes are and
how they are used).

Reflet already provides an event handler that does this,
`:reflet.core/config`. This handler also exposes some other
configuration options. This event _must_ be processed before any graph
db operations occur, or any graph pull subscriptions are created.

A typical hot-reloadable development setup might look like:

```clj
(ns my.client
  (:require [my.client.ui :as ui]
            [re-frame.core :as f*]
            [reagent.dom :as dom]
            [reflet.core :as f]))

(defn render!
  "Called on each hot reload."
  []
  (f*/clear-subscription-cache!)
  (some->> "container"
           (.getElementById js/document)
           (dom/render [ui/app])))

(defn init!
  "Called only once on application start."
  []
  (f/disp-sync [::f/config])          ; <- config only happens once, must be synchronous!
  (render!))                          ; <- then the application runs
```

The key is the `(f/disp-sync [::f/config])` call. This is all you need
to get started.

## More Options

If you need something beyond the default options, you can pass a
config map to the Reflet `::f/config` event:

```clj
(f/disp-sync [::f/config
              {:id-attrs         #{:kr.domain/uuid :system/uuid :view/uuid}
               :dispatch         [:some-other-config-event]
               :trace-queue-size 100}])

```

The currently available options are:

- **`:id-attrs`**: _[optional]_ A set of unique id attributes that
  configure the graph db. The graph db will not work without one. A
  default set is provided by `reflet.db/default-unique-attributes`. If
  the debugger is enabled, this default set will always be included to
  support the debugger implementation, in addition to any you define
  using this option.

- **`:dispatch`**: _[optional]_ Dispatches an asynchronous event
  immediately after configuration

- **`:pull-fn`**: _[optional]_ A function that replaces the default
  pull implementation. This can be a bit involved, in that you need to
  take the time to understand the input and output contract of
  `reflet.db/default-pull-impl`, as explained in that function's doc
  string. But as long as you fulfill this contract you can swap out
  the entire query parsing engine, and everything about Reflet should
  continue to work: from the graph db, to the event-sourced,
  reactive pull queries, to the FSMs, and even the debugger. For
  example, you could drop in a query engine for GraphQL, or modify the
  query DSL already implemented by Reflet.

- **`:trace-queue-size`**: _[optional]_ Sets the number of traces
  captured by the debugger panels, default is 50

- **`:debug-hotkey`**: _[optional]_ Sets the debugger hotkey
  character, which when combined with Ctrl, toggles the debugger
  `with-ref` marks. Default is `\j`, which means you would press
  `Ctrl + J` to toggle the debugger overlay.

Of course you can define your own configuration handler in place of
`:reflet.core/config`, however _at minimum_ it must configure the db
with a set of unique attributes:

```clj
(require '[reflet.db :as db])

(f/reg-event-db ::config-default
  ;; Configured with the default set of unique attributes defined
  ;; in reflet.db/default-unique-attributes
  (fn [db _]
    (db/new-db db)))

;; or

(f/reg-event-db ::config
  ;; Configured with a custom set of unique attributes
  (fn [db _]
    (db/new-db db #{:kr.domain/uuid :system/uuid :view/uuid :js/uuid}))
```

### Development and Production Builds

The example client extends the basic example described in this
document to generate two builds:

1. Development build: contains Reflet debugger and Re-frame-10x
2. Production build: no debugger or Re-frame-10x

The relevant files would be:

- [`client_dev.cljs`](https://github.com/zalky/reflet/blob/main/client/clojure/reflet/client_dev.cljs)
- [`client.cljs`](https://github.com/zalky/reflet/blob/main/client/clojure/reflet/client.cljs)
- [`shadow-cljs.edn`](https://github.com/zalky/reflet/blob/main/shadow-cljs.edn)

### SLF4J Warnings

This is not specific to Reflet, but depending on the version of
Re-frame you are using, you might see these SLF4J warnings.

```sh
SLF4J: Failed to load class "org.slf4j.impl.StaticLoggerBinder".
SLF4J: Defaulting to no-operation (NOP) logger implementation
SLF4J: See http://www.slf4j.org/codes.html#StaticLoggerBinder for further details.
```

This is due to Re-frame's transient dependency on
`org.clojure/tools.logging`. They are harmless, but if you'd like to
suppress them all you have to do is explicitly include a SLF4J binding
in your dependencies, for example:

```clj
{org.slf4j/slf4j-nop {:mvn/version "2.0.6"}}
```

## Debugger

The debugger is not included in the application target by default. To
use it, there are two steps:

1. Include the `reflet.debug.preload` namespace in your build
   configuration.

2. Call the debugger render method to mount it to the DOM.

Note: the debugger implementation uses the default set of unique
attributes in `reflet.db/default-unique-attributes`. If you have the
debugger enabled, it will always ensure these are included in addition
to any you may have defined.

### Preload Namespace

If you're using [shadow-cljs](https://github.com/thheller/shadow-cljs)
you can load the preload namespace similar to the Reflet example
client:

```clj
{:builds {:dev {...
                :devtools {...
                           :preloads [reflet.debug.preload]} ; <- here!
                ...}}}
```

See the example client's
[`shadow-cljs.edn`](https://github.com/zalky/reflet/blob/main/shadow-cljs.edn)
file for both development and production configurations.

If you're using
[lein-cljsbuild](https://github.com/emezeske/lein-cljsbuild), you
might do something like:

```clj
{:profiles 
 {:dev
  {:cljsbuild
   {:builds
    [{:id           "dev"
      :source-paths ["src" "dev"]
      :compiler     {...
                     :preloads [reflet.debug.preload]
                     :main     "my.client"}}]}}}}
```

Or with [figwheel-main](https://github.com/bhauman/figwheel-main):

```clj
{:main     "my.client"
 :preloads [reflet.debug.preload]
 ...**
 ```

Ultimately, each build framework has its own way of including preload
namespaces. Read their respective documentations to learn how.

### Render the Debugger

Beyond the preload, you also have to mount the debugger onto the
DOM. **Specifically this needs to happen _after_ any call to
`(re-frame.core/clear-subscription-cache!)`**. So the hot-reloadable
setup above could be modified like so:

```clj
(ns my.client
  (:require [my.client.ui :as ui]
            [re-frame.core :as f*]
            [reagent.dom :as dom]
            [reflet.core :as f]
            [reflet.debug.ui :as debug]))

(defn render!
  "Called on each hot reload."
  []
  (f*/clear-subscription-cache!)
  (debug/render!)                            ; Call after sub cache is cleared
  (some->> "container"
           (.getElementById js/document)
           (dom/render [ui/app])))

(defn init!
  "Called only once on application start."
  []
  (f/disp-sync [::f/config])          ; <- config only happens once, must be synchronous!
  (render!))                          ; <- then the application runs
```

## React Peer Dependency <a name="react"></a>

Like Re-frame itself, Reflet considers React a peer dependency, which
means you need to make sure it is available. There are generally two
ways to do this.

Either via `npm` and
[shadow-cljs](https://github.com/thheller/shadow-cljs):

```sh
npm install react@17.0.2 react-dom@17.0.2
```

Or by adding CLJSJS React packages to your project:

```sh
[cljsjs/react "17.0.2-0"]
[cljsjs/react-dom "17.0.2-0"]
```

### React 18

Everything about Reflet is compatible with React 18. Unrelated to
Reflet, there are a couple of [upstream
workarounds](https://github.com/reagent-project/reagent/issues/579)
that you may need to use to get the new `createRoot` approach to work
with hot reloading. You can include the following revision of Reflet
in your `deps.edn` to try it out:

```clj
{:deps {io.zalky/reflet {:git/url "https://github.com/zalky/reflet.git"
                         :git/sha "e67d4f8804c109868469d6e81ecd7184cf707575"}}
```

---

**Next**: [[References and Application Design]]

**Home**: [[Home]]
