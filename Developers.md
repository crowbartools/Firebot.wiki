We welcome all community developers who would like to help with Firebot. If you'd like to participate we recommend starting with some "Entry Level" bugs or feature requests on the issues page. After a commit or two you'll be invited to the Firebot developer discord where we discuss everything.

## IDE
We highly recommend you use Visual Studio Code, but you are welcome to use whatever IDE you prefer.

## Prerequisites
* Nodejs v8 or later  
* Npm v5 or later

**Required packages**:\
(run with admin privs)
* grunt-cli (`npm install -g grunt-cli`)
* node-gyp(`npm install -g node-gyp`)  
* windows-build-tools (`npm install -g windows-build-tools`)  


## Windows
### Setting up the repo
1. Clone the Firebot repo to your computer. 
2. Using a shell of your preference (powershell, cmd, git bash), `cd` to the newly cloned repo directory (ie `cd C:\some\path\GitHub\Firebot\`)
3. Run `npm run setup` (This will install packages, rebuild robotjs, and build node packages for Electron)
4. After the setup command completes (may take awhile), run `npm start`
6. Once it is done building, Firebot should automatically start.

### Mac  
A future possibility

### Linux
A future possibility

## Packaging A Firebot Installer

1. Update the `version` value in *package.json*.
2. `npm run package`
3. Grunt should output installers to the `/dist` folder.
