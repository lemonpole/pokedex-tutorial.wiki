# Overview

Build a simple [Pokédex](https://www.pokemon.com/us/pokedex) using ReactJS.

# Getting Started

## Development Environment

Before diving into the code, the following tools must be installed to set up your development environment:

- [Install Node 18.x](https://github.com/nvm-sh/nvm) (using `nvm`)
- [Install Git](https://git-scm.com/)
- [Install VSCode](https://code.visualstudio.com/)

## Project Set Up

Next up is cloning the repository and installing project dependencies.

```bash
git clone https://github.com/lemonpole/pokedex-tutorial.git --branch v1.0.0
cd pokedex-tutorial
npm install
```

An explanation of some of the key dependencies that got installed is below:

- [ReactJS](https://react.dev/)
    - Create HTML components directly in JavaScript.
- [Typescript](https://www.typescriptlang.org/)
    - Adds additional syntax to JavaScript to support a tighter integration with your editor.
- [GraphQL](https://graphql.org/)/[URQL](https://formidable.com/open-source/urql/docs/)
    - Sends requests to the Pokémon API.

## Configuring Prettier

This project uses [`Prettier`](https://prettier.io/), an opinionated code formatter, to enforce a consistent coding style.

There is a Visual Studio Code extension that enables auto-formatting whenever making changes to a file.

- [Installation](https://github.com/prettier/prettier-vscode#installation)
- [Set as Default Formatter](https://github.com/prettier/prettier-vscode#default-formatter)
- [Enable Format on Save](https://github.com/prettier/prettier-vscode#format-on-save)

# Version 1.0

## (Lesson 1) Display Umbreon Pokedex

- Fetch umbreon from the API
- Show a loading indicator while it's downloading
- Show Pokedex entry (name and sprite)


## (Lesson 2) Display Random Pokemon (1st Gen) Pokedex

- Lesson 4: Generate a random id between 1-150 for first Gen Pokemon
- Lesson 5: Fetch that chosen id's pokedex information


# Version 2.0

## (Lesson 1) Sprucen up the design

- Give it a background color or background image.
- Wrap the content in a "Card"-like component.


## (Lesson 2) Show the pokemon's picture

- Show the pokemon image from the official pokedex page. (leftpad nums. e.g.: 001, 002, etc)
- Add a header and give it a background color. Add optional things like shadow, font color, etc.


## (Lesson 3) Add a "Reload" button

- Make it look pretty


# Version 3.0

## (Lesson 1) Show loading spinner

- Create our own `<PokedexEntry />` component and transform the data coming in from several api endpoints into one the view recognizes and renders.
- Consider that there several different async actions going off while gathering the pokemon's pokedex entry. Things like its evolution chain, portrait image, and sprites.
- Wait for *all* to complete and then show the view.
- While data is being gathered show a neat little loading icon.


## (Lesson 2) Disable button while loading

- In order for the parent component to know when the pokedex is done "loading" it can pass in a "onLoadingChange" prop.


# Version 4.0

## (Lesson 1) Show Pokedex entry details

- Show sprites from evolution line with names underneath
- Weaknesses and strengths
- Change favicon to current pokemon's sprite


## (Lesson 2) Progressive loading

- Replace the loading icon with a recent web trend: progressive loading!
- Show placeholders for what the final view will look like. Then load things as they come in.
- Ease the user into the app instead of the jarring transition from a loading state to a completed state.