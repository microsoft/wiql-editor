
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

Packaging overrides are maintained in `extension/configs`. Both `npm run build:dev`
and `npm run build:release` also stage them in `../configs`, alongside `extension`,
for external packaging tasks that expect `<artifact-root>/configs/*.json`.
Build artifacts must retain both the `extension` and sibling `configs` directories.
The generated sibling directory is ignored by Git.

The local `npm run package:dev`, `npm run package:test`, and `npm run package:prod`
commands use `extension/configs` directly. Run these commands from `extension`.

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
