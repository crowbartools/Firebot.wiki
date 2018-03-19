This page details how to use the IFTTT script (found [here](https://github.com/Firebottle/Firebot/wiki/Custom-Script---IFTTT)) with Philips Hue. 

1. Follow the steps on the [IFTTT script page](https://github.com/Firebottle/Firebot/wiki/Custom-Script---IFTTT) to make sure the script is added to your button/command of choice.
2. Head over to https://ifttt.com
3. Create an account and login, if you haven't already.
4. Go to **My Applets** > **New Applet**
5. Click the blue ✚**this** button.
6. In the searchbox, search for "Webhooks" and select the result that appears.
7. Click the **Receive a web request** trigger (the only option).
8. You will see an **Event Name** text field. Input whatever you want but we recommend using underscores_ instead of spaces. (IE "button_pressed", "change_color", "dim_lights", etc). Remember what you input because you will need it later in Firebot
9. Click **Create Trigger** once you inputted your event name.
10. Click the now blue ✚**that** button.
11. In the searchbox, search for "Philips Hue" and select the result.
12. If you haven't connected your Philips Hue account to your IFTTT account, you will see a **Connect** button. Click that. Otherwise, skip to step **#14**
13. Follow the steps in the popup to connect your Philips Hue account to IFTTT.
14. Once Hue account is connected, back in IFTTT you can select the Action you want this applet to preform. Select whatever one you want (ie Change Color, Toggle Lights, etc).
15. After selecting an Action, select what light and customize the other parameters for the Action (ie light dim level, light color, etc).
16. Click **Create Action**
17. Click **Finish**
18. We now need to get your **Webhook Key**. To do this, go back to **My Applets** > **Services** tab.
19. Search for "Webhooks" again and select it.
20. Click on **Settings** in the top right corner.
21. Under the Account Info section for Webhooks, you will see a **URL** field. Copy that url into a new tab.
22. When the new tab loads, at the top you'll see a big **Your key** field. We will need that key in Firebot. (If you wanted, you can also test your new applet by typing in the event name you created on step 8 in the {event} box and clicking Test at the bottom.)
23. Open up Firebot and go to IFTTT script settings for whatever button or command you put it on.
24. For the first setting **Insert Event Name here**, please input the Event Name that you defined on step **#8**.
25. For the second setting **Insert IFTTT Key here**, please input the Webhook key in the new tab from step **#22**.
26. Fill out the remaining settings to your liking and save. 
27. Done! Repeat the steps to make various different actions for different buttons/commands!