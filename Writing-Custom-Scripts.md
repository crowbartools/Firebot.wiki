# Writing Custom Scripts

Firebot allows you to fire off custom scripts when a button is pressed. This enables users to extend Firebot's capabilities beyond the base app. Firebot also supports callbacks that will allow custom scripts to make Firebot chat to the stream or whisper to the user that pressed the button. Custom scripts must be written in JavaScript and are treated as a Node module, so at least a basic understanding of JavaScript will be required.
> # DISCLAIMER: USE THIS AT YOUR OWN RISK
> Using custom scripts from unknown sources within Firebot can pose a risk to your system and 
> potentially the ecosystem of whatever web services you call within your 
> script.  Use with discretion.

### Simple script
There are only two requirements for a valid bare-bones custom script:
* a function that takes in three arguments: 
  * the id of the button that was clicked
  * the username of the viewer who clicked the button.
  * a modules object that contains some Node modules passed over from Firebot for easy access.
* that function is exported under the name "run" so it's visible to Node (and therefore Firebot).

Example:
```javascript
function run(buttonId, username, modules) {
    // Do some stuff
}

// Export 'run' function so it is visible to Node
exports.run = run;
```

### Advanced script
If you want to call back to Firebot to make it chat, you must return a `Promise` object and resolve with response object. This will allow you to run asynchronous code without stalling Firebot.

Example:
```javascript
function run(buttonId, username, modules) {
  // Return a Promise object
  return new Promise((resolve, reject) => {

    // Do some stuff

    // Create a response 
    var response = {
      success: true,                           // If you return false, the message string will show up as a popup in Firebot. You can use this for rudimentary debugging.
      message: "Yay, we ran a custom script!", // The text that is sent as chat (or as the error message)
      chatAs: "streamer",                      // Who to chat as. Can be "streamer" or "bot".
      whisper: true                            // Whether or not you want to whisper to the button presser instead of chatting to everyone. This defaults to false.
    }

    // Resolve Promise with the response object
    resolve(response);

    // Note: We currently aren't acting upon the 'reject' call so don't be surprised when nothing happens if you try to use that.
  });
}

// Export 'run' function so it is visible to Node
exports.run = run;
```

### Mixer API Example
Here is an example of getting information from the Mixer API about a user who pushed the button, and then broadcasting that to chat. In this case we get a user's level, sparks, and experience. Note that I am using the 'request' module. This is accessible via the modules argument. Currently, Firebot only passes over the 'request' package at this time.

Example:
```javascript
function run(buttonId, username, modules) {
  const request = modules.request;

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

            // Create a response 
            response = {
                success: true,
                message: message,                       
                chatAs: "streamer",                     
                whisper: false                     
            }
	  } else {
            // We had an error with the mixer request. So, create an error popup in Firebot.

            // Create a response 
            response = {
              success: false,
              message: 'There was an error retrieving data from the Mixer API.'                         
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

Note from ThePerry:

I'm currently working on making a custom script for 7 Days to Die: https://gist.github.com/ThePerry-2015/ad60287370400cd810441964b79b0289

It's not adjusted for A16 yet since it relies on Valmod Expansion Pack, and Valmod has had some RL stuff to take care of so he hasn't gotten around to update yet. I'll update it for A16 as soon as Valmod Expansion Pack is released.