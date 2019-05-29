## Introduction
This document introduces the project Det Fælles Designsystem – referred to as FDS – to new developers who are going to work on this project.
### Repositories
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
### Environments
On Det Fælles Designsystem we have 3 different environments. 
- Production
- Local
- Develop
#### Local environment
The local environment is your local version of all three projects which runs only on your own machine.
##### Production environment
Our setup of develop and production is a bit different than what you might normally be used to. Since we are using github as our hosting server, we have two github accounts:
- detfaellesdesignsystem
- DKFDSdevelop

Both accounts have all three repositories, however only detfaellesdesignsystem holds the original and therefore the production repositories.
#### Develop environment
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
#### Installing the IDE (Visual Studio Code)
_If you already have Visual Studio Code or some other preferred IDE installed on your machine, then you can skip to the next chapter._

The first thing you need to install is an IDE. An IDE (Integrated Development Environment) is a piece of software where you can see, edit and make code. In this guide, we will use the IDE called Visual Studio Code because of its simplicity.

Installation:
1. Go to the download page: https://code.visualstudio.com/download
2. Press the Windows download button and a download will begin shortly after
3. Press the downloaded file and go through the installation setup for Visual Studio Code
4. When the window Select Additional Tasks is shown make sure that the box Add to PATH (available after restart) is ticked as shown on the image, and then press the “next” button.<br />[[images/introduction/install-visualstudiocode.png]]
5. When the installation finishes, un-tick the “Launch Visual Studio Code” box and press the “Finish” button.

Congratulations! Now you have Visual Studio Code downloaded and ready for development.
#### Installing git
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

Troubleshooting chapter in the section: <a href="#adding-a-program-to-your-path">Adding a program to your PATH</a>, however, it is not required knowledge to complete the setup.

To check if a software tool is in your PATH, we check if the command prompt can display the version number of each of the tools.

Go through the following steps to properly check if the command prompt can display the version of Git:
1. Open the Windows Command Prompt (press the windows button and write “cmd” or “command prompt”)
2. A command prompt window will open. In the command prompt copy/paste: “git --version” and press enter as shown in the image below.
3. If the console outputs: “git version [some_git_version]”, where [some_git_version] is replaced by a number (the number doesn’t need to be the exact same as shown in the image), then Git is successfully in your path and may move on to the next chapter.
4. If the console outputs: “'git' is not recognized as an internal or external command” then try the next steps
	1. Make sure that you wrote or copy/pasted the exact same command as stated above. Note that there is a space between ‘git’ and ‘--version’, and that there is two ‘-‘ after each other. If it works then continue with the next chapter.
	1. Open a new Windows Command Prompt and try again (Sometimes the command prompt needs to be reopened to get the recent changes). If it works then continue with the next chapter. 
	1. Restart your computer and try again (Sometimes the computer needs to be restarted to get the recent changes). If it works then continue with the next chapter.
	1. Jump down to the Troubleshooting chapter in the section: <a href="#adding-a-program-to-your-path">Adding a program to your PATH</a>

You may now move on!
#### Installing Ruby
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
10. When the installation is done, un-tick the Run MSYS2 64bit now box, and finish the installation<br />[[images/introduction/msys2-install2.png]]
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
	1. Jump down to the Troubleshooting chapter in the section: <a href="#adding-a-program-to-your-path">Adding a program to your PATH</a>

You may now move on!

#### Installing Bundler
Installation of Bundler:

1. Open the Windows Command Prompt (press the windows button and write “cmd” or “command prompt”)
2. Copy/paste the following command: “gem install bundler” and press enter
3. A window from your firewall may pop-up asking you to allow access to “Ruby interpreter (CUI)” as shown in image below. Press the “Allow access” button to continue the setup.<br />[[images/introduction/bundler-install1.png]]
4. Wait until the installation finishes and copy/paste another command: “gem install bundler --pre”
5. Wait for the installation to finish. It should now state that you have a version of 1.16 or above

Congratulations! You have now installed Bundler.

Now we just need to check if Bundler is in your PATH.

Go through the following steps to properly check if the command prompt can display the version of Bundler:
1. Open the Windows Command Prompt (press the windows button and write “cmd” or “command prompt”)
2. A command prompt window will open. In the command prompt copy/paste “bundler -v” and press enter as shown in the image below.
3. If the console outputs: “Bundler version [some_bundler_version]”, where [some_bundler_version] is replaced by a number (the number doesn’t need to be the exact same as shown in the image), then Bundler is successfully in your path and may move on to the next chapter.
4. If the console outputs: “'bundler' is not recognized as an internal or external command” then try the next steps
	1. Make sure that you wrote the exact same command as stated above. Note that there is a space between ‘bundler’ and ‘-v’, and that there is only one ‘-‘. If it works then continue with the next chapter.
	1. Open a new Windows Command Prompt and try again (Sometimes the command prompt needs to be reopened to get the recent changes). If it works then continue with the next chapter. 
	1. Restart your computer and try again (Sometimes the computer needs to be restarted to get the recent changes). If it works then continue with the next chapter.
	1. Jump down to the Troubleshooting chapter in the section: <a href="#adding-a-program-to-your-path">Adding a program to your PATH</a>

You may now move on!
#### Installing Node Package Manager (npm)
We are going to use Node Package Manager (which is part of NodeJS) to install the frontend guideline once everything is setup and the guideline has been downloaded. 

Installation of npm:
1. Go to the download page: https://nodejs.org/en/
2. Press the LTS-version and a download will begin shortly after
3. Press the downloaded file and go through the installation setup for NodeJS (Which contains npm) 
4. When the installation is done close the setup

Congratulations! You have now installed npm.

Now we just need to check if npm is in your PATH.

Go through the following steps to properly check if the command prompt can display the version of npm:
1. Open a new Windows Command Prompt (press the windows button and write “cmd” or “command prompt”)
2. A command prompt window will open. In the command prompt copy/paste “npm -v” and press enter as shown in the image below.
3. If the console outputs: “[some_npm_version]”, where [some_npm_version] is replaced by a number (the number doesn’t need to be the exact same as shown in the image), then npm is successfully in your path and may move on to the next chapter. 
4. If the console outputs: “npm' is not recognized as an internal or external command” then try the next steps
	1. Make sure that you wrote the exact same command as stated above. Note that there is a space between ‘npm’ and ‘-v’, and that there is only one ‘-‘. If it works then continue with the next chapter.
	1. Open a new Windows Command Prompt and try again (Sometimes the command prompt needs to be reopened to get the recent changes). If it works then continue with the next chapter. 
	1. Restart your computer and try again (Sometimes the computer needs to be restarted to get the recent changes). If it works then continue with the next chapter.
	1. Jump down to the Troubleshooting chapter in the section: <a href="#adding-a-program-to-your-path">Adding a program to your PATH</a>

You may now move on!

#### Download dkfds-docs
After completing the setup with the detfaellesdesignsystem repositories, start over from here, but remember to clone the repositories from here: https://github.com/DKFDSdevelop

The first step needed is to download dkfds-docs.

This can be done by doing the following steps:
1. Open your favorite Source-control program (e.g. SourceTree, GitExt etc). 
2. Clone the following path: https://github.com/detfaellesdesignsystem/dkfds-docs.git
	1. Choose a place on your machine where to download the styleguide, remember this path as we will use it later. 
	1. Folder name should be: ‘dkfds-docs‘
	1. Notice: the path to the folder should not contain, æ, ø, or å, or other special characters. Or else Jekyll wont work. 
	1. The local folder should be set to [ROOT]

Congratulations! You have now downloaded the documentationsite to your computer.

#### Installation
After downloading the next step is to install it. This can be done with the following steps:

1. Open a command prompt (cmd)  and navigatie to the location of the ‘dkfds-docs’-folder you just downloaded
2. Write “npm install” and press enter
3. An installation will begin and it will take some time to finish. 
4. The installation will succeed if all the downloaded software has been properly installed. It can sometimes be difficult to see how the installation went. Below is an image of what the terminal will write upon a successful installation. (Notice that the several warnings are shown. Simply ignore these) <br />[[images/introduction/install-cmd.png]]
5. If the installation was not successful then some software has not been properly installed. Go ask your favorite developer what is wrong or try and install all the necessary software again. Below is an image of what a failing installation may look like.<br />[[images/introduction/install-cmd-error.png]]

If the installation was successful then congratulations! You have now installed the dkfds-docs.

### Running the FDS documentationsite locally
Now that everything is installed including the FDS itself, it’s time to get it up and running. To do this go through the below steps:

If you came directly from the above chapter then you probably already have Visual Studio Code open with a terminal ready. If so, then you can jump to step 3.   
1. Open a command prompt (cmd)  and navigate to the location of your local dkfds-docs folder. 
2. To run FDS copy/paste the following input into the terminal and press enter: npm start --incremental
3. After some time, the terminal will output: “Server running… press ctrl-c to stop.” indicating that the server is running. Above the server running text, a server address is shown. This is where you can access FDS locally.
4. Usually the address is: http://127.0.0.1:4000/. Copy/paste the specified address from the terminal in a browser and you will see FDS.

Congratulations! FDS is up and running. 

If you haven’t already set up the dkfds-components and dkfds-plugins project go ahead and do that.

### Link dkfds-components to dkfds-docs locally
1. Open a cmd and navigate to the root folder of dkfds-components project
1. Run command `npm link`. 
	1. Npm link = this project can now be “npm installed” using this folder on your machine instead of downloading it from the internet. 
1. Open a cmd and navigate to the root folder of the documentation project
1. Run the command `npm link dkfds`
1. Validate that it worked by looking in the node_modules folder, the dkfds folder should be a shortcut.
### Link dkfds-plugins to dkfds-docs locally
1. Open a cmd and navigate to the root folder of dkfds-plugins project
1. Run command `npm link`. 
	1. Npm link = this project can now be “npm installed” using this folder on your machine instead of downloading it from the internet. 
1. Open a cmd and navigate to the root folder of the documentation project
1. Run the command `npm link dkfds-plugins`
1. Validate that it worked by looking in the node_modules folder, the dkfds-plugins folder should be a shortcut.
## The server is running - what now?
If everything went well in all of the above chapters and you have the server running (See chapter 2.3), then you should see FDS when entering the server address shown in the terminal in your browser (Usually http://127.0.0.1:4000). Now you are probably wondering what you can do with this? 
### The local and the public page
First of all you should know what the difference between the page shown on:  http://127.0.0.1:4000/ which from now will be called the local page and the page shown on https://designsystem.dk which will from now on be called the public page.

The public page is the version of the FDS that is accessible by everyone via the internet by entering in the address: https://designsystem.dk from anywhere. 

The local page is your own version of FDS. When you clone dkfds-docs (See chapter 2.2.2) you get a complete replica of the public page including all the code that makes it. Running the server then goes through all the code and from that creates what is called a local server. This local server is what you access by entering the local address specified above, and you are the only one who can access it. 

What you can now do, is make changes to the code which will then change your local version. This allows you to experiment and do interesting changes without affecting the official and public version. When a change has been made to the code (Let’s say you have changed the title of a header) then you should press save (ctrl + s), and after around two minutes, the changes will be applied to the local server.

When you have made some changes to the code that is interesting for the rest of the world to see. You can commit your changes through Git.
## Troubleshooting
### Adding a program to your PATH
If the command prompt displays one of the following texts:
- “‘git’ is not recognized as an internal or external command, operable program or batch file”
- “‘gem’ is not recognized as an internal or external command, operable program or batch file”
- “‘bundler’ is not recognized as an internal or external command, operable program or batch file”
- “‘npm’ is not recognized as an internal or external command, operable program or batch file”

LIST OF 4: “[‘git’, ‘gem’, ‘bundler’ or ‘npm’] is not recognized as an internal or external command, operable program or batch file” it is most likely that the Path to the command prompt doesn’t know yet.

Most of the times it is simply a matter of telling the command prompt, where your newly installed software is located. This is done by adding a software to the Path-variables. This guide will go through each step to properly add the Path to your system variables:
1. Right-click on “This-PC” and then click Properties<br />[[images/introduction/troubleshoot-1.png]]
2. Press the “Advanced System Settings” button to the left<br />[[images/introduction/troubleshoot-2.png]]
3. Press the “Environment Variables…” button<br />[[images/introduction/troubleshoot-3.png]]
4. Double-click on the Path-field in the System variables section<br />[[images/introduction/troubleshoot-4.png]]
5. From this window, we can add paths to our system variables which is basically the same as telling out command prompt that we have installed a new piece of software. We now have two options. 
	1. Press the “new” button and copy/paste in one of the following destinations depending on what software tool you are trying to add to the system variables. This will only work if the installation folder was not changed during the installation.
		1. Git: “C:\Program Files\nodejs\”
		1. npm: “C:\Program Files\nodejs\”
		1. Ruby or Bundler: “C:\Ruby24-x64\bin”
	1. Press the “browse“ button and locate the folder where the newly installed software is located. Try to look for them either in the C-drive or in the program files folder<br />[[images/introduction/troubleshoot-5.png]]<br />[[images/introduction/troubleshoot-6.png]]
6. Press OK and close the windows, to finish the setup of the system variables.

If your command prompt still comes up with the same message then try the above guide once more, or ask your favorite programmer.

## Developing after setup
### Start server
After everything has been set up, the only think you need to have running is the following:

Open cmd in the documents project root folder: npm start (starts local documentation site).
### Changes in components
When you have changed something in dkfds-components, be sure to run the command npm run build in cmd – where you have navigated to the root of the project folder.

Afterwards open a cmd and navigate to dkfds-docs and run the same command, npm run build.

When done, your changes should be visible in your local version of FDS. Be aware of cache, though.

### Changes in plugins
When you have changed something in dkfds-plugins, be sure to run the command npm run build in cmd – where you have navigated to the root of the project folder.

Afterwards open a cmd and navigate to dkfds-docs and run the same command, npm run build.

When done, your changes should be visible in your local version of FDS. Be aware of cache, though.


