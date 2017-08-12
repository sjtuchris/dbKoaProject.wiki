Welcome to the dbKoaProject wiki!

1 Requirement analysis
This project is implemented for crowdfounding. In general, this website should allow people to post their project, to pledge the projects they like, to comment on the projects as they want, to communicate with other users within this community.

In our project, we have implemented:
Login and register function: Allow people to create their own account and log in.
User profile modification function: Allow people to modify their personal information including their payment methods. User can add or remove their cards.
Post project function: Allow people to post their project on the website. Tags and photos can be added and shown on the website.
Pledge function: People can pledge money to the projects that are currently active for pledging.
Like and rate function: Users can like a project.Users who have pledged certain projects should be eligible to rate on those projects. 
Community function: In this website, users can comment on projects, follow and send messages to each other. 

Our project is built based on Vue.js(frontend framework), Koa.js(nodejs framework) and MySQL. 
2.Database Design
2.1 ER model
![](https://drive.google.com/file/d/0B9oN1mkLF0RqTGROdjJ0MHlkTlE/view?usp=sharing)
2.2  Relational Schema
Customers: uid, upic,uname, uemail, upassword, ucity, uoccupation
Projects: pid, ppic, pname, pdescription, pownid, min_amount, max_amount, ptotalfinal, fund_endtime, fund_endtime, pro_endtime,  postime, pstatus, UpdateAt
Cards: uid, cnum, exp_date, holder
Follow: uid, followid, fotime
Money: uid, cnum, pid, mamount, motime
Records: uid, cnum, pid, ramount, retime
Comments: uid, pid, ctime, ccontent, like_amount, unlike_amount, ctime
Rates: uid, pid, ratime, rpoint
Updates: uid, pid, utime, udescription
Appendix: uid, pid, utime, apcontent, apdescription, atype
Tags: tname, tdescription
Interest: uid, tname
Project_type: pid, tname
Messages: uid, mtime, mcontent
Like: uid, pid,like
Log: uid,ltime,ltype,lcontent

Primary keys are marked with underlines.

Foreign keys:
Follow: 	uid, followid reference uid in Customers
Money, Comments, Rates, Updates, Appendix, Cards: 	
uid references Customers;
		Pid references Projects;
		uid, cnum references Cards;
Records: 	uid, cnum references Cards;
		Pid references Projects;
Interest:	uid references Customers;
		Tname references Tags;
Project_type:	pid references Projects;
		Tname references Tags;
Messages: 	uid references Customers;
Like:		uid references Customers;
pid references Projects;
Log: 		uid references Customers;

2.3  Assumptions and Explanations

`Customers` is a user table. Each new user will be assigned a uid automatically. When they register, they need to give a name, email, password, city and occupation. `uname` and `uemail` are unique. `uname` will be shown on websites and users will need their email and password to sign in. Duplicate names may make it hard to identify a user on the websites, so name should be unique. One email can only register once. Users’ registration time and modification time will be recorded by `CreatedAt` and `UpdateAt` attributes.

`Projects` is used to record projects’ information. `pid` is assigned automatically. `pname` is unique, since duplicate project names may confuse users. `pownid` is the uid of the owner. We assume each project can only have one owner. `fund_endtime` means the deadline of this funding. `pro_endtime` means the actual end date when the funding no matter it is successful or not. `post_time` is the date the project is posted. `ptotalfinal` is used to record the actual amount of money a project get after it is marked as ‘successful’. The `ptotalfinal` can be more than `max_amount`. For example, the current funding of a project is ‘$9999’ and the ‘max_amount’ is ‘$10000’, our database will allow one user to donate ‘$2’ to this project, and the final `ptotalfinal` would be ‘$10001’. `min_amount` should be less than `max_amount`
Project has four status: active, successful, fail and stop. 
Active: When a project is posted, its pstatus is ‘active’. 
Fail: When a project meets its deadline `fund_endtime` and its whole funding still less than ‘min_amount’, it will be marked as ‘fail’ in pstatus. 
Successful: When a project gets ‘max_amount’ of funds before the deadline, or when it gets ‘min_amount’ of funds on the day of its deadline, it will be marked as ‘successful’. Only when a project’s pstatus turns to ‘successful’, the users will actually be  charged. 
Stop: For an active project, if its owner wants to cancel this project, he/she can delete this project, and the project will be marked as ‘stop’, the database will clean those records regularly. 

`Cards` stores the card number and the uid of its owner. We assume different users may use the same card. For example, a child using his father’s card is reasonable.  

`Follow` is used for social network functions in this websites. A user with `uid` can follow another user with `followid`. Both `uid` and `followid` here are foreign keys to the attribute `uid` in table `Customers`.

`Money` is a temparray transaction record for the funding. When a user decides to donate money to an active project, he/she will type in his/her card number to pay. However, the user will not be charged until the project is marked as ‘successful’. Once the project is marked as ‘successful’, the related records would be transferred to another table `Records` to finish the actual charge. `mamount` is the amount of money the user donates, which should be more than ‘0’.

`Records` is a table for the final charge. When a project is marked as ‘successful’, the records in the `Money` table will be transferred to this table. Only when the records appear in this table, the user will be actually charged.

`Comments` is used for a social function. Users can comment on projects as they want. They can also like or dislike others’ comments.

`Rates` is used for sponsors to rate the projects they have sponsored. Only after a user is charged for one certain project can this user rates this project. Rate point ranges from 1 to 5.

`Update` is used for project owners to update their project. Update time would be recorded.

`Appendix` contains the details of an update of a project.

`Tags` contains information of types of projects. `Interest` contains relationships between users and tags. `Project_type` is similar. A user can feel interested in some tags and a project can belong to several tags.

`Messages` is used for users to contact each other.

`Like` is used for the ‘like’ function in the websites. A user can like some projects.
`Log` is used to contains the user’s log or browse history. `Log`.type contains this log’s type like a search history or a browse history and etc. `Log`.lcontent contains the log message like ‘Browse /projectdetail/Hadoop’

2.4  Implemented Triggers and Events

2.4.1  Triggers
maxAmount: Once the total amount of funds is more than `max_amount`, certain projects would be marked as ‘successful’ and `ptotalfinal` would be computed.

moneyToRecord: Once a project marked as ‘successful’, it will transfer related records from table Money to table Records.

maxPrevent: If a project’s pstatus is not ‘successful’, the database would not allow new donations to this project.

SponsorCanRate: Only after a user is charged for one certain project can this user rate the project, or the rating action would be rejected by the database. Also, the project must be in ‘successful’ status.

deletecard: When a user attempts to delete his/her cards for his/her account, this trigger will detect if this card exists in the temparray record table `Money`. If yes, the transaction is not completed yet, the user cannot remove the card after the transaction is completed (Since you make the decision to donate, you are not allowed to run away). If no, the card will be removed in the `Cards` table and in `Records` table, the card number will be changed to ‘-1’ to avoid violating the foreign constraints. Although the card number is removed, we still want to keep the transaction records in the database. Every user has a default card number ‘-1’ when they register their account, this card number is used to replace the removed card number. In this way, we can still keep track of the user of the transaction even the card information is removed.

addcard: Every customer would have a default card number ‘-1’ when they register an account. This card is invisible to the customer and customer cannot use it to make the payment.

deleteupdate: Once an update is deleted, its appendix should also be deleted automatically.

2.4.2  Events
checkend: Check if any project reaches its fund_endtime and change their status accordingly.

deletemoeny: If a project is not in active status, its related temparray transactions in table `Money` are redundant tuples that need to be deleted. This event will check every 12 hours.

deleteproject: Once a project is stopped, all related records in table `Money`, `Records`, `Comments`, `Rates`, `Appendix`, `Updates`, `Like`, `Project_type` and `Projects` should be deleted as well. This event will be executed every week.

deletetag: If some tags do not appear in table `Interest` and `Project_type`, this event would delete them. This event will be executed every week.
Deletelog: This triiger is used to delete the users’ log which is stored before one week. Because too many log will occupate too much space, we should clean this database regularly.
3 Toolbox
Here is the toolbox we used to design our website.

Database Design: Mysql  Ver 14.14 Distrib 5.7.18
Backend Design: KOA 4.2.0
Frontend Design: VUE 4.2.0
Language: JavaScript(ES 6)
Debug Software: Postman

4.Function Design and Implementation
4.1 Register and Login System


Figure 4-1-1 Login Interface

Figure 4-1-2 Register Interface

Figure 4-1-1 and 4-1-2 show the Login and Register Interface. In this website, username and email should be unique. If user tries to register an account with an email which has already exists in the database, the registration would be rejected.

Figure 4-1-3 Invalid Registration 

Once login successfully, user will be lead to the main page of this website. We use local storage to keep user’s login information. A user can remain his login status for 10 min if he/she does not log out. When the user close and reopen the browser within 10 min, he would be lead to the main page automatically.


Figure 4-1-4 main page


4.2 Project System

Figure 4-2-1 The Project Page
Figure 4-2-1 is the Project page we design. In this page user can scan the main information of a project such as stage of the project, the owner of the project and the description of this project. As you could see, using css, this page has a nice look.
Generally we designed our project system into five separate units. They are post unit, follow unit, rating unit, tag unit and like unit, which are used to different function.

Post Unit:

Figure 4-2-2 Post Project Button
Figure 4-2-2 is the button used to post unit. Once you click this button, the page will go to the page as Figure 4-2-3 shows.

Figure 4-2-3 Post Project Page

In this post project page, you could create a new project but fill the blank. If you not supply enough information, it will give your error feedback right away(before you click the ‘Post Now’ button).

Figure 4-2-4 Error Feedback

Once you post project successfully, you will see the project in the projects list as Figure 4-2-5 shows.

Figure 4-2-5 Projects List
And because this project is most lately created, it will be recommended to users as the banner in the user’s space page so that user could click this banner direct at the top of their page rather than find this project among the projects list. You could se this in figure 4-2-6.

Figure 4-2-6 Banner
Rating Unit:
The rate unit is used to rate the project for those who give money to this project. We use the number of stars to denote the rating points. Five is star is the highest points and zero lowest. Figure 4-2-7 shows this function.

Figure 4-2-7 Rating Unit
Because this rating function only open for those people who give money to a particular project, fo those who not give money, they could not rate that project. Figure 4-2-8 shows the error is you try to rate a project without transferring money to it.

Figure 4-2-8
And rating could only happen after the status of a project changed from ‘active’ to ‘successful’. So users could not rate a project which is still active.  Figure 4-2-9 shows that a the rate bar is inactive when a project is active.

Figure 4-5-9 Inactive Rating Unit
Follow Unit:
Every project has a button named ‘follow’ which is used for user to follow a particular project owner. Once a user follows a project, any project posted by this owner or comment of this ownert will shows on this user’s home page. This is what we designed in the database and backend, however, due to the limitation of time, some features are not implemented.  Figure 4-5-10 shows the follow function.


Figure 4-2-10 Follow Unit
Like Unit:
For each project, user can also like a particular project. By doing this, any update or comments of this project will shown at the top place in the user’s home page. And any project which is similar to this particular project will be recommended to this user. We designed this function in database and backend, but has no time to implement in the web page. Figure 4-2-11 shows the function of like unit.


Figure 4-2-11 Like Unit
Tag Unit:
Every project has some tags which are use to classify the project with certain keywords. By using these tags, user could find projects has common features more easily. And tags could also be useful to help administrators to manage the data in backend. Figure 4-2-12 shows the tag unit.

Figure 4-2-12 Tag Unit









4.3 User System

Figure 4-3-1 User profile(1)

Figure 4-3-2 User profile(2)
User can modify his/her information in the profile page. Adding payment information is very easy, just click the remove button or type in the card information. 


Figure 4-3-3 Follow function(1)

Figure 4-3-4 Follow list

Figure 4-3-4 Other user’s profile

To check other user’s information, just click on his avatar or name. You can also follow other users, just click follow button, and you can find him in your friend menu. To unfollow, just click the delete button.




















4.4 Money Management System
Users can pledge money to those that they are interested in. However, if a project has already got enough donation or has been cancelled, this project would not accept pledging. 

Figure 4-4-1 Pledge Interface

Figure 4-4-2 Choose Card



4.5 Search System
Search system is very common in any sophisticated website. So we designed a search system to search projects, users, comments, or even tags. We designed all these API at backend but only implement parts of API at frontend because of the time we have is not sufficient. To use the search function, you should first type a keyword in the search bar at the top of the user’s home page as figure 4-5-1 shows.

Figure 4-5-1 Search Bar

For example if you want to search all projects having the keyword like ‘Jazz’, just type ‘Jazz’ in the search bar and your will get a project lists which may fit the result you want to get. Figure 4-5-2 shows this result.


Figure 4-5-2 Search Result
The backend API even supports more search function. For example, you could search a user by his or her user name, email, uid or the city he or her living in and etc. Figure 4-5-3 shows search the user whose user name contains ‘Fr’ by Postman.



Figure 4-5-3 The result of search users in backend
You could also search projects by a time period when the projects are posted or by the amount of funding money the project got. Figure 4-5-4 shows how to search projects by posted time.


Figure 4-5-4  The result of search projects  in backend
You could also search a comment by the keyword of its content or by given a time period when the comment is created. Figure 4-5-5 shows how to search comments by keyword of content.



Figure 4-5-5  The result of search comments in backend
Actually, you could search anything by the backend API if you like.





4.6 Comment System

Comment system is used to let users make comment to any project posted in this website. Any user could comment any project whether they pledged money to this project or not. Figure 4-6-1 shows the comment input area.

Figure 4-6-1 Comment Input Area
Once you click the ‘Comment’ button, you comment will deisplay in the projects page as figure 4-6-2 shows.


Figure 4-2-6 User’s Comment









4.7 Session and Security

This web application implements JWT verification method within Koa framework.
Users’ login information is stored in local storage. When a user login, the server would send users’ information and a generated token to the browser. Every time the browser sends requests to the server, the server would verify the token is valid or not. If the token is not correct, the server would refuse the requests. With such mechanism, the server doesn’t keep the login status of the user, it just needs to verify if the token is valid which is quite a efficient method to reduce the load of the server. The token will expire after 1 day or the user logout. If user turn-off the browser without logout, when he return to this website, he doesn’t need to re-login(within one-day)



Code 4-7-1 JWT token process
4.8 Message System
We also designed an message system for users to send message to each other. However due to the time limitation we only implemented this system in backend as API. Figure 4-8-1 shows this API api by Postman.


Figure 4-8-1 Send Message
Then you could find message users sent as figure 4-8-2 shows.


Figure 4-8-2 Find message users sent



4.9 Extra function
4.9.1 Log function
The website will track user’s behavior. We put triggers within page scripts. Every time the user click on some projects, the browser, besides sending content request, will post the user id and project id to backend. Those information would be very useful to analyse customer’s behavior and interests.


4.9.2 Navigation guards
This website implements navigation guards function using vue-router provided in Vue.js framework. Once a user logins, he/she is not able to go back to the login page manually unless logout. Also, if a user type in an invalid url, it will also redirect the page to the main page. The route rules are restricted in src/main.js. 

4.9.3 Clean and nice UI interface




















