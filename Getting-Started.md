This `block-development-examples` repo is a monorepo multipackage because it contains several packages (examples) and is prepared to manage them collectively. To get up and running with it, you will need to make sure that you have installed the prerequisites.

## Prerequisites

- [NVM](https://github.com/nvm-sh/nvm#installing-and-updating) - While you can always install Node through other means, we recommend using NVM to ensure you're aligned with the version used by our development teams. This repository contains [an `.nvmrc` file](.nvmrc) which helps ensure you are using the correct version of Node.
- [PNPM](https://pnpm.io/installation) - This monorepo utilizes PNPM to manage project dependencies and run various scripts involved in building and testing projects. You can easily install it with `npm i -g pnpm`.

## Quick Start Guide with the repo

After [cloning this repo](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository) and entering into this project's folder (`cd block-development-examples`), do the following from the root of the project:

```bash
# Set your Node version to the right one for this project (as defined on .nvmrc)
nvm use
# Install the dependencies for all of the plugins
pnpm install
# Launch a build process for all of the plugins in the monorepo
pnpm run build
```

At this point you are now ready to begin developing and testing the examples.

### See the examples in action

To see the examples in action, you have the following options:

- Click on the Live Demo icon ![](https://raw.githubusercontent.com/WordPress/block-development-examples/refs/heads/trunk/_assets/icon-wp.svg) (from the [list of examples](https://github.com/WordPress/block-development-examples) table) to see a [playground](https://developer.wordpress.org/playground/)-powered live demo of the example.
- Use your own WordPress installation to install the plugin (that can be downloaded as a `.zip` from the 📦 icon of the example you're interested in the [list of examples](https://github.com/WordPress/block-development-examples) table).
- Run `npm run env:start` from the root folder to use [`wp-env`](https://github.com/WordPress/block-development-examples/wiki/Local-Development-Guide#wordpress-local-development-environment) to get a local development environment with the examples set in `.wp-env.json`
- Run `pnpm -- wp-env start` from any plugin folder to use [`wp-env`](https://github.com/WordPress/block-development-examples/wiki/Local-Development-Guide#wordpress-local-development-environment) to get a local development environment with that example
- Run `npx @wp-now/wp-now start` from any plugin folder to use [`wp-now`](https://github.com/WordPress/playground-tools/tree/trunk/packages/wp-now) to quickly launch a WordPress installation with that specific plugin installed.
- Copy the plugins folders for the examples plugins you're interested in under the `plugins` folder of your own WordPress installation.

> [!NOTE]
> Check out the [**Development Guide**](https://github.com/WordPress/block-development-examples/wiki/Local-Development-Guide) for a more comprehensive look at working in this repository.
