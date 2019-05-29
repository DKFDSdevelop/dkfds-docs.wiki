## Introduction
This document describes the structure, files and current flow of the project dkfds-components.
## Structure
|Folder|Description|
|---|---|
|build|Untracked local folder for development purposes. You can ignore this one.|
|config|Contains gulp scripts which handles the processing of js and css files for the dist folder|
|dist|Contains css, fonts, images and javascript which can be included in projects.|
|node_modules|Folder only used locally. Is generated upon using `npm install`. Contains the packages included in your project – defined under packages.json|
|src|Contains all source files for dkfds|
|src/components|Contains nunjuck files with macros available for projects to use.|
|src/fonts|IBM Plex Sans|
|src/img|Images used in dkfds – logos, icons etc.|
|src/js|Javascript used in dkfds – is comprimized intro dkfds.js in dist folder|
|src/stylesheets|SCSS for everything in dkfds|
|src/vendor|Third party libraries – should be removed. Dkfds should not contain any third party libraries. A work in process.|
## Commands
|Command|Description|
|---|---|
|`npm run build`|Builds the css and javascript under src and copies everything needed to the dist folder.|
|`npm link`|Link dkfds-component to your local dkfds-docs project. <br /> Run this command in cmd when in the root folder of dkfds-components. Afterwards run the command npm link dkfds from the root folder of dkfds-docs. Do a npm run build afterwards to get the updated files from dkfds-components.|
|`npm publish`|Publishes the current code to npm. Only do this from the main repository in github. Follow the guide on how to publish every time.|
|`npm run release`|Creates a zip file from the newly released version. Is to be uploaded as a release on github. |

## CSS
All CSS in dkfds is generated from the SCSS files under src/stylesheets.

A user friendly structure is used in this folder, so every styling is easy to find.
## JS
Javascript ind dkfds is generated from files under src/js. No third party libraries should be included here.

## Macros
Under src/components you find the nunjucks files containing macros. The macros can be used by other projects to easily use the correct markup. We use it in dkfds-docs – see the document Documentation on: dkfds-docs for more info.

## Code guidelines
This section contains a list of guides to follow when developing on dkfds.

- Code after the modular principle
	- Example: if a font on an accordion needs to be bigger, the font needs to be documented as a single entity in dkfds.
- No third party libraries – keep JavaScript vanilla.
- Follow the 8-point baseline grid
	- https://detfaellesdesignsystem.github.io/dkfds-docs/komigang/tildesignere/sideopbygning/#baselinegrid
	- https://builttoadapt.io/8-point-grid-vertical-rhythm-90d05ad95032
- Make it easy to understand – many developers has had their hands on this project, and more are to come. Every developer does things differently, but try to keep it understandable and clean up the code and folders after yourself.
- Remember comments in your code when deemed necessary.
- Follow the structure in the code – indentations, naming conventions etc.
- Run your code through a validator (HTML5/CSS).
	- HTML: https://validator.w3.org/
	- CSS: https://jigsaw.w3.org/css-validator/
- Test on every browser, on every device (browserstack is your friend):
	- Browsers
		- Firefox
		- Chrome
		- Internet Explorer 11
		- Edge
		- Safari
	- Device/operating system
		- Windows
		- Mac
		- IOS
		- Android
- Solutions using dkfds have to comply with WCAG 2.1 level AA (As of 2019) and we should too. 
- Verify accessibility – test test test.
	- Screenreader (NVDA for free screenreader: https://www.nvaccess.org/download/)
	- Tabulator