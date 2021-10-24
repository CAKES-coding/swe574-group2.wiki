On this page, you will be able to review all the requirements needed in order to complete and deliver a solid & successful project. 
You will have a glossary in order to clarify some terms which could be struggling to understand clearly.
This page will be updated regularly until the final requirements are decided and finalized. 


### Glossary 
* User: A user who has an account and uses the app.
* Term: A set of strings to be searched inside the database.
* Tag: A keyword or term assigned to a scientific document to categorize together or distinguish between each other.
* Thumbs up: A possitive feedback given to an article
* Thumbs down: A negative feedback given to an article
* Following: Being able to see other users profile. 


### Elicitation Questinaire
| # | Question |
| ------ | ------ |
| 1 | Is there a constraint about tagging an article? |
| 2 | Are followers and following users going to be visible? |
| 3 | Is there going to be a limit of tags? |
| 4 | Is there going to be a limit to followers? |
| 5 | Can users make their profiles private? |
| 6 | Can a user stop someone from following them? |
| 7 | When a user wants to follow another user, should the folliwing user ask to follow? |


### Functional Requirements

**Sign up**
1. User shall sign up using email.
	

**Log in**
1. User shall have a e-mail address and password to login to system.
2. User shall have a name and surname.
3. User shall redirect to search page after login.


**Admin**
1. Admin shall view all users
2. Admin shall filter user list with email address, name and surname
3. Admin shall deactivate a user.
4. Admin shall approve a sign up request.
5. Admin should view system activity log.
6. Admin should filter system activity log by activity type, activity target (tag or user) and user.
7. System shall log user activity in Activity Streams 2.0 format
8. System shall fetch and save label and category data from Wikidata using Wikidata URL when a tag is created.


**System Requirements:**
1. System shall notify users for new activities using their login email addresses.
2. System shall use Entrez to retrieve PubMed articles.
3. System shall generate interest information for users based on their activity


**Profile**
1. User shall change their password using their profile page.


**Suggestion Module**
1. User shall give feedback to tags given to articles.
2. System shall show suggestions based on search history and confidence.
3. System shall show suggestions based on the previously given tags.
	

**Sorting Module**
1. User shall order by newest/oldest the search results.


**Search and Filter Module**
1. User shall search using the tags.
2. User shall search for an article between a time interval.
3. User shall select advanced search to filter by tags.
4. User shall select advanced search to filter by time interval.
5. User shall select advanced search to filter by author.
6. User shall select advanced search to filter by keywords.
7. User shall select advanced search to filter by the journal.
8. System shall show search results based on confidence.
9. System shall prioritize showing tagged articles.
10. User shall filter results after each search.
11. User shall filter results based on tags.
12. User shall filter results based on time interval.
13. User shall filter results based on the author.
14. User shall filter results based on keywords.
15. User shall filter results based on the journal.
	
	
**Tag Module**
1. User shall add multiple tags.
2. User shall remove multiple tags.
3. User shall update tags.
4. Users shall add a description to tags.
5. Users shall get suggestions while typing ahead a tag label in article detail screen for article tagging.
6. Users shall search existing tags by name, Wikidata URL, description and label.
7. User shall see add tag button below article.
8. User shall tag the whole article 
9. User shall tag a piece of an article.
10. User shall upvote a tag.
11. User shall downvote a tag.


**User Activity**
1. User shall see the profile of other users.
2. User shall see the articles that other users have tagged.
3. User shall see other users' tags.
4. User shall follow other users.
5. User shall unfollow other users.
6. User shall upvote articles.
7. User shall downvote articles.
8. User shall view which article other users have viewed.
9. User shall see which article other users have tagged.
10. User shall see which article other users have upvoted.
11. User shall see which article other users have downvoted.
	
	
Non-functional requirements:
1. User shall be blocked after 10 invalid password attempts. 
2. Users' passwords shall be stored in a database with an MD5 hash. 
3. Users shall not be able to set a password less than 8 characters. 
4. Application shall keep personal data properly in accordance with KVKK
5. Application shall support at least 100 simultaneous login 
6. Web application shall be supported both Chrome and IE browsers
7. Application shall inform users regarding maintenance activities.
8. The application shall be available in English, German and Spanish. 
9. The application shall be used from web browsers. 
10. The application shall be used from mobile browsers. 
11. The system shall store the data daily. 
12. The system shall be able to be restored with a stored data. 
13. The application shall be available on 7/24 with 99.9% uptime. 