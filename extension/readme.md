
### Structure ###

```
/scripts                        - Typescript code for extension
/img                            - Image assets for extension and description
/typings                        - Typescript typings
/configs                        - Environment-specific packaging overrides

details.md                      - Description to be shown in marketplace   
index.html                      - Main entry point
azure-devops-extension.json     - Extension manifest
```

Packaging overrides live inside `extension` so build artifacts containing only
this directory also include the configs needed by `npm run package:dev`,
`npm run package:test`, and `npm run package:prod`. Run these commands from
`extension`.

### Usage ###

1. Clone the repository
1. `npm install` to install required local dependencies
2. `npm install -g typings tfx-cli`
2. `npm run package-dev` to build and package the application

#### Grunt ####

Three basic `grunt` tasks are defined:

* `build` - Compiles TS files in `scripts` folder
* `package-dev` - Builds the development version of the vsix package
* `package-release` - Builds the release version of the vsix package


#### VS Code ####

The included `.vscode` config allows you to open and build the project using [VS Code](https://code.visualstudio.com/).
