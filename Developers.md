We welcome all community developers who would like to help with Firebot. If you'd like to participate we recommend starting with some "Entry Level" bugs or feature requests on the issues page. After a commit or two you'll be invited to the Firebot developer discord where we discuss everything.

## Before Development

Check that you are using at least Node version 8.x and NPM version 5.x. If not you might encounter issues getting the node-gyp package built correctly.

**Rebuild Robotjs**
1. in admin powershell npm install -g windows-build-tools
2. set PYTHON=D:\Python\bin\Python.exe
3. Run npm run rebuild

## Compiling a Build

**Preparing for First Build**
1. npm install -g grunt-cli
2. Go to Gruntfile.js and set the appDirectory to the "Firebot-win32-x64" folder in the dist folder.
3. Set output directory to anything you want.
4. Update icon and images paths to match your directory structure.

**Compiling a Build**
1. Update package.json version.
2. Compile SCSS.
3. `npm run package`
4. Grunt should output installers to your output folder.
