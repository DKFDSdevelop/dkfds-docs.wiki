## Introduction
This document introduces the project Det Fælles Designsystem – referred to as FDS – to new developers who are going to work on this project.
### Project introduction
FDS is divided into three repositories on Github.
- dkfds-components
- dkfds-plugins 
- dkfds-docs
#### dkfds-components
The components repo is where the core of dkfds recides. It contains CSS, Javascript, icons, and images you can include in your own project. 

If you are curious, see the docs on how: https://detfaellesdesignsystem.github.io/dkfds-docs/komigang/tiludviklere/

As someone new to FDS it would be a good idea to read through all pages on the documentation site for FDS. This way you get the same understanding as the people working with FDS in their own projects.

And if something doesn’t make sense to you, we should probably change it, so it’s understandable – because other people might have the same difficulty.

#### dkfds-plugins
The plugins repository contains styling for third party plugins like Datatables, SelectWoo, Pikaday. For each third party plugin there is a theme you can include in your own project. The themes override the original styling included with each plugin, so the projects using these plugins should still include the original css.

#### dkfds-docs
The docs project is what the documentation site is made up of. It’s a working example of how to use dkfds on a site.

Every change and update in plugins and components should be visible on this site.
#### Environments
On Det Fælles Designsystem we have 3 different environments. 
- Production
- Local
- Develop
##### Local environment
The local environment is your local version of all three projects which runs only on your own machine.
##### Production environment
Our setup of develop and production is a bit different than what you might normally be used to. Since we are using github as our hosting server, we have two github accounts:
- detfaellesdesignsystem
- DKFDSdevelop

Both accounts have all three repositories, however only detfaellesdesignsystem holds the original and therefore the production repositories.
##### Develop environment
The Github account DKFDSdevelop contains all three repositories, but they are each a fork of the repositories on the account detfaellesdesignsystem.

When developing you would need to work on these repositories, where we will then create a pull request on detfaellesdesignsystem for each project when we need to release the changes.

You would then need to setup all 6 repositories locally.
## Setting up local environment
This section describes how to set up the projects locally on your own machine.

Be aware that you need to setup both for both develop and production, so keep the repositories in a production and develop folder correspondingly.

### Get dkfds-components and dkfds-plugins set up locally
To change, update or create components for Det Fælles Deisgnsystem, you can follow this guide to get fully set up. This guide assumes that you have some prior knowledge of programming.
Install NodeJS if you do not already have it installed. 
1. Go to https://nodejs.org/en/
2. Choose the lastest LTS version
3. Complete the installation

To setup dkfds-components follow these steps:
1. Clone the repository from: https://github.com/detfaellesdesignsystem/dkfds-components
2. Open a command promt (cmd) and navigate to the project you just cloned.
3. Run “npm install”
4. Wait for installation to finish (Maybe with a few errors but usually you can ignore those)
5. Run “npm run build”
6. Done!

Do the same for the plugins library, but this time clone from here: https://github.com/detfaellesdesignsystem/dkfds-plugins.

### Get the documentation site up and running
This guide specifies how to set up the documentationsite locally on your machine. The production site can be found here: https://designsystem.dk || https://detfaellesdesignsystem.github.io/dkfds-docs/

These instructions are specifically created for windows 10 users, but other windows users can use this guide as well, only with minor changes to the steps. 

Note that you might be asked to restart your computer at some point. However, this is only needed in certain situations.
#### Downloading and Installing the Software tools
To get started with Det Fælles Designsystem different software tools need to be installed.

Here is a list of the software needed:
- Visual studio code (Or your own preferred IDE)
- Git
- Ruby
- Node Package Manager (npm)
- Bundler
- A sourcecontrol program (e.g. SourceTree, Git Extensions etc.)

Don’t worry if you think the list of software needed looks long! Most of them are only used for setup-purposes. In the end, you will only use Visual Studio Code and some SourceTree. 

The next chapters will thoroughly guide you through all the steps needed to install the software tools listed above. Hang on!

Whenever you are going through an installation setup where it is not explained what you should do at that exact window, you should simply press the “next” button and leave the settings as they are.
##### The IDE (Visual Studio Code)
_If you already have Visual Studio Code or some other preferred IDE installed on your machine, then you can skip to the next chapter._

The first thing you need to install is an IDE. An IDE (Integrated Development Environment) is a piece of software where you can see, edit and make code. In this guide, we will use the IDE called Visual Studio Code because of its simplicity.

Installation:
1. Go to the download page: https://code.visualstudio.com/download
2. Press the Windows download button and a download will begin shortly after
3. Press the downloaded file and go through the installation setup for Visual Studio Code
4. When the window Select Additional Tasks is shown make sure that the box Add to PATH (available after restart) is ticked as shown on the image, and then press the “next” button.<br />[[images/introduction/install-visualstudiocode.png]]
5. When the installation finishes, un-tick the “Launch Visual Studio Code” box and press the “Finish” button.

Congratulations! Now you have Visual Studio Code downloaded and ready for development.
##### Git
_If you already have Git installed and added to your PATH, then you can skip to the next chapter._

Git is the tool that makes you able to download the latest version of dkfds. This tool can also be used if you have made changes that you want to make public to other contributors.

Installation of Git:
1. Go to the download page: https://git-scm.com/downloads
2. Press the windows download button and a download will begin shortly after
3. Press the downloaded file and go through the installation setup for Git
5. When the window Adjusting your PATH environment is shown make sure that the box Use GIT from the Windows Command Prompt is ticked as shown on the image.<br />[[images/introduction/install-git.png]]
6.	Leave the rest of the setup as it is, and press next until the installation will begin
7.	Close installation without launching Git Bash

Congratulations! Now you have Git installed on your computer.

From now on, after each of the installations on your computer (except for SourceTree), we will check if the installed software has correctly been added to your PATH. If you don’t know what this means it is explained in the 

Troubleshooting chapter in the section: Adding a program to your PATH, however, it is not required knowledge to complete the setup.

To check if a software tool is in your PATH, we check if the command prompt can display the version number of each of the tools.

Go through the following steps to properly check if the command prompt can display the version of Git:
1. Open the Windows Command Prompt (press the windows button and write “cmd” or “command prompt”)
2. A command prompt window will open. In the command prompt copy/paste: “git --version” and press enter as shown in the image below.
3. If the console outputs: “git version [some_git_version]”, where [some_git_version] is replaced by a number (the number doesn’t need to be the exact same as shown in the image), then Git is successfully in your path and may move on to the next chapter.
4. If the console outputs: “'git' is not recognized as an internal or external command” then try the next steps
	1. Make sure that you wrote or copy/pasted the exact same command as stated above. Note that there is a space between ‘git’ and ‘--version’, and that there is two ‘-‘ after each other. If it works then continue with the next chapter.
	1. Open a new Windows Command Prompt and try again (Sometimes the command prompt needs to be reopened to get the recent changes). If it works then continue with the next chapter. 
	1. Restart your computer and try again (Sometimes the computer needs to be restarted to get the recent changes). If it works then continue with the next chapter.
	1. Jump down to the Troubleshooting chapter in the section: Adding a program to your PATH

You may now move on!
##### Ruby
Ruby and Bundler (See next chapter) are tools that we are only going to use to setup FDS. 

Installation of Ruby:
1. Go to the download page: https://rubyinstaller.org/downloads/
2. Press the link with the latest version of Ruby and the proper bit-version depending on whether you have a 64bit or 32bit machine and a download will begin shortly after
3. Press the downloaded file and go through the installation setup for Ruby
4. When the window Installation Destination and Optional Tasks is shown make sure that the box Add Ruby executables to your PATH is ticked as shown on the image. <br />[[images/introduction/install-ruby.png]]
5. Press the install button and wait for the installation to finish
6. When finished make sure that box Run ‘ridk install’ to install MSYS2 and development toolchain is ticked
7. Press finish and wait for a new command prompt window with the title RubyInstaller2 to popup. See what the window looks like below.<br />[[images/introduction/ruby-cmd.png]]
8. The newly popped up window will have three options. Press the number ‘1’ followed by enter.
9. This will trigger a new installation setup (See image below), where you simply press next until the installation begins. <br />[[images/introduction/msys2-install1.png]]
10. When the installation is done, un-tick the Run MSYS2 64bit now box, and finish the installation<br />[[images/introduction/msys2-install1.png]]<br />[[images/introduction/msys2-install2.png]]
11. Go to the RubyInstaller2 command window again, and this time press the number ‘2’ followed by enter
12. An update will begin in the command prompt where a lot text will be displayed. After some time, the update will finish. Press the number ‘3’ followed by enter to start the last installation.
13. A lot of text will be displayed once again. When the installation is done, press enter to close the command prompt window. 
Congratulations! You have now installed Ruby. 

Now we just need to check if Ruby is in your PATH. What is important to note here is that Ruby is called “gem” in the command prompt. So, whenever we want to use Ruby in the command prompt we will be using “gem” instead of “ruby”.

Go through the following steps to properly check if the command prompt can display the version of Ruby:
1. Open the Windows Command Prompt (press the windows button and write “cmd” or “command prompt”)
2. A command prompt window will open. In the command prompt copy/paste “gem -v” and press enter as shown in the image below.
3. If the console outputs: “[some_ruby_version]”, where [some_ruby_version] is replaced by a number (the number doesn’t need to be the exact same as shown in the image), then Ruby is successfully in your path and may move on to the next chapter.
4. If the console outputs: “'gem' is not recognized as an internal or external command” then try the next steps
	1. Make sure that you wrote the exact same command as stated above. Note that there is a space between ‘gem’ and ‘-v’, and that there is only one ‘-‘. If it works then continue with the next chapter.
	1. Open a new Windows Command Prompt and try again (Sometimes the command prompt needs to be reopened to get the recent changes). If it works then continue with the next chapter. 
	1. Restart your computer and try again (Sometimes the computer needs to be restarted to get the recent changes). If it works then continue with the next chapter.
	1. Jump down to the Troubleshooting chapter in the section: Adding a program to your PATH











