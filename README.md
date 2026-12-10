GPT, like the way we uploaded filings in Cura and a few other things we did with Cura, now in this build we are going to upload Captable to Cura. I will guide you step by step on how to do that process and I need your help in making a few decisions on this process.

What we are currently going to do is:
1. I will explain to you the process of how I manually do it, what all the challenges will be there, what all the fields are, and how the data is stored. We'll see that first and if you have any clarification on that or on the things which I mentioned, do ask.
2. We will figure it out in a way that the automation or the Selenium model is comfortable doing, maybe exporting the required data in a structured JSON format or something, or exactly keeping the Excel as it is. This is the way we can do it.
3. The important thing is that it has to run in the background. It has to open Chrome and do all the things: upload, type, and all. I will also be working on the second screen, my primary screen, where I will be focusing on my work. It has to allow me to freely copy-paste things from the work which I am currently doing and type the thing which I want to type. It shouldn't interfere with the automation. For example if the automation is typing something and I was on my keyboard and I was typing in some other word page or something, it wouldn't interfere over here and mess the flow of the automation.


These are the three main things. 


Let's move to the build. As you can see this is the URL of CapTable and filings. Each has been following a pattern. Only the pro ID or the form ID, we have to change as per the CapTable, which we want to upload or update, whatever the data.

For the CapTable it is already available in the Pro. The filings are already uploaded and they are ready.

Your job is to:
1. Go and change the relevant filings for that particular CapTable from "turn on Pro issued" to "turned off".
2. Turn it on and then come to the CapTable page.
3. Click on the "Create a New CapTable" icon button, which is mentioned over there.
4. Enter the CapTable date the same way you were doing for filings. While uploading filings you know how the date input has been structured so you have to follow the same over here as well.
5. Select the date and tag the filings. All the filings associated with that particular CapTable, you have to tag them.
6. Click on "Save CapTable" and once again review the CapTable.


What happens is it creates a very new CapTable. Now you have to change the view from "Update" to "View" and click on the created CapTable. It takes you inside the CapTable. Everything will be empty over here.

The first thing is to add share classes. That is the very first step:
1. Click on "Update" in the top-right corner and click on "Add Share Classes". Click on the "Add Additional Share Class" button. A popup will appear. It has "Share Name", "UPPS", "CPPS", "Currency Value", and "Share Type". We have to only select/input "Share Name" and select the share type. There are three share types only: ordinary, preference, and undisclosed. In the input you will have the detail of it so you can do it.
2. CPPS and OPPS are auto-populated fields so you don't need to do anything. One thing is that you have to make sure to click the "Refresh Share Value" button, which is available in the "Add Share" popup slide. You have to wait for 10 to 20 seconds. Sometimes it takes much longer to reflect. You have to wait that time period and, for example, the values automatically appear. Each latest share price will also be turned on. The only thing you have to select over here is the share type.


Once it has been automatically populated by the trigger, which we did by clicking the "Refresh Share Value" button, there is an important point over here. Sometimes the share name will be multiple. For example it will have pre-seed, seed, comma seed, like this as well. What you have to do is choose any one, any one which is latest. For example series A1, A2, and A3 are mentioned and here your preference has to be series A3 because mostly after series A1 and A2, A3 will be issued. Like the same: series B1 - a Series B1-b choose series b1 b and like the same sometimes common shares will be mentioned or sometimes very rare undisclosed may come up and sometimes very rarely A1 ordinary, B1 ordinary, and C1 ordinary come. In this choose C2, C1 ordinary, and remove all others, ordinary and all. Sometimes it can be even very trickier. Sometimes it can be ordinary, unordinary A. In this you have to choose ordinary A, not just the plain ordinary. This is the pattern.

If in any case you are not able to take a call based on the values which we have, like trigger or decided upon, the logics, you have to do one thing:
- You can call an AI endpoint which we are using in any of this run build. Wherever you need help or need any assistant, you can call the AI endpoint and ask it to give a simple prompt to analyze what has happened wrong or something in this sort of situation, or else.
- You can entirely skip the refresh button.


How to do that? Once you are not able to take a call on which share class to choose, simply you can close the Add Share Class option and it will ask, "Exit without saving?" You have to click on "Yes, undo changes." It will come over.

Now what you have to do is:
1. Enter all the chat classes without clicking the refresh button in the data which is available for the cap table and add all the data. In the output mention that "not able" share class or latest share price has to be checked. You can just mention it over there. I will come here over once and I will check it. This is the very first thing and once the share class has been added, you have to click on "Review Updates" and then click on "Submit Updates." What will happen is all the created share classes now will be saved.
2. Adding investors: the same, click on the "Add Additional Investors" button. The add investors popup pops up in the side panel and it will have Investor (Firm), which is used for adding organizations. We will have Share Name, which is a dropdown option, and all the share classes we have added will pop up over here. We will have Number of Shares, which is the number of shares shown in the input file, which has to be inserted over here. Another column is Investors (Contact). These are individual investors' contacts. Additional individual investors have to be input over here. In your input file itself you will have the data, whether it is an additional individual, individual contact, or a form. This data you will have in the input.
 

Now here comes the trickier part, which is inputting the data. It is easy to select the share classes (straightforward because all the created saved share names will be over here) and it is easy to input the number of shares as well (because it will be the same as what is available in the input file, whatever it is, Excel or JSON).

But the investor form and investor contact, where we are going to input the IDs, is the place where it gets trickier. Let me explain why. 

First focus on the investor form. Let me explain this.

Usually whenever there is a form, we input the exact ID in that input box but unfortunately what happens is, say for example, the lookup has been set in such a way. Even if you input the exact value, it is giving all the possible options.

Say for example, if a firm ID is a company having an ID of 14, just 14, and it is starting with the name, example: X Ventures, what happens over is that it will show all the possible firms. Say for example, firms which are starting with the name 14 will also pop up and the ID 14 will also pop up. Not just the exact ID 14 will pop up but along with that the number 14 in the middle of a form ID 111148. If you see, in that 14 is in between and this will also pop up.

This is a really big issue for this automation and this is a challenging part as well. As an analyst how we will proceed in this case, as owners, is that this sort of incident happened. We will switch to the firm name mentioned in the next column. You can see it in the input example. The exact name, how it is mentioned in Cura, how it is available in Cura, will be given in the input file. You can fully insert that into the investors and it will give only the exact result.

Here as well sometimes it gets trickier. Say for example, a company like X Bank: they were into multiple profiles. They were having:
- a custodian profile
- an investor profile
- a private equity profile
- a portfolio profile as well


If we just mention X Bank instead of ID because ID has been giving multiple results or something, we will get these many. In this as well we have to select the right one. This is where the combination of ID and that investor name helps.

What happened was:
1. We will input the ID, say for example 14, and we will wait for the search option to appear.
2. It will take a little bit of time to load all the possible results.
3. Once it pops up, instead of selecting, we instantly (remember this: instantly) give the name, that is, the text.
4. Once you just give that, the exact result matching that, only one, will appear but it will stay for a few seconds.
5. When it appears you have to select it.
 This is how the industry form has to be added or the search box works. 


And there will be an option to input additional investors as well. There is no separate ID available for that. It is a text field. Instead of providing an ID you just mention the additional investor like mentioned in the input file (exact name). Only one option will appear. Select it and select the share type and then input the share values. 


Now let's move to investor contact details. 
As with the form, contact is also very much the same. Currently with the production, there is some issue as well, especially with contacts. Let me explain how to handle it. 

As I mentioned, for most of the time you will get the exact result for the contact ID which you are providing. Sometimes if the ID has been like older ones, like just 14, 15, or 1001, some of these sorts of series instead of a 6- or 7-digit one, mostly it will give multiple results based on all the possible combinations of the search result.

Likewise what you have done for investor firm, you have to do it for investor contact here as well: the same, but sometimes even if you input the exact correct ID, it will show "No contacts available," something like that. No option will pop up. If that happens change to the name. The exact name, as it is available in Jira, will be mentioned in the input. Try to match with that.

Say, for example, instead of the ID you are inputting the name because the result is not popping up, say Alexander. For that the ID is 100. Let's assume when you input 100 there is no result but when you input Alexander there are 3 results, each having 101, 102, and 103 as their ID. The exact ID 100 is not there again.

As you can see in this case, what you have to do is add it under Additional Individual Investor. It also doesn't have any ID. It is also like the additional investor for the investor form column.

Very importantly for these sorts of cases where it has not popped up and you have just added it under Additional, I want a few things. In the output you have to give:
- which contact ID
- cost of this issue, what percent it has been holding of the total, not just all individual chat classes' total
- the name, QR name, and how it is available in the QR name


These three fields you have to provide me. And also say, for example: if you are not sure of any data or anything as such and not able to take a judgment call even with AI, do one thing: add it under Additional Individual Investor if it is an individual. If it is a firm you won't be having this so I'm not choosing this option for a firm, only for individual investors.

Add them as under Additional on their respective share class and then do mention whether it is an issue, or you are not able to take the call, or you are not able to identify. Give it in the output so that I can come over back and then verify it and change it. 

Like we did for share values, we have to do the same for individuals as well. We cannot add multiple in one. We have to add one by one.

Say for example, we input a contact name or a firm. Any one can be input at a time. We input investor. In this case let's go with firm and we selected the share class, first share class, say for example, ordinary. How many ordinary shares the investor held, we inputted that and now we clicked on Save.

What happened over was that it will be temporarily saved and another. Then again you have to click on the "Add Additional Individual" button to repeat the process for other values which have to be inputted. Once everything you have inputted, now you have to click on "Review Updates" and click on "Submit Updates".

Once you have done it, what happened over here was that all the values will appear. How you have to verify in the input: you will have the share class name and the share class total. You have to individually verify ordinary shares and its total, whether it is matching with the input value or not. Proceed with the value which is showing under the total section, whether it is matching with the total in the input or not, and likewise seat and total, total of all the shares combined as well.

You have to verify it and then mention in the output. Very simple. Don't mention all the share class names. Just mention:
- individual share classes verified or matched
- totals as well
- total share count
- share names matched


This I want in the output so let me know how we can do this project. 

I have inputted all the example snips. If you need further detail, sources, or data, do let me know or do ask me. 