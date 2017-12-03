This is a Custom Uptime Script for Firebot, you have to install moment (npm i moment) before this works:
```
function run(runRequest) {
	const moment = require('moment');
	var buttonId = runRequest.button.name;
	var username = runRequest.user.name;
	var channelID = 58717;
	
	const request = runRequest.modules.request;
	
	// Return a Promise object
	return new Promise((resolve, reject) => {
		var url = 'https://mixer.com/api/v1/channels/'+channelID+'/manifest.light2';
		
		request(url, function (error, response, data) {
			var response = {};
			if (!error) {
				// Got response from Mixer.
				var data = JSON.parse(data);
				
				// Find the data we want in the Mixer json.
				var start = data.startedAt;
				var now = data.now;
				var uptime = data.startedAt - data.now;
				
				///
				var now = moment.utc().utcOffset("2013-01-01T00:00:00+01:00");
				var then = moment.utc((data.startedAt));

				var ms = moment(now).diff(moment(then));
				var d = moment.duration(ms);
				var s = doubleDigit(Math.floor(d.asHours())) + moment.utc(ms).format(":mm:ss");
				console.log('ms: '+ ms + ', d: '+ d + ', s: '+ s);
				
				if (then < now) {
					uptime = s;
				}
				
				
				// Build our message.
				// var message = "Stream started at " + start + ", now it's " + now + "! :" + uptime;
				var message = "Stream uptime is " + uptime;
				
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

function doubleDigit(n){
    return n > 9 ? "" + n: "0" + n;
}

// Export 'run' function so it is visible to Node
exports.run = run;
```