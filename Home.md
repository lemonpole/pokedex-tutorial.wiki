# Overview

> 📝 **NOTE**: Although not a requirement, it would be useful to have some very basic knowledge of HTML, CSS, and JavaScript before starting this tutorial.

Build a simple [Pokédex](https://www.pokemon.com/us/pokedex) using [React](https://react.dev/).

# Development Environment

Install the following tools to set up your development environment:

- [Install Git](https://git-scm.com/)
    - If you are on Windows, use [GitBash](https://gitforwindows.org/) instead.
- [Install NodeJS `18.x`](https://github.com/nvm-sh/nvm#intro) (using `nvm`)
    - Allows you to quickly install and use different versions of node via the command line.
    - If you are on Windows, run the [installation steps](https://github.com/nvm-sh/nvm#installing-and-updating) using [GitBash](https://gitforwindows.org/).
- [Install VSCode](https://code.visualstudio.com/)

# Project Set Up

Download the starter code using Git and install the [project's dependencies](https://docs.npmjs.com/using-npm-packages-in-your-projects).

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

Before diving into the code, let's walk you through some of the project dependencies that were installed during [Project Set Up](./#project-set-up).

Think of these as your "toolkit" that will help you along the way when building your Pokédex.

## React

[React](https://react.dev/) enables you to use HTML and CSS directly in your JavaScript code and is the foundation on which your Pokédex will be built upon.

React is made up of _components_. A component is a piece of the UI (user interface) that has its own logic and appearance. A component can be as small as a button, or as large as an entire page.

## TypeScript

[TypeScript](https://www.typescriptlang.org/) adds additional syntax to JavaScript to support a tighter integration with your editor.

This nifty tool will help you catch errors _before_ running any code.

Additionally, [via its VSCode integration](https://code.visualstudio.com/docs/languages/typescript#_intellisense) it even provides intelligent code completion, hover information, and signature help so that you can write code more quickly and correctly.

## GraphQL

[GraphQL](https://graphql.org/) and [Apollo](https://www.apollographql.com/docs/react/) will be used to send requests to the Pokémon API.

Using these two tools is how you will fetch the actual Pokémon data that drives your Pokédex.

## Lodash

[Lodash](https://lodash.com/) provides a collection of useful helpers and utilities to make JavaScript easier by taking the hassle out of working with arrays, numbers, objects, strings, etc.

For example, you'll be using Lodash's `random` function to fetch a random Pokémon from the API.