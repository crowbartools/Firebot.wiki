# Table Of Contents
- [Overview](#overview)
- [Template](#Template-script)
- [Simple script](#simple-script)
- [Advanced Uses](#advanced-uses)
  - [Parameters](#parameters)
    * [Types](#types)
    * [Other things parameters can define](#other-things-parameters-can-define)
    * [Special cases](#special-cases)
  - [Effects](#effects)
    * [Response Example](#response-example)
    * [Building Effect Objects](#building-effect-objects)
  - [Script Manifest](#script-manifest)
  - [Logging to the Dev Tools Console](#logging-to-the-dev-tools-console)
  - [Variables](#variables)
- [Other Examples](#other-examples)
  * [Mixer API Example](#mixer-api-example)
- [Scripts by the Community](#scripts-by-the-community)
# Overview
Firebot allows you to fire off custom scripts when a button is pressed. This enables users to extend Firebot's capabilities beyond the base app. As of v4.2, Firebot also supports callbacks that will allow custom scripts to trigger any effect that a button can do. Custom scripts must be written in JavaScript and are treated as a Node module, so at least a basic understanding of JavaScript will be required.
> ## DISCLAIMER: USE THIS AT YOUR OWN RISK
> Custom scripts from unknown sources can pose a risk to your system. 
> Use with discretion. 

## Template Script
Want to jump right into it? 
You can find a template script [here](https://github.com/crowbartools/Firebot/wiki/Custom-Script-Template).

## Simple script
There are only two requirements for a valid bare-bones custom script:
* a function that takes in **one** argument: 
  * a *runRequest* object which will contain: buttonId, username, parameters, and modules
* that function is exported under the name `run` so it's visible to Node (and therefore Firebot).

### Example
```javascript
function run(runRequest) {
    var buttonId = runRequest.button.name;
    var username = runRequest.user.name;

    // Do some stuff
}

// Export 'run' function so it is visible to Node
exports.run = run;
```

#### runRequest
Note that the `runRequest` argument will now contain all the properties you might need.
Currently, `runRequest` will look like this:
```javascript
runRequest = {
    parameters: object or null,   // this will contain any parameters the script has defined 
    user: {
        name: string,             // The username of the viewer who pressed the button/issued command
        roles: array              // List of mixer roles the user is in (aka mod, sub, etc)    
    },
    triggerType: string,         // how the script was triggered. Options: interactive, command, custom_script, api
    button: {                    // null if triggerType != interactive
        name: string,            // The id of the button that was pressed
        meta: object or null     // any meta data saved in the mixer dev lab
    },
    command: {             // null if triggerType != command
        trigger: string,   // the command trigger
        args: array        // an array of args that user inputted
    }, 
    modules: object        // Contains commonly used Node modules. Options: request, spawn, fs, path
}
```

## Advanced Uses
Custom Scripts can also define parameters that allow users to tweak behavior, or callback to tell Firebot to run any effect a button can.

### Parameters
Defining parameters allow you to write one script that can be dynamically changed by each button it's attached to. Input UI elements for parameters are automatically generated in the Edit Button modal (where you select what script a button should run). Parameters are then sent back to the scripts `run` function whenever the button is pressed.

To define parameters, you must have a function that returns a `Promise` object that resolves with an object containing parameter objects. That function must be exported to node as `getDefaultParameters`.

```javascript
function getDefaultParameters() {
    return new Promise((resolve, reject) => {
        resolve({
            "name": {
                "type": "string",
                "description": "What is your name?"
            },
            "shouldWhisper": {
                "type": "boolean",
                "description": "Whisper button presser",
                "default": false
            }
        });
    });
}
exports.getDefaultParameters = getDefaultParameters;
```
You can access the parameters in your `run` function via the *runRequest* argument.

Assuming your parameters were defined using the example above, you could access them as such:
```javascript
function run(runRequest) {

    var name = runRequest.parameters.name;
    var shouldWhisper = runRequest.parameters.shouldWhisper;
    
    // Do something
}
```
 
#### Types
Each parameter must define a *type*. The *type* is what is used to determine what input element to use when generating the UI controls. Here is the list of supported types and their corresponding UI element:
- string : *text field*
- password: *text field that hides input*
- number : *text field limited to numbers only*
- boolean : *checkbox*
- enum : *dropdown select list*
- filepath : *text field with 'choose' button that opens up a file picker*
- effectlist: *the gui for adding effects just like on buttons or commands*

#### Other things parameters can define
- description : *This will be used as the text above the UI element. If no description is proved, the parameter name will be used instead.*
- secondaryDescription: *This is put under the description in slightly muted text. Think of it as a sub title.*
- default : *The default value to use*
- showBottomHr : *This will add a horizontal rule below the parameter, giving some extra padding. Good for visually grouping parameters.*

#### Special cases
- The *enum* paramater type must also define an *options* property that is an array of strings that the user can pick from.
- The *string* parameter type can optionally include `useTextArea: true` to use a multiline text area instead of a text field.
- The *filepath* parameter type can optionally include a `fileOptions` object that can be used to modify the file picker. Example:
```javascript
fileOptions: {
    directoryOnly: false, //set this to true if you want the user to only be able to select folders
    filters: [{name: "Audio", extensions: ["mp3", "ogg", "wav", "flac"]}],
    title: "Please Select A Sound",
    buttonLabel: "Select Sound"
}
```

### Effects 
If you want to callback to Firebot to run effects, you must return a `Promise` object and resolve with a response object. This will allow you to run asynchronous code without stalling Firebot.

#### Response Example
```javascript
function run(runRequest) {
  // Return a Promise object
  return new Promise((resolve, reject) => {
    var buttonId = runRequest.buttonId;
    var username = runRequest.username;
    // Do some stuff

    // Create a response 
    var response = {
      success: true,
      errorMessage: "Failed to run the script!", // If 'success' is false, this message is shown in a Firebot popup.
      effects: [ // An array of effect objects to run
          {
              type: EffectType.CHAT,
              message: "Hello chat!",
              chatter: "Streamer"
          },
          {
              type: EffectType.PLAY_SOUND,
              volume: 5,
              file: "C:\some\file\path"
          }
      ] 
    }

    // Resolve Promise with the response object
    resolve(response);
  });
}
// Export 'run' function so it is visible to Node
exports.run = run;
```

#### Building Effect Objects
Each effect object requires a *type* that tells Firebot what kind of effect the object is. We recommend you use our `EffectType` enum instead of hard coding the type string. You can see the list of all effect types [here](https://github.com/Firebottle/Firebot/blob/master/lib/common/EffectType.js).

The rest of the effect object depends on the type of effect. The best way to know what an effect object should look like for a particular effect is to create the effect manually on a button and then view the JSON file for your interactive board.

You can view your board's JSON file by: 
**Open Firebot** > **Settings** > **Open Root Folder** > **user-settings** > **controls**
Then pick the .json file for the board you want.

In the json, look for your button's effects under **firebot/controls/your_button_name/effects**

For example, if you were to create a "Show Image" effect, you would find this in your JSON: 
![](https://i.imgur.com/2gELkgf.png)

Effects are run in order. If you want a delay between effects, include the "Delay" effect just like you would with a button.

#### Script Only Effects
There are some effects that aren't visible in the UI and only triggerable by scripts. Here are example models for those:

Run Command - *Runs the given command (active or inactive)*
```javascript
{
    type: EffectType.RUN_COMMAND,
    id: "someCommandId",
    args: ["someArg2", "someArg2"],  //optional, used if you have a command that triggers a chat effect that uses $(arg#) replacements
    sender: "someUserName" //optional, who you want to make it look like sent the command, also for chat effect purposes. If you dont supply this, it uses the button pressers name.
}
```

### All Response Object Options
Here is a response object example using every available field.
```javascript
    var response = {
      success: true,
      errorMessage: "Failed to run the script!", // If 'success' is false, this message is shown in a Firebot popup.
      effects: [], // An array of effect objects to run
      commands: ["someCommandId", "anotherCommandId"], // Array of command Ids to run
      callback: (type) => { } // call back function that gets called when effects or commands are finished running. type will = "effects" or "commands"
    }
```

### Script Manifest
As of v4.5, scripts can now define a manifest. These fields all get displayed in the UI.
```javascript
exports.getScriptManifest = function() {
	return {
		name: "Random Pictures",
		description: "Selects a random picture from a folder of pictures.",
		author: "ebiggz",
		version: "1.4",
		website: "https://twitter.com/ItsEbiggz"
	}
}
```
Would show up as:

![](https://i.imgur.com/rlIWMst.png)

## Variables
Here is a list over some of the variables that you might want to pull into your script:
```javascript
runRequest.user.name; // Name of the user(participant) issuing the command or pushing the button, triggering the event.
runRequest.button.name; // ID of button the participant used 
runRequest.firebot.accounts.streamer.channelId; // ID for the current channel. 
```

## Logging to the Dev Tools Console
If you need some sort of output in the Dev Tools console you can load the logger into your script like this:
```javascript
let logger = runRequest.modules.logger;
```

And then to output information to your console you can use these:
```javascript
logger.debug("Outputs a DEBUG tagged message for the dev tools console!");
logger.info("Outputs an INFO tagged message for the dev tools console!");
logger.error("Outputs an ERROR tagged message for the dev tools console!");
```

## Other Examples
### Mixer API Example
Here is an example of getting information from the Mixer API about a user who pushed the button, and then broadcasting that to chat. In this case we get a user's level, sparks, and experience. Note that I am using the 'request' module. This is accessible via the modules property of the runRequest.

```javascript
function run(runRequest) {
  var username = runRequest.user.name;

  const request = runRequest.modules.request;

  // Return a Promise object
  return new Promise((resolve, reject) => {
    var url = 'https://mixer.com/api/v1/channels/'+username;
      
	request(url, function (error, response, data) {

          var response = {};

	  if (!error) {
            // Got response from Mixer.
            var data = JSON.parse(data);

            // Find the data we want in the Mixer json.
            var level = data['user'].level;
            var sparks = data['user'].sparks;
            var exp = data['user'].experience;

            // Build our message.
            var message = username+" || Level: "+level+" || Sparks: "+sparks+" || Exp: "+exp;

            // Create a success response 
            response = {
                success: true,
                effects:[
                    {
                        type: EffectType.CHAT,
                        message: message,
                        chatter: "Streamer"
                    }
                ]                  
            }
	  } else {
            // We had an error with the mixer request. So, create an error popup in Firebot.

            // Create a failed response 
            response = {
              success: false,
              errorMessage: 'There was an error retrieving data from the Mixer API.'                         
            }
         }
         // Resolve Promise with the response object
         resolve(response);
     })
  });
}

// Export 'run' function so it is visible to Node
exports.run = run;
```

## Scripts by the Community

ThePerry:
I made a custom script for 7 Days to Die: https://gist.github.com/ThePerry-2015/ad60287370400cd810441964b79b0289
_This script is written for the previous way that custom scripts worked, it still works, but it requires a lot of manual work and changes to work for YOUR setup. Updating it for the newer custom scripts makes it more tedious to setup and configure._