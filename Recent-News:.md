May Update: 

Working on: 

Encoding Motherhood: 
I have been trying out methods to encode the mother-daughter relationships in the diary. Building on my experience in analyzing the narratives in the Neuroaesthetics study in the DHLC, I'm initially looking at encoding pronouns. Currently, I'm considering the possibility of combining a tagged pronoun with attributes (basically secondary labels in code) labeling who is the subject, and who is the speaker (this draws on terminology from the TEI drama mode, used for tagging plays). With this method, I could also, or alternatively, add specific xml:id tags to each pronoun to indicate its referent. The goal here would be to tag the moments where Gaskell is writing about Marianne, or writing about herself, etc. and to do so in such a way that I could pull that data to create some sort of data visualization graphic showing the interrelationship between self-writing and mother-writing in the diary. It's all very tentative right now, but that's where I'm headed. 

XPATH: 
I completed my course in Xpath, which allows me to use expressions to search through the document to find things, or to count them. A minor accomplishment here: Using a function called "format-date", I was able to generate a list of the dates of diary entries. This was particularly useful since Gaskell didn't include days of the week in each entry. 


Screen clipping taken: 5/17/2018 1:32 PM


produced this list: 
Tuesday, March 10th, 1835; 
Tuesday, August 4th, 1835; 
Sunday, October 4th, 1835; 
Monday, December 28th, 1835; 
Thursday, February 4th, 1836; 
Saturday, November 5th, 1836; 
Saturday, December 9th, 1837; 
Sunday, March 25th, 1838; 
Sunday, April 8th, 1838; 
Sunday, October 14th, 1838; 
Sunday, October 28th, 1838

XSLT: 
I am working through a course in XSLT (the transformation language) which Dr. Beshero-Bondar uses in her courses. I've been able to do a couple minor things in this. So far, I've used an identity transformation to make minor changes in an XML file. When I finish the exercises, I hope to be able to use xpath to pull the content of my `<persName>` elements to create the prosopography file. Then I can update my schema to reference the xml:ids I've created for people in the diary so that they are recognized entities and no longer fire errors in the code.

