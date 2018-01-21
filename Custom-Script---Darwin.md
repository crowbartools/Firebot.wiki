Hi Scavengers.

I'm part of the team(Team Crowbar) building the Firebot Interactive application for Mixer Streamers, and we are wondering if you have thought about having an API of sorts or plans to make it possible for applications like ours to connect to your game in some way?

With the current setup on Mixer and the way both your application and our application works there is no way for our users to have Firebot connected to the Mixer Interactive system at the same time as they are running your game if they want to have the Mixer Integration active in game. We have been in contact with Mixer(Richard Fox/ProbablePrime) and he couldn't disclose if there where any changes planed on their side of the API or not. They had talked about something, but that's all he could tell us at the moment which makes us come to you guys and ask if there is a way we can put our heads together and see if we can combine our products somehow so the streamers doesn't have to push our bot out in the cold when they play your game. Some streamers uses Firebot to control a lot of Social information buttons and information via their buttons which they miss out on if they have to run without Firebot from they start the game until they are done playing the game.

From the top of my head my thoughts is something like:

As the game doesn't use Interactive for anything else than the voting, I'm wondering if it would be possible to make a bridge between Darwin Project and Firebot so that the streamer can have our bot running for Interactive all the time and when the game need inputs it pings Firebot with the question and a boardID with the scene layout for the vote, Firebot switches to the board Darwin needs, viewers votes and Firebot relays the answers back to the game and shifts the view back to the streamers regular scene until next time the game needs an input from the viewers. We have a system in place for Custom Scripts that could be extended for external games like your game.

Another idea that requires changes on Mixers end is to allow for one application to be running and holding Interactive active, like the streamer running Firebot, and then allow games like Darwin to override the Interactive controls when needed and release their connection when the voting is done. That would allow Firebot to reconnect again until the next round of votes. This is what I asked Richard(Mixer) about, but he couldn't answer directly on what their thoughts where so we are currently at a stand still with this.

Please feel free to contact us on any of the following social platforms:

Team Crowbar Discord: https://discord.gg/DegW792

Firebot website: https://firebot.pro & https://github.com/Firebottle/Firebot

Firebot Twitter: https://twitter.com/FirebotApp

