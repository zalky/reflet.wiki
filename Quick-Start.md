The first thing to note is that the three Re-frame event handlers
`reg-event-db`, `reg-event-fx`, and `reg-event-ctx` have been re-bound
in `reflet.core` and modified to support multi-model (graph and
non-graph) db operations. The Reflet handlers are drop-in replacements
for the Re-frame ones. If you prefer, you can use them selectively,
but is generally easier to just use the Reflet handlers everywhere in
your app to avoid confusion.

Additionally, `reflet.core` has short-hands for three of the most
commonly used Re-frame view functions:

- `subscribe` -> `sub`
- `dispatch` -> `disp`
- `dispatch-sync` -> `disp-sync`

These are used throughout the documentation and the Reflet example
client.

## Configuration

At minimum you need to dispatch the Reflet configuration event
_before_ any graph mutations occur, or any graph pull subscriptions
are created.

```clj
(require '[reflet.core :as f])

(f/disp-sync [::f/config])
```

See the [Configuration](Configuration.md) document for examples and
other options, like how to enable the debugger.

## Quick Start

The entry point to Reflet is the `with-ref` macro:

```clj
(require '[reflet.core :as f]
         '[reflet.interop :as i])

(defn widget
  [props]
  (f/with-ref {:cmp/uuid [widget/self]
               :js/uuid  [widget/obj]
               :el/uuid  [widget/el]
               :in       props}
    (let [state    @(f/sub [::graph-query self])
          on-click #(f/disp [::toggle self])]
      [:div {:ref (i/el! el)}
       [:button {:on-click on-click} "Toggle"]
       (when (:widget/open? state)
         ...)])))
```

This macro generates unique references that can be used as ids or
names almost anywhere in your Re-frame application. Here, we pass the
`self` reference to both the `::graph-query` subscription and the
dispatched `::toggle` event. The reference will look something like:

```clj
[:cmp/uuid #uuid "bf8cc02d-271d-4779-843c-e3829f800cb6"]
```

Both the unique attribute and the value type are configurable. There's
more about references in the [References and Application
Design](References-and-Application-Design.md) document.

In the `::toggle` event handler, the `self` reference is then used to
update the associated graph entity in the db:

```clj
(require '[reflet.core :as f]
         '[reflet.db :as db])

(f/reg-event-db ::toggle
  (fn [db [_ self]]
    (db/update-inn db [self :widget/open?] not)))
```

Specifically, this models some component local state for our widget.

Besides supporting multi-model db operations, everything about the
Reflet event handlers is the same as the Re-frame ones. They are
drop-in replacements. Interceptors, effects, and coeffects all behave
the same, and the `db` coeffect is the same old Clojurescript
map. Also all the Reflet graph mutation functions, like `update-inn`,
are functionally pure. Therefore, you can freely interleave regular
associative operations with graph ones:

```clj
(f/reg-event-db ::toggle
  (fn [db [_ self]]
    (-> db
        (db/update-inn [self :widget/open?] not)
        (assoc ::flag true))))
```

The [Multi Model DB](Multi-Model-DB.md) document describes the mutation
API in more detail.

On the query side, we define a `::graph-query` pull subscription
to return data from the graph entity referenced by `self`:

```clj
(f/reg-pull ::graph-query
  (fn [self]
    [[:widget/open?
      :widget/playing?
      {:widget/selected-items [:item/id
                               :item/description
                               :item/position]}]
     self]))
```

`reg-pull` is described in more detail in the [Graph
Queries](Graph-Queries.md) document, but the result of the query is
returned in denormalized (tree-like, rather than graph) form.

In the component we subscribe to this result just like any other
subscription:

```clj
(defn widget
  [props]
  (f/with-ref {:cmp/uuid [widget/self]
               :js/uuid  [widget/obj]
               :el/uuid  [widget/el]
               :in       props}
    (let [{:widget/keys [open? selected-items]
           :as          state} @(f/sub [::graph-query self])]
      [:div
       (when open?
         (doall
          (for [{:item/keys [id description position]
                 :as        item} selected-items]
            ...)))])))
```

As with events, all the normal subscription semantics (like caching
and disposal) still apply. Non-graph subscriptions can be used
anywhere, and they can be combined with graph ones in the subscription
signal graph:

```clj
(require '[reflet.core :as f])

(f/reg-sub ::flag
  (fn [db _]
    (get db ::flag)))

(f/reg-sub ::layer-3-sub
  (fn [[_ self]]
    [(f/sub [::graph-query self])
     (f/sub [::flag])])
  (fn [[denormalized-state flag] _]
    (combine denormalized-state flag)))
```

Thus, given an existing Re-frame application, Reflet can be integrated
with minimal, incremental effort, and deployed where the graph
data model would bring the most benefit.

Beyond the graph data model, Reflet provides some additional
tools to help with application design.

Sometimes the imperative implementation in event handlers is more
easily described by a declarative FSM spec:

```clj
(require '[reflet.fsm :as fsm])

(fsm/reg-fsm ::widget-workflow
  (fn [self other-process]
    {:ref  self
     :stop ::done
     :fsm  {nil       {[::toggle self] ::started}
            ::started {[::edit self] ::editing}
            ::editing {[::reset self] ::started
                       [::done self]  {:to       ::done
                                       :dispatch [::complete other-process]}}}}))
```

Here, we've defined an FSM that advances an entity in the db through a
set of state transitions. Normally this would be defined in a handful
of Re-frame event handlers, with some imperative logic around when and
where to transition.

The parameters `self` and `other-process` are references generated by
`with-ref`. All FSMs live as graph data in the db, and their states or
participating events can be used as inputs to other FSMs to produce
more complex, hierarchical behaviours. You can find more on FSMs in
the [Finite State Machines](Finite-State-Machines.md) document.

In addition to FSMs, stateful JS interop or DOM manipulations can be
made simpler by using references to access mutable state:

```clj
(require '["js-library" :as constructor])

(defn create-js-obj
  ;; Creates and registers a JS Object
  [{el-ref  :widget/el
    obj-ref :widget/obj}]
  (let [config #js {:config :opt}
        dom-el (i/grab el-ref)               ; Grab the DOM element
        obj    (constructor config dom-el)]  ; Construct the JS object
    (i/reg obj-ref obj)))                    ; Register the JS object for later use

;; elsewhere
(defn update-js-obj
  ;; JS Object is retrieved and updated
  [{obj-ref :widget/obj
    data    :widget/data}]
  (when some-condition
    (let [obj (i/grab obj-ref)]              ; Grab the JS object
      (.updateMethod obj data)
      ...)))
```

You can read more about Reflet's interop features in the [Mutable
State](Mutable-State.md) document.

Each of the features described in this Quick Start are described in
more detail in the feature documentation. But it is the humble
reference that connects all the facets of your application
together.

This pays dividends not in the esoteric sense of a "unified approach",
but specifically because of the way that `with-ref` allows parent
contexts to transparently extend components with respect to:

1. Resource access
2. Lifecycle management

This behaviour leads to excellent APIs and highly extensible
components. However, to see why, we need to dig a bit deeper into
references, `with-ref`, and application design.

---

**Next**: [References and Application Design](References-and-Application-Design.md)

**Home**: [Home](Home.md)
