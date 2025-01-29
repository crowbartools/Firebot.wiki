To be able to troubleshoot issues with the Firebot Overlay inside OBS you need to add some startup parameters to OBS:

      Any command-line switches you launch OBS Studio with are passed to Browser Source.
      To expose DevTools, add --remote-debugging-port=PORT to your OBS Studio shortcut (where PORT is your preferred port number)
      and navigate to http://localhost:PORT/ in your browser. I often use port 9090 for this.

So edit your OBS shortcut `Target` to look something like this: `"C:\Program Files (x86)\OBS Studio - FTL\bin\64bit\obs64.exe" --remote-debugging-port=9090`
** With OBS 31.x you have to add another argument to the command line to allow connection from localhost to OBS: `--remote-allow-origins=http://localhost:9090`

![OBS Studio FTL Properties](https://i.gyazo.com/c4389671a33a8fa756a3035f66668c05.png)

Now start OBS via that shortcut, you should be able to open a browser and point it towards `http://localhost:9090/`. This will open up the Developer Tools view for the OBS Browser Sources, you will be presented with a list of all your overlays. Chose the one with the same name as the Firebot Overlay Browser Source has in your Sources list. In my case I've named it Firebot so that I easily know which is what.

![Freshly loaded overlay list](https://i.gyazo.com/6ecb8396c5394575500be575f41c5327.png)

Now it will present you with a HTML view of the overlay + console view. 

![Example of overlay opened in Debug Console](https://i.gyazo.com/c2f8e8b9803f47e6befd05f47673e72e.png)

If you click on Elements in the top left part of the Debug view area you should see something like the picture underneath:
![Example of overlay opened in Debug Console showing source code of the overlay](https://i.gyazo.com/c3bd610b320dc3b13c1c86e5b4fb4300.png)

When you activate different overlay functions on your board you should be able to see changes in the overlay source according to the buttons you trigger, there will also be log entries here if there are issues with some of the errors that can occur like images not found and so on. These errors can help you to help yourself in fixing your issue or you can include those in your issue report posted here: [New Issue](https://github.com/Firebottle/Firebot/issues/new)

Some examples of output that might be seen in the Development Tools Console view:

![Failed to load resource](https://puu.sh/wCojo/eea43a97dd.png)