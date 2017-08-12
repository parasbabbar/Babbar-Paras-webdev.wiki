# **TESTING:**

**Home Page:**

**Header** Shows CodeOverFlow logo on the left and {Login, Sign Up and Profile } link align on the right side
**Footer** shows the Home Page icon on the left

**SearchBar: ** It uses the StackOverFlow API that will query your question and fetch the related Questions/Answers and render TOP 10 results on my homepage

**(By Default My homepage will show the TOP 10 featured Questions and Answers)**

Register Page:

It will help you to register as Questioner/Answerer(You can do both the work)

Login Page:
If you already have google account, you can use that and this will also let you in!! or otherwise login using your credentials given at the time of registration.

Profile Page:

After Login you will go to the Profile Page where you can update your Profile or fill your expertise/Description.
Then you can go to search icon on the right hand side of footer. This will take you to the search home page

Search Home Page:

It is also like a homepage using stackoverflow api that fetches the top 10 questions but in this after clicking on any question It will take you to the search-interact-Page where you can not only view the question but also provide your answer to that question. Moreover there is a (have a question) tab where after clicking it will take you to search-new-page where you can ask a question as well.So this is one of the main page of my application where user can view the question/As the question or provide the answers as well.
There is the multipleUser icon on the right hand side of the footer , After clicking it will take you to the Activities Page.

Activities Page:

It shows the User Activities like His Followers, Following, Questions and Answers.So By clicking on any of these tabs you will see the detailed description of all these activities.

Admin Page

After log in as Admin you can review the Question/Answer/Users list. So An Admin can delete the questions/Answer/User. He can also see all the details of the users present and can also provide the user with Admin rights as well.


**1. User-User Relations and their Testing Steps**

* Questioner can follow the Answerer and vice-versa is also true

Login->In Profile Page, click on the search glyphicon on the right side of the footer-> then on search home page click on the MultipleUsers glyphicon on the right side of the footer->then On Activities Page Click on the Following and then search the user you want to follow and click on that user -> You will see the Activity Page of that specific User -> Click on (follow) tab to follow that user

* See the other User Questions and Answers

Login->In Profile Page, click on the search glyphicon on the right side footer-> then on search home page click on the MultipleUsers glyphicon on the right side of the footer->then On Activities Page Click on the Following and then search the user whom you want to see questions or answer and click on that user -> You will see the Activity Page of that specific User -> Click on (See Questions)/(See Answers) tab to read that question or Answer

* Questioner/Answer can also unfollow  the Answerer/Questioner

Login->In Profile Page, click on the search glyphicon on the right side footer-> then on search home page click on the MultipleUsers glyphicon on the right side of the footer->then On Activities Page Click on the Following and then search the user you want to unfollow and click on that user -> You will see the Activity Page of that specific User -> Click on (Unfollow) tab to unfollow that user

* Questioner/Answerer can also follow/unfollow Admin User

Login->In Profile Page, click on the search glyphicon on the right side footer-> then on search home page click on the MultipleUsers glyphicon on the right side of the footer->then On Activities Page Click on the Following and then search the Admin user you want to follow/Unfollow and click on that user -> You will see the Activity Page of that specific User -> Click on (Unfollow) tab to unfollow that user

**2. User-Domain Object Relationships**

* Questioner can ask a question:

Login->In Profile Page, click on the search glyphicon on the right side footer->On Search Home Page Click on (Have a Question) Tab ->This is will take you to the Post a Question Page , Here you can Submit the Question and Details for that particular Question{Be as much detail as possible which help the Answerer to solve the problem easily and accurately }.

* Answerer can answer the Question for any specific User

Login->In Profile Page, click on the search glyphicon on the right side of the footer-> then on search home page click on the MultipleUsers glyphicon on the right side of the footer->then On Activities Page Click on the Following and then search the user whom you want to answer question and click on that user -> You will see the Activity Page of that specific User -> Click on (See Question) tab and then answer the question.

* Answerer can answer top 10 latest Question:

Login->In Profile Page, click on the search glyphicon on the right side of the footer-> then on search home page you will see top 10 featured Question, So click on any question you want to provide answer -> then Submit  answer to that question on Submit Result Page

* Anonymous User can also search/read Questions and their related Answers

On Home Page Anonymous user can search the question or read Top 10 featured Questions and He can also see the answers related to that Question!

* Admin can delete the Question

lOGIN-> In Profile Page, click on the search glyphicon on the right side of the footer-> On the Admin Home Page you will see the Question/Answer/Users to review and delete or make admin if necessary!!

Admin- Delete Question/Answer
Admin- Accept Question/Answer





 




















