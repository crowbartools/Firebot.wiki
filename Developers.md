We welcome all community developers who would like to help with Firebot. If you'd like to participate we recommend starting with some "Entry Level" bugs or feature requests on the issues page. After a commit or two you'll be invited to the Firebot developer discord where we discuss everything.

## IDE
We highly recommend you use Visual Studio Code, but you are welcome to use whatever IDE you prefer.

## Prerequisites
* Nodejs v8 or later  
* Npm v5 or later(`npm install -g npm`)  
* node-gyp(`npm install -g node-gyp`)  
* grunt-cli (`npm install -g grunt-cli`)  


## Windows

### Installing Windows Build Tools
For Firebot to execute properly in a development environment, Robotjs will need to be (re)built for your computer. To do this, you'll need windows-build-tools.
1. Open PowerShell or cmd.exe with administrator privileges.
2. Enter the following command `npm install -g windows-build-tools`

### Setting up repo
1. Clone the Firebot repo to your computer. 
2. Using a shell of your preference (powershell, cmd, git bash), `cd` to the newly cloned repo directory (ie `cd C:\some\path\GitHub\Firebot\`) and run the following command: 
`npm run setup`
3. After the setup command completes (may take awhile), run:
 `npm start`
4. After it is done building, Firebot should automatically start!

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
1. Update the `version` value in *package.json*.
2. `npm run package`
3. Grunt should output installers to your output folder.
