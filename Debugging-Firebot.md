Firebot is built with Electron which runs two separate node processes. The first is the "Main process", which is where the app is started and ran from. The second is the "Renderer process" which is what hosts the Chromium instance that displays the web views. From a web dev point of view, we treat the main process as the "back end" and the renderer process as the "front end". Debugging is handled differently for both process, this article details how.

### Debugging the Main Process (via VS Code)
Main process code is largely located in the */lib* directory.

To debug the main process, simply go to the Debug tab:

<img src="https://user-images.githubusercontent.com/3515161/60698120-c647de00-9ea2-11e9-9dc7-f5a28bb124e2.png" width="400">

Next, click the green play button to launch the debug session:

<img src="https://user-images.githubusercontent.com/3515161/60698168-f68f7c80-9ea2-11e9-8007-4b3f8fb4c06d.png" width="400">

Firebot should launch and debug controls will become available in the top middle of VS Code.

<img src="https://user-images.githubusercontent.com/3515161/60698314-b977ba00-9ea3-11e9-8d8d-d09302e5cc63.png" width="500">

And that's it! Now you can set breakpoints, inspect variables, and step through code.

<img src="https://user-images.githubusercontent.com/3515161/60698545-b3360d80-9ea4-11e9-99ac-73307deed2ac.png" width="700">

1. A breakpoint (Pauses code execution)
1. Inspecting a variable at run time
1. Debug toolbar with buttons for things like stepping through code line by line.

Learn more about what you can do with VS Code debugging here: https://code.visualstudio.com/docs/editor/debugging

### Debugging the Renderer Process
Renderer process code is located in the */gui* directory.

Since the front end is largely encompassed in an AngularJS app, the easiest way to debug the renderer process at this time is to use traditional Chrome debugging.

To do this, simply add `debugger;` anywhere you'd like code execution to stop. Then simply start the app (either normally or via the debug tab), then open the Dev Tools console and navigate or run through the workflow of whatever you are testing. When the code hits the `debugger;` line, execution will automatically pause and you can use the dev tools to inspect variables or step through code.

<img src="https://user-images.githubusercontent.com/3515161/60698961-b8945780-9ea6-11e9-81b9-8a825177a329.png" width="700">



 
