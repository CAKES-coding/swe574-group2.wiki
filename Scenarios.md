### Scenario 1: Find and follow another user.

**User:** Normal User<br>

**Persona:** Ozlem Bakır is a Doctor of infectious diseases who is interested in covid19, she knows that Kamil Gumus, who is also interested in similar areas, is also using the system actively.<br>

**Preconditions:**
1. User is logged in.
2. Home page is displayed.

**Steps:**
1. Ozlem clicks on users link on header.
2. Ozlem finds Kamil's profile and clicks on the list.
3. Ozlem views Kamil's recent activity and main interests on Kamil's profile page.
4. Ozlem clicks on follow button.
5. Ozlem logs in the next day (in the mean time Kamil tags some articles and upvote some tags).

**Acceptance Criteria**
1. User list is displayed.
2. User search brings Kamil.
3. User profile page displays recent activity and user information.
4. Suggestions based on Kamil's activity is displayed on Ozlem's home page.
 

***


### Scenario 2: Tag a piece of an article.

**User:** Normal User<br>

**Persona:** Nick Berrick is a sport scientist. He is working as a fitness instructor in a Sports Academy. He is a regular user of Wikode. While he was checking out a new article about ligaments, he found an interesting paragraph about knee fracture. Now he wants to tag that particular paragraph.<br>

**Preconditions:**
1. User is logged in.
2. Home page is displayed.
3. The term "ligament" is searched. 
4. Entered into the article.

**Steps:**
1. Nick highlights the paragraph.
2. A little "Tag" button pops up.
3. Nick clicks on the Tag button.
4. Nick adds, title, description, and wikidata link and clicks add.
5. Tagged paragraph is not highlighted.
6. Tag is shown below.
	

**Acceptance Criteria**
1. A tag button should pop up after highlight.
2. After filling tag form, the tag should be seen on the article page.
3. Tagged paragraph shoul be a a light highlight color.


***


### Scenario 3: Tag and return main page, see suggestions based on tag

**User:** Kaan

**Persona:** An oncologist specialized on pancreas cancer

**Preconditions:**
1. Kaan is logged in.
2. Article detail page is displayed.

**Steps:**
1. Kaan types “pancreas cancer” on textbox specified for Wikidata items.
2. Kaan checks wikidata items presented on the screen as a list.
3. Kaan selects wikidata items that he wants to use to tag the article.
4. Kaan clicks “Tag” button.
5. Kaan returns to main page.
6. Kaan sees suggestions for articles related to “pancreas cancer”.

**Acceptance Criteria**
1. Wikidata items are fetched and presented on the screen.
2. Tagging process is completed and created tag is added to the article.
3. Suggestions for articles related to “pancreas cancer” are displayed on the home page.


***


### Scenario 4: Cenk search for article and filter in detail

**User: Cenk**

**Persona:** A endocrinologist specializing in diabetes, and he passionately follows Prof. Dr. Richard Patterson's articles. 
 
**Preconditions:**
1.	Cenk is logged in.

**Steps:**
1.	Cenk types “diabetics” on the search bar to search for articles.
2.	Cenk checks search results presented on the screen as a list.
3.	Cenk filters articles which is written by Prof. Dr. Richard Patterson
4.	Cenk filter the articles of Richard just for last 10 days in order to see the newest ones.
5.	Cenk check the articles and read the newly added ones.

**Acceptance Criteria**
1.	Search results regarding diabetics are fetched and presented on the screen.
2.	Articles of Prof. Dr. Richard Patterson are filtered and presented on the screen.
3.	Articles written in the last 10 days are successfully filtered. 


***


### Scenario 5: Aydın upvotes/downvotes a tag

**User: Aydın**

**Persona:** A researcher in Cerrahpaşa University specialized in muscles and fibers
 
**Preconditions:**
1. Aydın is logged in.
2. Some articles are already tagged with.
3. Tags have up and down arrows at the sides, in the article detail screen.

**Steps:**
1. Aydın types “muscle fatigue” on the search bar to search for articles.
2. Aydın checks search results regarding the tags.
3. Aydın founds a "muscle fatigue" tag in an article.
4. Aydın enters the detail page, and see the article is explaining a lot of type of fatigues.
5. Aydın upvotes the tag.
6. Aydın returns to results screen.
7. Aydın realizes that there is an article with a "muscle fiber".
8. Aydın enters the detail page, and see the article is actually explaining how muscles work while sewing and knitting.
9. Aydın downvotes the tag.

**Acceptance Criteria**
1. After upvote/downvote, overall count of votes shall be presented.
2. Same user can not vote for same tag on same article more than once.
3. Votes affect the results order. 