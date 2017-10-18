- https://www.solitr.com/blog/2014/02/broccoli-first-release/
- https://twitter.com/tomdale/status/919894714211500033

# Concerns
- 1-to-1 file transforms
- n-to-1 file bundlers (maybe multiple whole trees, like handling PATH)
- n-to-m code splitters
- are linters a different thing that just validate/show messages? Or do they just generate some report file, and/or write directly to stdout or use this.ui or something?
- various sources - filesystem, network, generated
- accessing things like timestamps
- caching
- build invalidation/partial recompilation
  - broccoli says its too complicated, just have plugins do their own caching
  - maybe we could do pull-based references like glimmer/di?
- sourcemaps
- performance by not writing to disk
- writing to disk when necessary (file timestamps, pass to external tool)
- easy toolboxes (create-react-app, https://youtu.be/G39lKaONAlA?t=22m22s, ember-cli build/serve is like an awkwardly-hardcoded toolbox but maybe important for addon api reasons)
- testing, debugging, feedback
- plugin composition
- a way for plugins to specify preconditions? "ES6 module code", "final step"
- envision the ecosystem
  - Example plugins
  - Example toolboxes
  - Example app composition/config
  - Build flow development & feedback
  - Plugin development & feedback
- targets, like ember-cli



# Ed's thoughts
- APIs should be about saying what you need, so implementation can tune & iterate a lot internally
- Webpack & babel both expose too much power to plugins. This means
  1. It's a mess that's hard to reason about
  2. Core is constrained by the ecosystem, and can't make large changes to the internals
- Ember-cli still exposes too much
  - treeFor hooks are more powerful than necessary
  - Look at top 100 ember-cli addons, what do they _actually_ do? Can we expose better extension points for just those operations?
- Broccoli is actually a great low-level construct
  - It's good at constructing dependency trees and invalidating them
  - It does file watching in its weird way, because it's expensive, and you want a smart global thing handling it
- Consider http2. Ideal bundle sizes are very different now.