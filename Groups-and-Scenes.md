## What are groups?
Groups are a unique feature added with Interactive 2. Groups are essentially groups of users, and each group has an interactive scene assigned to it. So, as long as that user is in that group they'll see that specific scene. If they move to a different group they'll get a different set of buttons.

## Firebot Auto Grouping
Firebot has a unique feature in which it will automatically group your users into several key groups if they're in use. For example, if you want one scene to only show for moderators you can do that! Just go to the general settings tab for your board and edit one of the scenes to show for moderators. Firebot will take care of the rest.

### What are the technical details of Auto Grouping?
Firebot will auto group viewers at 10 viewers per second. This means that if you launch interactive with 60 people in your channel, it will take 6 seconds before everyone is in their appropriate groups. So yes, there is some delay as Firebot makes the api calls needed to find viewer roles for each person.

Beam limits Firebot to 1000 requests per 60 seconds. So if you've got a BUNCH of viewers (or a good amount of people refreshing), it may take awhile to group them initially.

Each time a new person joins they'll be put on the 'default' scene until their group is processed. So, if a moderator refreshes, for example, they'll be re-queued until Firebot can process them again.

## Custom Groups
You can also manually create custom groups. This is done via the Groups tab in Firebot. Firebot will always look to see if a user is in a custom group before adding them to any place else.

So, for example, if you add a Moderator to a "Super Cool Group", they will be placed there instead of being auto grouped into "Moderators".

Creating custom groups means you can give specific people special interactive features that no one else can see or use.

## Anything else I should know?
Yes, do not create custom groups named after Beam roles. (Staff, Pro, Moderators, Subscribers, etc...) All of these groups are handled automatically by Firebot. 
