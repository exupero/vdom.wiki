The primary interface for vdom is the `renderer` function in `vdom.core`. Call it with a DOM element to get a function that renders a tree of Clojure data into HTML within that element.

For example,

```clojure
(let [render (vdom.core/renderer js/document.body)]
  (render [:div {} "Hello, world"]))
```

To update the HTML, call the render function again with new data.

Rendering works well with core.async channels and goroutines. For instance, assuming you have a channel called `ui` on which UI data trees are passed, the following updates the HTML every time there's a new UI state.

```clojure
(let [render (vdom.core/renderer js/document.body)]
  (go-loop []
    (render (<! ui))))
```