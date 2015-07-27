- HyperFrameset could run in a full-sized overlaying `<iframe>`. 
    + This would allow the document for the current URL to populate the `top` window (just like normal browsing).
    + It could make switching between "basic" and "frameset" modes simpler
    + Might allow some sort of virtualization of the "frameset" DOM
    + Might mean line numbers in scripting errors in frameset actually line up.

- easier to switch off HyperFrameset (go into "basic" mode). Perhaps something like Turbolinks

- bookmarklet for configuring user options

- `httpProxy` cache-control (see ServiceWorker)

- `predictnavigation` or similar events

- `httpProxy` caching for `predictnavigation`

- `setActiveStylesheet()`. See http://alistapart.com/article/alternate

- same-page links aren't handled

- forwards / back doesn't seem robust

- bfcache + scroll restore

- prefetching from `config.js` or speculative fetching from examining frameset markup

- `submit` handling for `POST`, `PUT`, etc

- modal and non-modal dialogs

- declarative format for converting navigation requests to target frame(s) name. This will replace / augment `lookup()` definitions.

- more complex changesets for navigation requests. e.g. multiple targets and even multiple URLs

- `<hf-frame>` disabling while `hidden` is shoddy

- no `@src` `<hf-frame>`s should be replaced by `<hf-panel>` or something else

- use frameset document namespaces for Hazard Templates

- frame transition animations

- frame transition callbacks

- more error handling

- scoped stylesheets for `<hf-frame>`

- binding (DOMSprockets?) sets for `<hf-frame>`

- enteredState / leftState notifications aren't always timed right

- enteredState / leftState need more info, especially oldURL / newURL

- Hazard expression filters shouldn't be plain JS. See AngularJS filters.

- Auto DOM monitoring (implemented in DOMSprockets) makes some operations expensive. It should be called manually.
    + node moved handling (table sorting, etc)
    + DOM fixups

