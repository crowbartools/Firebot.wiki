We welcome all community developers who would like to help with Firebot. If you'd like to participate we recommend starting with some "Entry Level" bugs or feature requests on the issues page. After a commit or two you'll be invited to the Firebot developer discord where we discuss everything.

## Prerequisites

* Nodejs v8 or later  
* Npm v5 or later(`npm install -g npm`)  
* node-gyp(`npm install -g node-gyp`)  
* grunt-cli (`npm install -g grunt-cli`)  
 
 
## Building Robotjs
For Firebot to execute properly in a development environment, robotjs will need to be (re)built for your computer.

### Windows
1. Install Visual studio 13 or later(community/express editions are fine)  
2. Open PowerShell or cmd.exe with administrator privileges.
3. Enter the following command `npm install -g windows-build-tools && npm run rebuild`

### Mac  
A future possibility

### Linux
A future possibility


## Building Firebot

### Prep
1. Go to Gruntfile.js and set the appDirectory to the "Firebot-win32-x64" folder in the dist folder.  
2. Set output directory to anything you want.  
3. Update icon and images paths to match your directory structure.

### Compiling
1. Update the `version` value in package.json
2. Compile SCSS.
3. `npm run package`
4. Grunt should output installers to your output folder.
