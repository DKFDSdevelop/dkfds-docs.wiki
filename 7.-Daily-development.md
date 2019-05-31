## Introduction
This document describes the steps and commands for everyday development on FDS.
## Commands
This section lists the commands used on each of the three projects.
### dkfds-docs
|Command |Description|
|--------|-----------|
|`npm start`|Start local instance of docs site. Site can be viewed from http://127.0.0.1:4000/|
|`npm run build`|Builds scss and js files and places them in assets folder.|
|`npm run dev-build`|Builds scss and js files and places them in assets folder – code is not minimized. This command is good when it comes to debugging.|
|`gulp html`|Generates new example files.|
|`npm run publish`|Copies files from _site into docs folder. The docs folder contains the entire site that is shown in Github pages.|
|`node puppeteer.js`|Generates new pdfs and screenshots.|
|`node example-dumps.js`|Generates new images under dkfds-docs/eksempler/.|
|`npm run release`|Creates a zip file of the entire docs site to be uploaded as an attachment in a release in Github.|
|`npm link dkfds`|Links local instance of dkfds-components to your dkfds-docs project. It overrides the npm version.|
|`npm link dkfds-plugins`|Links local instance of dkfds-plugins to your dkfds-docs project. It overrides the npm version.|
### dkfds-components
|Command |Description|
|--------|-----------|
|`npm run build`|Builds scss and js files and places them in dist folder.|
|`npm publish`|Creates a new release in npm. Remember to update versionnumber in package.json.|
|`npm link`|Readies the project to be linked to dkfds-docs. Related to `npm link dkfds` in dkfds-docs.|
### dkfds-plugins
|Command |Description|
|--------|-----------|
|`npm run build`|Builds scss and places them in dist folder.|
|`npm publish`|Creates a new release in npm. Remember to update versionnumber in package.json.|
|`npm link`|Readies the project to be linked to dkfds-docs. Related to `npm link dkfds-plugins` in dkfds-docs.|

## Starting up locally
1. Open cmd and navigate to dkfds-docs
2. Run the command `npm start` to start the docs site up locally
3. Open three new cmd and navigate to dkfds-docs, dkfds-components and dkfds-plugins
## Changing something in dkfds-components and dkfds-plugins
When you change something in dkfds-components or dkfds-plugins run the command `npm run build`.
Afterwards run the command `npm run build` from the root of dkfds-docs to get the changes into the docs site to test.
## Generate new example images
1.	Open cmd and navigate to dkfds-docs
2.	Run the command `node example-dumps.js`
3.	The files should be updated now – check the site and commit+push the changes.
## Link projects
In order to work locally between project you would need to link the project together in order to see the changes locally. Sometimes these links break and you have to create them again.
### Link dkfds-components to dkfds-docs locally
1. Open cmd and navigate to the root folder of dkfds-components project
1. Run command `npm link`.
1. Open a cmd and navigate to the root folder of the documentation project
1. Run the command `npm link dkfds`
1. Validate that it worked by looking in the node_modules folder, the dkfds folder should be a shortcut.
### Link dkfds-plugins to dkfds-docs locally
1. Open a cmd and navigate to the root folder of dkfds-plugins project
1. Run command `npm link`. 
1. Open a cmd and navigate to the root folder of the documentation project
1. Run the command `npm link dkfds-plugins`
1. Validate that it worked by looking in the node_modules folder, the dkfds-plugins folder should be a shortcut.


