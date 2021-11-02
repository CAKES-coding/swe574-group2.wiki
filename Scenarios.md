### Scenario 1: See profile page of another user and follow.

**User:** Ozlem<br>

**Persona:** Ozlem Bakır is a Doctor of infectious diseases who is interested in covid19. Emre Çalık and Justin Martin are well-known researchers and published articles about covid19. Ozlem read those articles and finds them quite beneficial.<br>

**Preconditions:**
1. Ozlem is logged in.
2. Home page is displayed.
3. Ozlem follows Justin Martin.

**Steps:**
1. Ozlem sees "Justin Martin started following Emre Çalık." on news feed.
2. Ozlem clicks "Emre Çalık".
3. Ozlem sees Emre Çalık' profile page.
4. Ozlem sees articles tagged by Emre Çalık such as "Mechanisms of SARS-CoV-2 Transmission and Pathogenesis".
5. Ozlem clicks "recent activities".
6. Ozlem sees Emre Çalık's recent activities such as "Emre voted for Pregnancy and Birth Outcomes during the Early Months of the COVID-19 Pandemic: The MOACC-19 Cohort"
7. Ozlem clicks "followings".
8. Ozlem sees Emre Çalık's followings such as "Can Dayan" and "Semih Solmaz".
9. Ozlem closes followings modal by clicking "X" button.
10. Ozlem clicks "followers".
11. Ozlem sees Emre Çalık's followers such as "Kenan Kural", "Anıl Turan" and "Can Dayan".
12. Ozlem closes followers modal by clicking "X" button.
13. Ozlem clicks "follow" button.
14. Ozlem sees that text on button becomes "unfollow".

**Acceptance Criteria**
1. Ozlem sees profile page of Emre Çalık.
2. Ozlem sees articles tagged by Emre Çalık.
3. Ozlem sees Emre Çalık's recent activities.
4. Ozlem sees Emre Çalık's followings.
5. Ozlem sees Emre Çalık's followers.
6. Ozlem sees "unfollow" button after clicking "follow" button. 

***

### Scenario 2: Tag a piece of an article.

**User:** Nick<br>

**Persona:** Nick Berrick is a sport scientist. He is working as a fitness instructor in a Sports Academy. He is a regular user of Wikode. While he was checking out a new article about ligaments, he found an interesting paragraph about knee fracture. Now he wants to tag that particular paragraph.<br>

**Preconditions:**
1. Nick is logged in.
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