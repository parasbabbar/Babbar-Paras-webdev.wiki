************************# CodeOverFlow:A one stop Solution for all your Problem************************

![](https://media.licdn.com/mpr/mpr/shrink_200_200/AAEAAQAAAAAAAAiYAAAAJDQ0ODMzNTEyLWRkNDUtNDFhZS1iMmIzLTYzNjE2MGIxOGJkNA.png)



Problem Statement:
To create a fully functional Web application for solving the Developer's Problems. The web-application must have at least 2 types of users that will use your application. Also, special use cases for an admin role should be included. Anonymous user must also be able to access basic features. Implement a data model and user interface that will support a set of use cases and features.

Data-Model Should Consist -

* User to user relationship
* User to domain object relationship
* Domain to domain relationship
* One to many relationships
* Many to many relationships

Following features must be supported:

Login/Register, Home-Page, Profile, Search/Search Details, Web Service, Social Networking, Details Page

Proposed Solution:

Domain Objects:

* Question
* Answer

User:
* Admin
* Questioner
* Answerer
* Anonymous

Use Cases:
1. Questioner:
* Post a Question
* Manage his Profile
* Check his followers
* Find other Users

2. Answerer: 
* Post an Answer
* Manage his Profile
* Check his followers
* Find other Users

3. Admin

* Add/Delete all Questions added by Questioners
* Add/Delete all Answerers suggested by Answeres
* Provide an Admin Power to the user
* Delete any User/Question/Answer
* See Questions and Answers Posted by any Specific User

4. Anonymous

* Can read top 10 Popular Questions from the homepage
* Can search for the particular Question as well

5. Domain Object to Domain Object relations:

* Answers can be added to Questions.
* Answers can be edited from Questions.



 





