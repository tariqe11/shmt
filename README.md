Before building any sort of agent with harness capabilities, I just wanted to let you know about the greater and wider vision of this project.

If you compare the UK captives to Germany captibles and with a few other jurisdictions' capital knowledge files, they do have one similarity: all of them have just three columns:
- share class
- investor
- number of shares


Apart from that:
- the approach in the extraction
- in validating the data
- the sort of filing which is used
- how the timeliness has been handled
- holding company cases
- midco bitco cases
- special purpose vehicles
- a lot more


All of these things change slightly differently in other jurisdictions. The main reason behind all this is the accessing thing and the knowledge about the sources but here in Prickwin, having the ultimate advantage, which is the already collected data, we will be able to connect certain things and make it happen.

Say, for example, recently I came up with a case in the UK especially. There is a holding company which is based outside of the UK. Whenever these sorts of cases come, only the analyst can handle it. The reason is that in this case it was registered in Jersey and while checking the Jersey filings, all the shares were being held by the acquirer. A generic agent, or even a harness agent of course, will throw this sort of a response.

What are we trying to build? This is the most important question.

This automation project is layered into verification, extraction, cleaning the data, research and extracting the data which we already have in our database for the matching investors 

And right now most of them are very much fragmented. If you see, the German is the latest, very much the latest one, and really a good build because it can have access from the meta base data and all. Its performance is better. The way it does the research on the internet is also quite good comparatively, not at an analyst level, but at a level where the quality of the outcome is comparatively good 

The ultimate project of this one is to make sure we're going to simplify all the process. I know each company has its own sort of extraction method. In the UK we have APIs so if we just input the company names or whatever detail, it is just going to go:
- Search the company.
- Check what is available in the database.
- If it is a new capital, it prepares and gives all the data.
- If it is a holding company, this is going to find what sort of holding company it is, check the deal (what sort of deal has happened, whether it is an acquisition or something), and it may check the articles of association (which are the latest filed ones) and other prior filed confirmation statements.


All these things and then we can make decisions on how to proceed in CAPTAIN preparation, where to stop, and all. But this sort of flexibility, we may not have in all the cases 

But we do get bits and bits of data from many jurisdictions. Mainly the way we connect is that we do secondary research and take some data points, even some second resources, and some primary sources confirming it. We kind of connect it with the deal we already have and then make the decision 


This one is fully about captibles and what I want the first harness agent to do is that it has to learn from the already prepared data which we have. This means we have the same data uploaded and validated in Cura, which is available and prepared by me, and we also have the data: the filings and what all filings have been tagged. Some cases have three filings and some cases have four filings.

It has to understand why it is being tagged like this. What is the reason? What's the purpose behind it? This sort of understanding is because, from an analyst perspective, whenever we open, we know but this sort of in-depth understanding is not mentioned anywhere. Even in the SOP we kept it much simpler, to be making sure that we were handling the edge cases while we are very well with the flow 

I have Excel available locally. I have very few PDFs, maybe available locally, but especially for the UK we have an API. We can connect and we can retrieve whatever filing we are exactly looking for as well. Or if possible we can take it from our database as well.

Unlike Metabase, we have data in Metabase but the actual file, I'm not sure how to retrieve. We'll try to find it but for this UK-specific one we'll keep it simple. We'll use the API key, we'll compare it, and then we proceed 

Okay what ultimately has this harness agent to do? This harness agent has to check the data which is available in our Qura (all the data related to the company) and analyse and learn how it has been. It has to ask questions if it is not sure of something, like how this capital has been made, why this decision has been made, and all these things.

Unfortunately since it's a larger volume of data, I am not able to feed every data point with validation and input. When it consolidates, when it identifies and asks, I will be able. We have to identify the potential companies from the list. I'm really not sure how to identify those because I have n number of captables prepared and I am one of the most contributing persons in that captable team. It is really really hard to pick.

I want your help in identifying those sorts of companies for a better knowledge build. We have Excel's local as well and we have sources that can be pulled from databases as well. We will decide.

This AI harness agent has to have the first agent, which can identify: "I want to know all about this company." One agent identifies all the data in it but it won't be telling the another agent, the third agent, what all he knows. This guy is going to get the raw filing, whatever is available. He is going to extract, clean, and then prepare the cap table.

A lot can happen. It can be a holding company case or it can be anything. When he prepares the cap table he has to confirm with the above person, saying, "Hey I prepared the cap tables. This is the data," and he has to validate whether it is correct or not. If not he has to tell, "Hey it is not correct," and identify.

Say for example, in the case of a holding company, he may say, "Okay this is the holding company. I created the cap tables." That agent may not know but this guy has to tell, "No this is a holding company case." Why is it a holding company case? How does it become a holding company case? How on all can you identify? Especially in the UK we see how to identify. I will tell the steps here.

There are a lot of fields. We can check the person with significant control for a much quicker verification.
- If it is an acquirer company it might most probably be mentioned here.
- If it is a founder-held company, majority shares, founder, or majority voting shares, his name will be mentioned over there.
- If there is some sort of a PE company which has been taken by other private equity or something, very rarely those private equity executives' names may also be mentioned here.


This is one thing. We do check the articles of association filed prior to the cap table and we do sometimes check the shares issued as well. For cap tables we may not need the shares issued. 

And we do check the nature of the company, which will be mentioned in that same UK, saying what sort of activity it is doing, whether it is a consumer company or a holding company activity. It will be mentioned over there so we can take it from there as well.

In the AOA the ultimate parent will be mentioned with lots and lots of details about control, access, and everything. But we primarily require controlling and who is actually holding the company, which can also be found in that. 

Next thing is the research. Once we validate whether this is a holding company or not, the decision can be made based on this first and on whether it is the right company or not.

For example it might be mentioned as a company based in the UK but that company has been operating in the UK. Their holdings, or everything, is in Germany and in their portal as well they mention the German holding company only. There is no subsidiary or anything here because they are operating through a partnership let's say.

How do we have to find this?
1. We will go to the official current website and find, from the privacy policy, the imprint, or whatever sources, their legal name. We can take it from the first option.
2. If it is not found, if the legal name is not found, we go with the founder who actually founded the company. Whether they were currently active founders or not, we will try to match founders and current key executives. If it is matched we will try to track the same person. Mostly if it is a founder or someone, even if it is not the current founder, it means the founder has moved but his name will be mentioned in the director section in the UK registry prior. By these sorts of matches as well we can verify.
3. Importantly we can match it with the investors, primarily the deals and investors, whoever is being mentioned.


These are the three ways that we can confirm whether the company which is given is correct. Once it is being confirmed then we will start preparing capital. Then we will identify and come across cases like holding companies, special purpose vehicles, foreign-registered companies, acquisitions, and lots and lots more. 

I'm just telling it has to be: it can be 3 agents or n number of agents. You help me in planning it for a really better quality understanding so that it has to have the knowledge that an analyst like me, who has been working in Prequin for years, has to have.

When it does the first capturable, it is going to be hard for it. It will be like juggling a lot, going to the second agent, and asking whether it is confirmed correct or no: "What is it? Blah blah blah." It has to somehow find out the final company, prepare the capturable, and match it accordingly.

In this case I want to mention one more thing regarding contacts, especially in our current registry. There are few contacts which have had the ID changed. The contact is the same but due to some sort of a restructuring or something, they have changed the ID.

For contacts don't just exactly match the ID. It's fine. I'm telling this for verification purposes only but in the real build we will change the rule. For others IDs and name have to at least match, and on top of that it has to also match the share type, share name, share count, all the things. 

Tell me how we are going to proceed if you need any further data, resources, or whatever things to ask, because this is a sort of a model which we are building.

From the first company it may have a lot of doubts. From the first company do have some sort of an understanding, which is going to be used for the second company. The second company and the first company may be a little bit contradictory. It is going to analyse how and why and it's going to understand. A sort of a recursive self-learning method, it has to use to make this build work.

The reason for this is that we are building something which has been like what a real human does, because the AI now and the models have the capability to do so. The primary thing over here is the architecture and more and more knowledge about the data.

Why did we choose the UK? Two things:
- It is the most volume-contributing captible jurisdiction.
- Whoever has knowledge on the UK can work on any other jurisdiction, which means our agent is also going to be capable of preparing captible in any other jurisdictions.


Germany has been a little different when it comes to the number of shares but still all the research and everything would be the same.

When it comes to identifying the person, there are lots and lots of ways. I will tell them one by one:
1. We check with the portfolio company. Say, for example, the portfolio has two names: one is a legal name and one is a trading name. Take the example of Zepto. Zepto's legal name is something different so we will put the name with whatever name is mentioned in the CRM or Qura. We'll try to find it.
2. If not found in Qura, we have other fields, alternative names as well. We will try to match it with those alternative names and the names which we research. If not found we will try to match them with the investors.
3. You have to be very careful. In cases like VC-backed companies and all, for the majority percentage held, we will be finding some sort of an attachment with the portfolio company itself. In PE cases, due to majority acquisition or share acquisition, the founder may have a little bit of a share and the rest will be held by the PE companies through some vehicles. These cases are there.
4. Based on it it has to understand and take the effort to do the research but it has to make sure that it is not even skipping one contact.
5. Sometimes we do add contacts under unknown contact. That means we will just show the name but we were not sure what sort of a contact it is. Those will sometimes, very rarely, be majority and most of the time it will be minority shares that can also happen.
6. This is one method. We'll try with the legal name and we'll try with the company trading name. For example we also change the person's name as well. Say, for example, Christopher, George, and David are mentioned. This is the full name of a person. If you input this you may not get a result with all these searches. What we will do is search it with Chris and the last name, first name, and the last name.
7. Sometimes we do have this sort of short names as well. Say, for example, Elizabeth can be called Liz, Beth, and a lot. Sometimes they have put the surname just as a single letter, G. It can be Gary. Say, for example, the surname is Gary and he mentions David G, like that, or Dave G. Completely different. David, if you search with the full name David Gary, you may not get it sometimes, very rarely but if you just search with other combinations you do get it. This sort of casual names and things, we do try to match. On top of that we do try to check with the people, with the investors as well.

Say, for example, if any of the investor people has actually taken part in this round and invested. Mostly the PE company founders or someone, a PE executive, or they may very rarely have a share. Sometimes it can be totally not casual and normal: an angel investor or an HNI. Instead of a vehicle he may just use his own name and make an investment as well. That also can happen.

Those will go under unknown because that individual may not have any sort of association with the company. Still we got the sources but we were not able to relate him to our company. What we usually do is we get the LinkedIn of that person. Once it's been verified we'll try to match it with our database, whether this person is available in our database or not. If it is available we'll tag the person instead of unknown. If he is not available then we'll tag him under unknown.

You can also try to match with the transaction, all the deal transaction lead partners, whether they were mentioned in that cap table or not. That way as well we can take the match. These are all the ways to identify and match individual contacts. If not found with all these matches then we probably add it under unknown.

Say for example, sometimes the wife of the founder will be mentioned as having half the shares, 50%, but we only know the founder. Since it's a majority as well we cannot just leave it since the surname would be the same and we will be finding some sort of a relationship in other PR as well, like "his wife." In this case fine, we will be having the source and then there is no other way. We have to add it under unknown.

Especially in the UK we have one more case as well. If the person has been registered or mentioned in the registry after all these steps, if the person is mentioned in the register under the director section, we do add him as a director. 