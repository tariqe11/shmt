1. Share price: After the refresh don't save it. We just wanted to know whether the latest share price is available or not. If it is available we will capture it in output but we won't save it. We will cancel it and continue with the process.
2. Firm contact (firm or contact field): This is something the extractor, German processor, did. When I went and checked inside the Why Not Investment UG filings, it turns out to be only a single shareholder and it has been held by the person. I just found the ID and added the name as well but still it is mentioned over there as form. For this I will explain in detail in the input filing process under this.
3. Add captables panel: Yes all three should be left empty. It shouldn't be touched.
4. Filings to tag: Yes it is always the AOA and LOS which are available in the input file. Which details will be available in the input file? You might have also seen it in the Excel which I fed to you. Maybe in the reconciliation sheet you may be able to find it. Check that once and we will include that as well in the input file. The captable date will be the date mentioned in the filing name. If you see at the end of the filing name, the date will be there in a DD.MM.YYYY format so it would be like that. No LOE should be tagged with the filings for Capable.1. Very important: additional merge for contacts which didn't show up or were mentioned as "no result". You are going to add those as additional individual investors. You have to add each separately, each contact separately. When it comes to combined contact, all the data under "no" which has been summarized, you can see it in the Excel. Those have to be single, treated as one, so one investor. Since it has been already combined, no need to change anything. For individual contacts which have a "yes" tag and are not popping up in the Qura, you have to add them each singly.
6. QR name: Sorry instead of mentioning Qura, I just mentioned this QR. It is C-U-R-A, cura name.


Filing for input to be saved. As you mentioned in the German Python script, we can include it. I wouldn't recommend that way. The reason is that it is a good build. I didn't want to change anything over there.

What we can do is there are two ways. As I said, we are inputting for the process:
1. Giving the file name in the terminal.
2. Giving the file name via an Excel input, which is available in that specific folder.


If it is a single one in the terminal way, what you have to do is go to that particular folder where the Excel source, which I saved and which I worked on, is there. You have to refer to that, extract the data from there, process it accordingly for our particular use case, and keep it in the folder path. I will give you those paths.

Likewise for bulk processing in Excel input, you have to first do this process and then do the next steps as mentioned. The reason is that you can use any format. It can be a CSV, Excel, JSON, or whatever file format is compatible, most reliable, and easier to process and understand for the system. We can use that input file type for that. The input file has to end with the same name as the file name, with _CURA in capital letters. 

I have given you all the details, and for the contact which you asked for in the run report, that contact pops up. Instead of that I thought it had no contact shown for the ID. I pasted it over there. I forgot.

Apart from that everything is the same. If you have any more doubts or still need some resources or have any questions to ask, ask them. If not, if everything is good, then let's proceed with the bill. 