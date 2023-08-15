# Overview

Build a simple [Pokédex](https://www.pokemon.com/us/pokedex) using ReactJS.

This tutorial does not assume any existing knowledge of the tools used in setting up the project and building the Pokédex. However, it would be beneficial to have some very basic knowledge of HTML, CSS, and JavaScript.

# Development Environment

Before diving into the code, the following tools must be installed in order to set up your development environment:

- [Install Node 18.x](https://github.com/nvm-sh/nvm) (using `nvm`)
- [Install Git](https://git-scm.com/)
- [Install VSCode](https://code.visualstudio.com/)

# Project Set Up

Next up is downloading the starter code using Git and installing the [project's dependencies](https://docs.npmjs.com/using-npm-packages-in-your-projects).

```bash
git clone https://github.com/lemonpole/pokedex-tutorial.git --branch v1.0.0
cd pokedex-tutorial
npm install
```

# Configuring Prettier

This project uses [`Prettier`](https://prettier.io/), an opinionated code formatter, to enforce a consistent coding style.

There is a Visual Studio Code extension that enables auto-formatting whenever making changes to a file.

- [Installation](https://github.com/prettier/prettier-vscode#installation)
- [Set as Default Formatter](https://github.com/prettier/prettier-vscode#default-formatter)
- [Enable Format on Save](https://github.com/prettier/prettier-vscode#format-on-save)

# Introducing your Toolkit

Almost ready to start coding away.

Let's walk through some of the dependencies that got installed when setting up your project.

Think of these as your "toolkit" that will help you along the way when building your very first Pokédex.

## ReactJS

First up, is [ReactJS](https://react.dev/). This nifty tool will allow you to use HTML directly in your JavaScript code and is the foundation on which your Pokédex will be built upon.

React apps are made out of _components_. A component is a piece of the UI (user interface) that has its own logic and appearance. A component can be as small as a button, or as large as an entire page.

## TypeScript

[TypeScript](https://www.typescriptlang.org/) adds additional syntax to JavaScript to support a tighter integration with your editor.

This tool will help you catch errors _before_ running any code and [via its VSCode integration](https://code.visualstudio.com/docs/languages/typescript#_intellisense) even provides intelligent code completion, hover information, and signature help so that you can write code more quickly and correctly.

## GraphQL and URQL

[GraphQL](https://graphql.org/) and [URQL](https://formidable.com/open-source/urql/docs/) will allow you to send requests to the Pokémon API.

This is what will allow you to get the actual Pokédex data that ReactJS will display as React Components.