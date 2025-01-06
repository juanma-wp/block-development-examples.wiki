> [!IMPORTANT]
> [Share your ideas](https://github.com/juanma-wp/block-development-examples/discussions/new?category=examples-ideas) for examples that should be on this repo or directly open a PR with [your new example](https://github.com/juanma-wp/block-development-examples/wiki/Adding-new-examples) taking into account the [conventions used in this repo](https://github.com/juanma-wp/block-development-examples/wiki/Conventions-for-examples).

The folder **`plugins`** contains all the plugins that register each one of the WP Block Development Examples (block and non-block examples).

The examples in this repo are listed in a table in the main `README.md` of the repo.

Most of the examples in this repo are blocks for the Block Editor and their code use [ESNext](https://developer.wordpress.org/block-editor/how-to-guides/javascript/esnext-js/) + [JSX](https://legacy.reactjs.org/docs/introducing-jsx.html) Syntax (as it's a general recommendation)

Most of the examples in this repo showcase a specific type of block that can be used in the Block Editor. Those examples that don't specifically register a block for the Block Editor are labelled with the tag [`NO-BLOCK`](https://juanma-wp.github.io/block-development-examples/?tags=no-block).

The examples using `ESNext` or `JSX` need to run a [Build process](https://github.com/juanma-wp/block-development-examples/wiki/Development#build-process) to get the final version of the block ready to use.

There are some examples in this repo that do not use ESNext or JSX Syntax and ergo don't need to run any build process. These examples are labeled with the tag [`NO-BUILD`](https://juanma-wp.github.io/block-development-examples/?tags=no-build)

## Start Guide for local development with the examples

The examples in this repo require these three steps to see them in action:

1. Install dependencies
2. Generate the build
3. Use it in a WordPress installation

The way to manage the first two steps will depend on the context in which you use this example.

### As an example inside this monorepo

You can clone this repository and check out the examples locally.

> [!WARNING]
> Check out first the [**Prerequisites**](https://github.com/juanma-wp/block-development-examples/wiki/01-Getting-Started#prerequisites) of this repo

Check the [Development > Repo Commands > Dependencies](https://github.com/juanma-wp/block-development-examples/wiki/Development#dependencies) instructions for this repo to install the dependencies of this example.

Once the dependencies are installed (a `node_modules` folder should have been created), [launch the build process](https://github.com/juanma-wp/block-development-examples/wiki/Local-Development-Guide#build-process) to get the final version of the block that can be used in WordPress.

At [WordPress Local Development Environment](https://github.com/juanma-wp/block-development-examples/wiki/Local-Development-Guide#wordpress-local-development-environment), you can learn how to quickly get your local WordPress installation to see this example.

> [!NOTE]
> Get more tips for working locally with the examples within this repo at the [Development](https://github.com/juanma-wp/block-development-examples/wiki/Local-Development-Guide) section in the Wiki.

### As an isolated example on your own WordPress installation

If you have a local WordPress installation already running, you can also place the plugin folder of the example you're interested in (through the related zip for example) inside the `plugins` folder of that installation and check the examples there.

For that, you'll need to do the following

- Remove any `node_modules` folder inside this folder
- Run `npm install` to install the dependencies
- Run `npm build` to generate the "build" version of the blocks
- Activate the plugin in your own WordPress installation

At this point, you should be able to insert the custom blocks into any post (after activating the plugin) of your WordPress installation, and see how it behaves in the frontend when published.

You can also run `npm start` from this folder to generate a development mode "build" version every time a change in the code is detected (saved) inside this folder.
