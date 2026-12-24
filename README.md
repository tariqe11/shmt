Okay this is such an important question. Sometimes there might be possibilities of duplicates. For example it might be a name of a subsidiary which belongs to a parent company but that subsidiary might be sold to some other company as well later. If we just consider, "Okay this would be the parent," then obviously it will be wrong.

In this case how did we verify that? It says Blackbox Mission Critical Services. Before doing any sort of further research on the internet, it is good to look at what our internal data has, basically the portfolio which is acquired by another portfolio in this case. Again that acquirer got acquired by Backbox International in 2014 and we can make a query to the Metabase or somewhere about the acquiring company. If we do that then we'll get this information. This piece of information will be really helpful.

Now we have pieces of information, which are Blackbox Mission Critical Services and SCAU, and again the name itself is saying that this company belongs to that.
1. Critical point.
2. We can always check the memorandum of association or annual accounts of this company, the end of the company, the top-line company. There as well it will be mentioned on the last page, mostly who is the ultimate controlling party. In that case as well we can find it. If you want more accurate sources we will go for their annual accounts. It is a public company. We will go for their annual accounts and try to see whether it is mentioned as a subsidiary or not. Sometimes we do give double-quoted searches for this and will try to find how it has been linked to it but in this case it is very much a straightforward one so we took this.
3. Importantly how we have actually selected these two things: while we are looking up the acquirer company, we got to know that that acquirer company got acquired by Backbox. The company is tagged over there on that date. We can take that form ID from there as well. Or if, for example, that is only in a press release available and we found it only through web research, the acquirer's acquirer is not mentioned in our database. Say, for example, the deal is not updated yet. Sometimes there are some possibilities. In that case what we will do is go into the CRM and try to find the company by inputting its name. Sometimes we get the exact match, sometimes we get the groups, and sometimes we get what we say. Their prior name might be added or lots and lots. Sometimes there might be multiple search results, like one with, for example, if it is a London bank and it has private equity, and another type as bank, another type as asset manager, and another type as custodian. In this case how we will choose is only done by the analyst as of now. It is also doable but as for the build don't make it overcomplicated. Stick just with this one and we'll decide these things about how to exactly find the company later from the database.

By the name itself we can tell that, in this case, Bagbog Mission must be a subsidiary of Bagbog International PLC but need not necessarily be one. How can we verify that? This can be simply, very simply, done by referring to the annual accounts, the snip, and the actual PDF I have attached over here. Along with that we can do some more research, like connecting the data points and secondary research as well, and we can verify this. That would be the answer. And yes, say, for example, in our database primarily we only capture the actual company. Microsoft may have lots and lots of subsidiaries registered across the globe but that doesn't mean we have to capture all those legal names to show it over there. If we are saying Microsoft Offshore One Limited as the shareholder, ultimately it is Microsoft. In Princeton Pro showing Microsoft Offshore One doesn't make any sense. If we just show Microsoft then it makes more sense.

That is why, to keep things simple, we started only capturing the actual companies, actual investors, and not the vehicles. These legal entities are sort of for an investment tunnel setup or something. That is the reason.

One more reason is that since we already have it in our database, we were not creating it. It has been created as a black box and we have connected all these dots and found out that there is no need to create black box mission-critical services as a separate legal entity (because it wouldn't make any sense). 


2. To answer this question this is something that evolved with the process. We started only capturing captibles, whichever have updates in the UK jurisdiction. This is specifically for the UK, I am telling you. For other jurisdictions it is the same but slightly differs.

For the UK what we did is, whenever there is a shareholder update, they file a list of shareholders, CA 01, with updates. They are also obligated to mandatorily file CS 01 even if there are no updates as well. For those cases what they will do is file that particular CS 01, saying "no shareholder list" or "no change in shareholders" or something like that, and file it.

Initially when the process started, we were not at all capturing these. Later what we did was to show it in the pro: actually we are timely and we are capturing timely data. We started tagging that. For example if 2017 has no updates, we'll download the 2017 filing and we'll tag and create a 2017-dated cap table, whatever date is mentioned in that filing. We kind of clone this data from whichever is latest. In this case it is 2016 to 2017 and we make it capturable by tagging 3 filings.

What are those filings?
- First line of company of 2016
- Second line of company
- The final line of company, which is the top co company having the actual shareholder list
- The third one, which has no updates


We will tag it and will prepare the capturable. That is why the 2024 and 2025 exist. It has 3 filings tagged to it.

The reason is this: if you ask why not 2017 and 2019 and all have been tagged, this new update has been implemented in late 2024 and early 2025. That is the reason we only captured this.

Hope I was clear with this. If you have any questions on this, do ask. 

3. Those, when we checked, even though they were mentioned as "with updates," as you can see from the snippet, it has three pages. Sometimes three pages as well do have a shareholder list but in this case they were blank. Sometimes this as well happens in the UK. They say it is "with updates" and there won't be any information available inside.

In that case when we check, say, for example, if I was checking on 2024 to prepare the cap table, they say 2019 has an update. When I clicked it, no data inside. I went to 2017 with updates. It also said that has been "no information." I went to the next one, which is 2016. There I found it.

I hope I answered this question. If you have any doubt ask on this as well. 


4. These rules have already been updated completely. Everything, in and out of preparing the cap table (how to handle, which one to consider or not), has been entirely updated in the UK as well and in Germany as well. The rule is the same for most of the jurisdictions. Some places may differ but not this one.

If we go and do the detailing again and again, it will become a sort of messed-up case. The reason is that one may say a little bit differently and our logic may say a little bit differently. That little bit of difference will affect the build, which I really don't want.

We have Captable UK, Captable something script as well, and German Captable script as well. We have those very well. The rules are defined and we have an .md file in case any fallback wants to go through the AI route. In that as well we have prompts and how to handle those things so it is well handled. I really don't want to go into too much detail about the things which we already finalised and file naming. 

6. Yes it has to be saved under the same name but one thing we will change over there is the date. It will remain the same as of the registry and the registry number. Lastly we'll add the registry number_UK for UK-specific filings, which has also been included in the logic. We will capture that and update it to our Cura 

5. 
Basically there is no such linkage of the deal to a captible. That is very much German-specific and we have dropped that plan right now as well. No captible will be there. There is no such link as well. It just mentions the deal ID and we are dropping it off as well. The UK from the start of the project: this is not a process so it shouldn't be considered. This need not be worried about 


7. Yes you are correct. We can say that but ultimately let's do one thing. We can put cases as something like case type:
- type 1
- type 2
- type 3
- final type has this acquirer got acquired, something like that


If we want to go into too much detail, midco cases, and sometimes what happens in midco cases as well in a holdco company, it will be, again, a redirect to some other midco (because the PE companies who previously invested in this portfolio have taken exit and there is a new PE company that has taken control of this portfolio). In that case what happens is, from the topco, again, it redirects to some other midco companies and it goes. 

8. Okay this is something really, really important. We will be considering only the sources, primary sources. Say, for example, a news article saying that the acquirer got acquired. The portfolio name: sometimes the chances are they will mention it over there. If not, as well, I want that link first, the primary source, and we can look into the annual account.

This is the most primary source and something which we can have access to. Instead of doing more and more research just to find the connection, we will be able to, what I would say, look into what we actually have.

The annual accounts, you can check two:
1. The latest one. Say, for example, this is 2026. We can check the 2026 if it's available and you can check who the ultimate control is or whether there is any mention of this acquisition and the date, the time frame when it actually happened. Say, for example, the first deal, the actual deal, happened in 2011. Check the 2011 one.
2. This CSC's width of updates in 2014. The obvious one is 2014 only, 2014, 2015 only. Check 2014 and 2015 based on the date. Sometimes the update may be reflected in the next year if the filing is filed prior to this acquisition or this transaction in case. These are the documents which need to be checked and I will share those documents as an example here. You can go through it and you can uncover a lot more details from it.
3. It comes to the third thing. Say, for example, by internal sources you are not able to find any clue. Then what you will do is you go and do research. I want to add one specific thing to you: when it comes to web research it is not just about giving some keyword logic. Say, for example, portfolio name plus acquirer name, portfolio name plus whatever mentioned in the CS name. It is not such that. You have to connect the dots. The first result will tell about the transaction: your portfolio plus the acquirer name, when the transaction happened, and how it happened. In the next one if we put the portfolio name and what has been mentioned in the topco company, it will give the search result. If there is a connection between those two, it will directly give it. If not it won't give it. In this case we have these two:1. Has something.
2. Doesn't have anything.


We'll apply the third logic: Is there any connection between the acquirer and this company? Sometimes the acquirer may have a different name, a subsidiary, or hold shares through their sister company. These sorts of things can happen. What we will do in this case is put the topco company that is mentioned in the CES and the acquirer name. In this case we got to know that the acquirer got acquired when we searched about this.

This is how we connect the dots. Sometimes for extra verification we can do: Who is the CEO at that time in that acquired company, the portfolio acquirer, not the acquirer's acquirer, the portfolio acquirer? When we checked it is the person and he is also mentioned in the person with significant control as well. Sometimes the title matches but mostly it will be just director so that wouldn't be a problem. If the person is mentioned over there, well and good.

Sometimes names like David are mentioned as Dave on the web and actual exact correct name David will be in the registry, which doesn't mean the person is different. For these sorts of things we heavily rely on intelligence and that is where the AI comes in. The research part which we are doing is not just what we can say: one step, next step, next step. It is a sort of connection.

One search: we got some result, we'll have it. Second search: we get some result, we'll have it. From these, in each research, we will try to connect the dots, make some connection, and route our research that way to prepare captibles, in this build as well, our primary focus should be on the research part. The reason is that all the logics of captibles, how to handle share classes, how to handle name mismatches, and every single detail are in the build. The only part which is missing is the research and the research knowledge.

That is what we are building now, and exactly telling a human how he does the research is what exactly we are doing. This research will be the same for all the jurisdictions. This methodology won't change, which is all about finding the connection, finding the link between the portfolio company (means like this, whatever is mentioned in the deal) and the CS, and finding the right investors. Once this research part has been solid (meaning all the logic of how to do research, how to actually find it, what all sources to check, what all data points to check, and connecting these data points). And when it comes to research, the way the databases are connected in the HTML is just like what I showed you as an example. Similarly we'll try to find using the knowledge to do the research. The sort of knowledge is what we are building for our agent to do it.

It is not just, "Okay, this keyboard plus this keyboard, this keyword plus this keyword combination." No, it is the knowledge of sense, of understanding the things associated with the portfolio, with the investors, and which data we have. It then goes and finds the relevant sources, whichever have been available on the web, and tries to connect it to find the actual relationship, which is not captured in our database.

Say, for example, if in this case the acquirer's acquisition is not captured, these sorts of connections we have to find cannot be found only by writing more and more Python logic. Actual intelligence, that's what matters sir, and these are some of, I would say, edge cases. Not so much of an edge but sort of an edge case. The reason is that they are primarily for captibles preparing.

In the case of acquisitions it has been redirecting to multiple companies. Instead of just marking them as holding companies, we have to do the actual research and find it. For new companies where there has been no such data point except the company name and a few details of the founders and things, there won't be much information.

If not we won't be working with those profiles. Deals we will be having but apart from that we won't be having the previous capturable data and all. In these sorts of cases we need to do the research to get the data. That is what actually we are doing here.

Let me know if you want further details on this. 