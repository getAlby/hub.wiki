Alby Hub's App Store is a list of ready-to-use, interesting software and websites that can be connected to your Hub to programmatically use your sats in an easy and controlled way. Thanks to open protocol [NWC](https://nwc.dev), Alby Hub can be used by multiple apps and people.

![image](https://github.com/user-attachments/assets/ee1ceb9d-4e52-4a76-9cd0-c65a90e2fc34)


Alby Hub is completely open-source. If you want to submit new app to the Hub's Store, please do it directly to its code, becoming our contributor. Please follow steps below:



# Prepare information about submitted app

**id:** 
simplified name of the app, with hyphens instead of spaces, _ie: **"your-app"**_

**title:** Name of submitted app, _ie: **"Your App"**_

**description:** One sentence description of the app, max 30 characters

**webLink:** URL to homepage of the app/project

**playLink:** Link go Google Play marketplace; optional

**appleLink:** Link go Apple App Store; optional

**zapStoreLink:** Link to Zap Store; optional

**guide:** Short, step-by-step instructions on how to link submitted app, via NWC connection secret provided by Alby Hub, formatted with HTML

**logo:**
A .png file displaying logo of submitted app; dimensions 200x200; compressed below 2kB; filename "`id`.png"

This information will be used to render a card like this:
### Example final effect:
![image](https://github.com/user-attachments/assets/ba08db39-3fc5-46ba-8519-25619131dced)


# Work on a fork of getalby/hub master branch

Upload the logo file to `src/assets/suggested-apps/` ([link to master](https://github.com/getAlby/hub/tree/master/frontend/src/assets/suggested-apps))

Edit the `/tree/master/frontend/src/components/SuggestedAppData.tsx` file ([link to master](https://github.com/getAlby/hub/blob/master/frontend/src/components/SuggestedAppData.tsx))

Create new object `yourapp `and fill it with the app info, according to the existing structure.

see example: 

![image](https://github.com/user-attachments/assets/f74ed1d7-e293-4a95-9324-bacccb6ba5e9)



## Submit 
getAlby/hub/tree/master/frontend/src/components/SuggestedAppData.tsx


Make sure to include your app in the alphabetical order
Make sure your new lines of code corresponds to the file structure, and there is no interpunction missing
Make sure to add line `import yourapp from "src/assets/suggested-apps/yourapp.png";` after necessary modifications in the front section of `SuggestedAppData.tsx`
Don't be afraid to make mistakes!

***

💙 Thank you for your #opensource contribution! 

Join [Discord](https://discord.nwc.dev) server of NWC app developers and users
[List of all compatible NWC apps](https://github.com/getAlby/awesome-nwc)
[Alby Discover](https://getalby.com/discover) - explore the world of Bitcoin Ligthning & Nostr apps
