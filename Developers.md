We welcome all community developers who would like to help with Firebot. If you'd like to participate we recommend starting with some "Entry Level" bugs or feature requests on the issues page. After a commit or two you'll be invited to the Firebot developer discord where we discuss everything.

## Before Development

**Adding An Auth Client Id -**
1. Edit ".env" file in root folder
2. Insert "CLIENT_ID:your_key" where your_key is your client id. Don't include quotations.
Note: the .env file is git ignored so it will not be tracked or included in any commits.

**Rebuild Robotjs -**
1. in admin powershell npm install -g windows-build-tools
2. set PYTHON=D:\Python\bin\Python.exe
3. Run npm run rebuild

## Compiling a Build

**Preparing for First Build -**
1. npm install -g grunt-cli
2. Go to Gruntfile.js and set the appDirectory to the "Firebot-win32-x64" folder in the dist folder.
3. Set output directory to anything you want.
4. Update icon and images paths to match your directory structure.
5. Install "Resource Hacker".

**Compiling a Build -**
1. Update package.json version.
2. Cut out user-settings, overlay, and kbm-java folders and place on desktop somewhere.
3. "npm run build".
4. Copy the overlay folder and kbm-java folder. Place them into the dist firebot folder that was created by npm run build.
5. Use the "Resource Hacker" app to edit the Firebot.exe file. Go to Version Info -> 1 :1033. Edit the descriptions from Electron to Firebot.
6. Run grunt create-windows-installer.
7. Grunt should output installers to your output folder.
