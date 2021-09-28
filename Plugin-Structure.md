Presto Player makes use of lerna.js to use one build system to compile the multiple packages inside divi modules, beaver builder, elementor, and event it's player components.

## Player Components
Player components are created, tested and compiled with [StencilJS](https://stenciljs.com/). This is located in the packages/components directory. This includes almost all the player functionality.

This lets us use web components to build our player, which makes things easier to test and build. It also has some additional benefits:

1. Lazy loading through javascript modules.
2. Style encapsulation through the shadow dom.
3. React integration - we compile react adaptors (@presto-player/react) that let you use our player components within gutenberg/react environments)
4. Lightweight. No frameworks are needed as a lot of heavy lifting is done through web standards.
5. Easier e2e and unit testing.

### Plyr.io
The core player functionality consists of our web components wrapped around a fork of the [plyr library](https://github.com/prestomade/plyr)

## React Adapter
You can use our player in Gutenberg/react environments by importing the @presto-player/react library. This is just a wrapper for the web components, so the web components library also needs to be included on the page.

## Admin scripts
The admin blocks and other scripts are located in the `src` folder of the plugin and utilize lerna.js to import the sub packages (@presto-player/react) for example.