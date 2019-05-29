## Introduction
This document describes the processes when developing, testing af releasing new versions on dkfds.
## Development
Development is done by committing changes to the forked repositories owned by the GitHub account DKFDSdevelop.
- https://github.com/DKFDSdevelop/dkfds-docs
- https://github.com/DKFDSdevelop/dkfds-components
- https://github.com/DKFDSdevelop/dkfds-plugins

Changes ready for testing is committed and pushed, and can then be reviewed here: https://dkfdsdevelop.github.io/dkfds-docs/

## Deploying to GitHub Pages
Follow these steps in order to commit your changes and update GitHub Pages.
1. Open cmd and navigate to your local DKFDSdevelop/dkfds-docs project.
1. Run the command: `npm run build` – wait for it to finish.
1. Run the command: `npm run publish` – wait for it to finish.
1. Check your unstaged files with `git status`.
1. If everything matches – `run git add --all` to stage your changes.
1. Commit your files: `git commit -m “Your commit message”`.
1. Run command: `git push`.
1. Wait a minute or two and then check your changes on https://dkfdsdevelop.github.io/dkfds-docs/
## Testing
The docs site functions as both a documentation site – but also a testing site for ourselves. The entire site is built with dkfds and dkfds-plugins. So every change should be visible on the docs site too. It’s an example in itself.
### Mastertest
Other than the docs site we have the mastertest page (https://dkfdsdevelop.github.io/dkfds-docs/mastertest), where every component is visible on a single page – it’s a little heavy, so performance is not tested here. 

This page is used to test every component with browserstack using the browsers and devices below.

Browsers we support include:
- Chrome
- Safari
- Firefox
- Edge
- Internet Explorer 11

Devices we support:
- Windows
- Mac
- IOS (iPhone, iPad)
- Android
### Accessibility testing
Accessibility testing include the following:
- Test the flow of the site using a screen reader (NVDA is free – but in english).
- Test the flow of the site with a tabulator (Tab through the page – can you do everything on the page without a mouse?)
- Test the flow of the site with screenreader AND tabulator. Some screenreaders mess with tab when active.
- Is WCAG 2.1 level AA (as of 2019) upheld? Contrast colors etc?

## Releasing a new version of dkfds and dkfds-plugins
After each sprint we make a new release of dkfds and dkfds-plugins. The two projects should always follow eachother in versionnumber even when there has been no changes to dkfds-plugins. This way developers using the packages always know which versions match between the two packages, since they are meant to be used together.

Releasing a new version is done from the main github repository (detfaellesdesignsystem), thus we need to get our changes from DKFDSdevelop to the original forked repositories (detfaellesdesignsystem). It’s good practice to test everything once the changes has been merged with the original repos.

### Merge with original fork (Pull request)
In order to get your changes from DKFDSdevelop into detfaellesdesignsystem you need to create a pull request in GitHub.

A pull request merge changes from one forked project into another – in this case from our forked DKFDSdevelop into our original account - detfaellesdesignsystem. You can see it as a develop and production environment.
1. Go to https://github.com/detfaellesdesignsystem/dkfds-components.
1. Log in as detfaellesdesignsystem.
1. Click on the button “New pull request”.<br/>[[images/processes/new-pull-request-btn.png]]
1. Set base repository as detfaellesdesignsystem/dkfds-components.
1. Set head repository as DKFDSdevelop/dkfds-components<br />[[images/processes/compare-changes-pullrequest.png]]
1. Click Create pull request<br />[[images/processes/create-pull-request-btn.png]]
1. Enter a merge comment – For example, which sprint(s) is contained in this merge. <br />[[images/processes/pullrequest-merge-message.png]]
1. Check the commits, and finish the pull request by clicking Merge pull request.<br />[[images/processes/merge-pull-request.png]]
1. Click Confirm merge.<br />[[images/processes/confirm-merge.png]]
1. Pull the changes down locally.
     1. Open a cmd and navigate to your detfaellesdesignsystem/dkfds-components folder.
     1. Run the command `git pull`.
     1. Run the command `npm run build`.

Do the same for https://github.com/detfaellesdesignsystem/dkfds-plugins and https://github.com/detfaellesdesignsystem/dkfds-docs - in that order.

#### Check your merge locally and publish to Github pages
1. After merging your changes into the repositories with pull request, pull the changes down to your local repositories with the command `git pull`.
1. Be sure that the projects are linked with `npm link` (See the document Intro to development for FDS, section 2.4).
1. Run cmd command `npm run build` on dkfds-components and dkfds-plugins.
1. When done run cmd command `npm run build` on dkfds-docs.
1. Run `gulp html` on dkfds-docs.
1. Wait for the changes to be regenerated and check your local version of the docs site and verify the changes are present.
1. Run `npm run build` again and then `npm run publish`.
1. Commit and push the changes in every project.
1. Check the changes on https://detfaellesdesignsystem.github.io/dkfds-docs/
### Release to npm
#### dkfds-components
1. Change the versionnumber in packages.json. See https://detfaellesdesignsystem.github.io/dkfds-docs/omdesignsystemet/releases/ for semantic versioning. <br />[[images/processes/version.png]]
1. Run cmd command `npm run build` from the root folder of dkfds-components.
1. Run cmd as administrator.
1. Verify you are logged into npm as detfaellesdesignsystem with command `npm whoami`.
1. Run command `npm publish`.
1. Verify the package number on npm has updated. https://www.npmjs.com/package/dkfds.
#### dkfds-plugins
7. Change the versionnumber in packages.json – should be the same as dkfds.<br />[[images/processes/version-plugins.png]]
8. Run cmd command `npm run build` from the root folder of dkfds-plugins.
9. Run cmd as administrator.
10. Verify you are logged into npm as detfaellesdesignsystem with command `npm whoami`.
11. Run command `npm publish`.
12. Verify the package number on npm has updated. https://www.npmjs.com/package/dkfds-plugins.

### Create release in github
Some projects use dkfds with NodeJS which is by far the easiest way, but some projects does not use NodeJS, so they would need to copy the files into their project. For that, they need to download the files.

To get the stable and correct files corresponding to a specific version they need to download the zip file attached to each release under https://github.com/detfaellesdesignsystem/dkfds-components/releases.

When creating each release, you need to create a new release post on Github too with the zip file attached.

This is how to do it:
1. First we need to create the zip file. Open cmd and navigate to your detfaellesdesignsystem/dkfds-components folder
2. Run the command `npm run release`
3. A zip file is created under the dist folder of your project folder.
4. Open https://github.com/detfaellesdesignsystem/dkfds-components/releases and click on Draft new release<br />[[images/processes/releases.png]]
5. Tag version contains the version number
6. Title contains the versionnumber in the format v4.0.1.
7. Enter the release notes for this release. The release notes should match the ones on the docs site. See the section Update releasenotes to see what to and what not to add.
8. Attach the generated zip file corresponding to the version you are creating a release for.<br />[[images/processes/release-attachment.png]]
9. Click Publish release.<br />[[images/processes/publish-release-btn.png]]

### Update releasenotes
When a new release has been made, the release notes on the docs site should be updated so the new version is listed.

Only add changes that was done to dkfds-components and dkfds-plugins, and if some guidelines or markup on the docs site was changed. Be sure to mark changes with the badges change or breaking change so developers know they need to be aware of these changes.

### Generate pdfs of new version on docs site
After each release pdfs of the docs site are created in order to document each version and the guidelines at the time. The projects using dkfds might need to be approved, and they probably won’t use the latest version, so we need to document each version, so the approver of the projects has something to reference.

1. Be sure you have the following folders in the root folder of your local dkfds-docs project
pdf > screenshots.
1. Open cmd and navigate to dkfds-docs project.
1. Run the command `node puppeteer.js`
1. Zip the entire contents of the pdf folder – follow the naming convention: versionnumber-dkfds-docs.zip (fx. 4.1.0-dkfds-docs.zip).
1. Upload the file to Confluence: http://confluence/pages/viewpage.action?pageId=52432656.

### Sync with develop
On occation you might have to change something directly in the main repos (detfallesdesignsystem) – but when you do this, develop and the main repos is no longer in sync, and that might mess up your future changes and merges.

To sync develop with the main repos you would have to pull the changes into develop:

1. Open cmd and navigate to your local DKFDSdevel/dkfds-docs project.
2. Commit or stash your changes.
3. Run the command `git fetch upstream`
    1.If it fails run the command: `git remote add upstream https://github.com/detfaellesdesignsystem/dkfds-components.git`
4. Run the command `git pull upstream master`
5. Do the same for dkfds-components and dkfds-plugins if they have changes. The path should be changed according to project.



