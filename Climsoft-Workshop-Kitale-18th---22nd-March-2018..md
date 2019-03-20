## Day one summary

The workshop kicked off at nine o’clock with the introduction of the participants which included people from AMI, IDEMS, WMO and Manor house (Host organisation)
We then had a discussion on the objectives and the outcomes of the workshop. During this session Marcellin mentioned that the work is funded by UK Met office 
It was suggested that, it would be great if Manor House (the host organisation) could have a weather station and join the network of volunteer stations for KMD. 
Samuel, mentioned that this meeting had been long overdue and its great that we were all together to discuss the challenges and how to get ahead with development of Climsoft   . He mentioned also it was important to have a user centred system that meets user need and also meets the WMO standards/specification. 

Marcellin then made a presentation on background of Climsoft   . This included the history of Climsoft   , current Climsoft    govenarnce structure, current progress in development, the unique features of Climsoft     and also other existing OpenCDMs. 

During the presentation there was discussions on the need for Clismfot by African countries. This indicated that due to the following features/reasons about Climsoft   , a number of countries would like to install Climsoft. 
1.	Its open source hence very economical and hence very sustainable
2.	Uses simple tools that the met services don’t need to do an overhaul of what they currently have 
3.	It’s also scalable since it can be installed in observatory station 

There was also a small discussion on how R-Instat and Climsoft    link up together to complement each other. 
We then had Samuel Machua’s presentation on the latest Climsoft    installations of version 4. He outlined the countries that had it installed which include 
1.	Rwanda 
2.	Kenya 
3.	Lesotho
4.	Uganda 
5.	ST Vincent and Grenadines 
6.	Seychelles 
During his presentation he outlined the successes and challenges encountered in each country. He also made it clear that upgrading was now easy since a small set up could be used to upgrade the interface of Climsoft    v4 which could be sent via email to users for regular upgrades. 
Out of his presentation, there was a task :- Changing forms on real time due to needs for different regions, the new form for Caribbean and Kenya agromet.  A way to assign urgent tasks by Samuel to developers would be useful to get these kind of new forms done quickly. 
Presentataion 3
Samuel Kamau then had a presentation on Data operations at KMD using Climsoft   . Version 4 was not fully operational here, because they are still majorly using v3. 
He also highlighted the types of products they produce currently using Climsoft    and also some desired products- Gridded data. 
Out of this presentation there was a discussion on how to manage units in Climsoft   , a comment that even erroneous values in key entry form should be allowed to be saved(noncritical errors) but they should be flagged. In addition, it was desired that limits and inter element comparison to be done easily for better QC
He also highlighted the challenges they have faced in KMD in using Climsoft   . One of his wishes was that from the entry forms he could have an easy way of looking into gaps in data. 
Lunch at 13:30
We had a demonstration where Danny discussed the process of using GitHub and its importance to Climsoft    project
Challenges – Early is lots of work that is put in to make things work well 
He also demonstrated how GitHub is used in R-Instat and the kind of processes that any piece of work goes through before its merged. 
Mentioned the issues, importance of using labels properly and milestone to organise work that needs to be accomplished by some certain time. 
Maxwell then demonstrated the current work done on Climsoft    by AMI team on data entry forms. The new metadata forms were to be demonstrated later as the dev branch was under development and had a bug that had not been fixed. 
Finally, we had a round table discussion with the AMI team on the challenges and their experience on developing Climsoft   
Among the challenges that were raised included 
1.	There was no enough data in the database to test the functionality of forms (was agreed that there could be open data that could be shared, possibly generated data or some closed development data that developers have to consent that they won’t distribute)
2.	The database model was not made available to us in the beginning and so it was tough to get around things- Some of the decisions behind this 
3.	There was no availability of a specification document – we now have the openCDMS document
4.	Communication issues 
5.	Networked test environment 
Maxwell mentioned that his experience in Rwanda seeing the software being operational was an eye opener 

The tasks that came up from the discussions from the first day were 
1.	Customised data entry forms 
2.	Users and administrators to be able to identify gaps 
3.	Discussion on how to manage limits 
4.	Gridded products 
5.	Making it easier to complete metadata 
6.	Permission based interface 
7.	Settings – make software more flexible 
8.	Replacing grid in the form selection
9.	Discussion on merging of development branch 
10.	Data for developer testing 
11.	Tutorial database 
12.	Looking at the data model when we are all together 
13.	Setting up a network testing environment 


## Day two Summary

The previous reports of the meetings were to be shared on Github so that Climsoft users and those interested  can check out for any updates  
Ian gave a presentation focusing on the github’s  projects board feature, which gives view of whats happening with every developer on a  project .The feature allows the project contributors to give themselves timelines on a task and view its progress until its ready for review 
 We split into two groups. One group discussing on Data modelling Issues. The other had to discuss on possible ways for accommodating portugese and French translation on the data entry form labels and make minor changes on their sizes.
The team that was to make designer changes on dialogues did the following:
1 ) On all forms ,except metadata forms which had a bugs, labels were placed on top of combo boxes to prevent them from overlapping  into the combo boxes
2) Some user controls had to be newly aligned to give room for the lengthy English to portugese/French translated labels. However, there were some miss alignment in English labels to attain alignment for portugese/French translated labels
It was suggested that for checkboxes some long translations could be split into two lines
From the team on Data modelling issues ,it was agreed that:
1) No significant changes are to be made on Climsoft version four so that user don’t change the data model
2)From version four to version five,there would be changes in the data model
3)For quality control,history for each entry, and the operator who perfomed the change was to be recorded for future reference.
4)The would be a single observation table in later Climsoft versions
5)In version five of Climsoft,users will be required to import data from Climsoft version four and there would be repeated entry in the observation table
6)In version five there would be a working web application limited to data entry only but in version six web applications  would retire the desktop Cimsoft version while RInstat will be installed on the server to generate products
Finally  it was suggested that all the  raised issues were to be put on github and some time set aside so that the team can work on the forms before the end of the week.








