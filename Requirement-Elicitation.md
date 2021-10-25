On this page, you will be able to review all the requirements needed in order to complete and deliver a solid & successful project. 
You will have a glossary in order to clarify some terms which could be struggling to understand clearly.
This page will be updated regularly until the final requirements are decided and finalized. 


### Glossary 
* User: A user who has an account and uses the app.
* Term: A set of strings to be searched inside the database.
* Tag: A keyword or term assigned to a scientific document to categorize together or distinguish between each other.
* Upvote: A positive feedback given to an article
* Downvote: A negative feedback given to an article
* Following: Being able to see other users' profile. 


### Elicitation Questinaire
1. Is there a constraint about tagging an article?
2. Are followers and following users going to be visible?
3. Is there going to be a limit of tags?
4. Is there going to be a limit to followers?
5. Can users make their profiles private?
6. What are the suggestions based on?


### Functional Requirements

| 1 | **Signup Requirements** |
|:---------------|:---------------------|
| 1.1 | User shall sign up using email. |

| 2 | **Log in Requirements** |
|:---------------:|:---------------------|
| 2.1 | User shall have a e-mail address and password to login to system. |
| 2.2 | User shall have a name and surname. |
| 2.3 | User shall redirect to search page after login. |

| 3 | **Admin Requirements** |
|:---------------:|:---------------------|
| 3.1 | Admin shall view all users. |
| 3.2 | Admin shall filter user list with email address, name and surname. |
| 3.3 | Admin shall deactivate a user. |
| 3.4 | Admin shall approve a sign up request. |
| 3.5 | Admin should view system activity log. |
| 3.6 | Admin should filter system activity log by activity type, activity target (tag or user) and user. |
| 3.7 | System shall log user activity in Activity Streams 2.0 format. |
| 3.8 | System shall fetch and save label and category data from Wikidata using Wikidata URL when a tag is created. |

| 4 | **System Requirements** |
|:---------------:|:---------------------|
| 4.1 | System shall notify users for new activities using their login email addresses. |
| 4.2 | System shall use Entrez to retrieve PubMed articles. |
| 4.3 | System shall generate interest information for users based on their activity. |

| 4 | **Profile Requirements** |
|:---------------:|:---------------------|
| 4.1 | User shall change their password using their profile page. |

| 5 | **Suggestion Requirements** |
|:---------------:|:---------------------|
| 5.1 | User shall change their password using their profile page. |
| 5.2 | System shall show suggestions based on search history and confidence. |
| 5.3 | System shall show suggestions based on the previously given tags. |

| 6 | **Sorting Requirements** |
|:---------------:|:---------------------|
| 6.1 | User shall order by newest/oldest the search results. |

| 7 | **Search and Filter Requirements** |
|:---------------:|:---------------------|
| 7.1 | User shall search using the tags. |
| 7.2 | User shall search for an article between a time interval. |
| 7.3 | User shall select advanced search to filter by tags. |
| 7.4 | User shall select advanced search to filter by time interval. |
| 7.5 | User shall select advanced search to filter by author. |
| 7.6 | User shall select advanced search to filter by keywords. |
| 7.7 | User shall select advanced search to filter by the journal. |
| 7.8 | System shall show search results based on confidence. |
| 7.9 | System shall prioritize showing tagged articles. |
| 7.10 | User shall filter results after each search. |
| 7.11 | User shall filter results based on tags. |
| 7.12 | User shall filter results based on time interval. |
| 7.13 | User shall filter results based on the author. |
| 7.14 | User shall filter results based on keywords. |
| 7.15 | User shall filter results based on the journal. |

| 8 | **Tag Requirements** |
|:---------------:|:---------------------|
| 8.1 | User shall add multiple tags. |
| 8.2 | User shall remove multiple tags. |
| 8.3 | User shall update tags. |
| 8.4 | Users shall add a description to tags. |
| 8.5 | Users shall get suggestions while typing ahead a tag label in article detail screen for article tagging. |
| 8.6 | Users shall search existing tags by name, Wikidata URL, description and label. |
| 8.7 | User shall see add tag button below article. |
| 8.8 | User shall tag the whole article. |
| 8.9 | User shall tag a piece of an article. |
| 8.10 | User shall upvote a tag. |
| 8.11 | User shall downvote a tag. |


| 9 | **User Activity Requirements** |
|:---------------:|:---------------------|
| 9.1 | User shall see the profile of other users. |
| 9.2 | User shall see the articles that other users have tagged. |
| 9.3 | User shall see other users' tags. |
| 9.4 | User shall follow other users. |
| 9.5 | User shall unfollow other users. |
| 9.6 | User shall upvote articles. |
| 9.7 | User shall downvote articles. |
| 9.8 | User shall view which article other users have viewed. |
| 9.9 | User shall see which article other users have tagged. |
| 9.10 | User shall see which article other users have upvoted. |
| 9.11 | User shall see which article other users have downvoted. |

| 10 | **Non-Functional Requirements** |
|:---------------:|:---------------------|
| 10.1 | User shall be blocked after 10 invalid password attempts.  |
| 10.2 | Users' passwords shall be stored in a database with an MD5 hash.  |
| 10.3 | Users shall not be able to set a password less than 8 characters.  |
| 10.4 | Application shall keep personal data properly in accordance with KVKK. |
| 10.5 | Application shall support at least 100 simultaneous login. |
| 10.6 | Web application shall be supported both Chrome and IE browsers. |
| 10.7 | Application shall inform users regarding maintenance activities. |
| 10.8 | The application shall be available in English, German and Spanish.  |
| 10.9 | The application shall be used from web browsers.  |
| 10.10 | The application shall be used from mobile browsers.  |
| 10.11 | The system shall store the data daily. |
| 10.12 | The system shall be able to be restored with a stored data. |
| 10.13 | The application shall be available on 7/24 with 99.9% uptime.  |