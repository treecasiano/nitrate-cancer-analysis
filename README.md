# Nitrate Levels and Cancer Incidence Analysis

## About this Application

This app allows users to analyze the relationship between cancer incidence and nitrate levels in Wisconsin at the census tract level. It is one of two projects that satisfy requirements for the Capstone course in the University of Wisconsin-Madison's MS program in Cartography and GIS Development (a.k.a "Web Map Programming").

## Technologies Used

The core front-end libraries/frameworks include the following:

- Vue (with Vuex and Vue Router)
- Leaflet (specifically, `vue2-leaflet`, which is a Vue wrapper around the Leaflet mapping library)
- Vuetify (a Material Design Component library)
- Turf.js

## Setting up the Development Environment

_Instructions are for Linux/Unix users._

### Install Node with fnm

- If you have not done so already, install Node. The best way I've found is to use Fast Node Manager (`fnm`). See instructions at https://github.com/Schniz/fnm.
- After Node installation, run `npm install` from the root project folder.

Run the front-end server:

```bash
npm run serve
```

#### Automated Node Version Management

If you have automated Node version management set up with `fnm` (via the `--use-on-cd` shell flag), the `.node-version` or `.nvmrc` file will be read when you `cd` into the directory and your Node version will change automagically.


## Linting

Install Prettier for VS Code: https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode


