Checkout the gifs and screenshots of early mockups.

## Scenario 1: [See profile page of another user and follow](https://github.com/CAKES-coding/swe574-group2/wiki/Scenarios#scenario-1-see-profile-page-of-another-user-and-follow)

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
6. Ozlem sees Emre Çalık's recent activities such as "Emre voted for Pregnancy and Birth Outcomes during the Early Months of the COVID-19 Pandemic: The MOACC-19 Cohort".
7. Ozlem clicks "followings".
8. Ozlem sees Emre Çalık's followings such as "Can Dayan" and "Semih Solmaz".
9. Ozlem closes followings modal by clicking "X" button.
10. Ozlem clicks "followers".
11. Ozlem sees Emre Çalık's followers such as "Kenan Kural", "Anıl Turan" and "Can Dayan".
12. Ozlem closes followers modal by clicking "X" button.
13. Ozlem clicks "follow" button.
14. Ozlem sees that text on button becomes "unfollow".

**Acceptance Criteria**
1. User profile page is shown after clicking on user name.
2. Tagged articles are shown on user profile page.
3. Recent activities are shown on user profile page.
4. Followings are shown as modal on user profile page.
5. Followers are shown as modal on user profile page.
6. Text on "follow" button changes as "unfollow" after it is clicked. 

<img src="https://raw.githubusercontent.com/CAKES-coding/swe574-group2/develop/external_resources/Mockups/user-details/userDetails.gif" width="800">

<img src="https://raw.githubusercontent.com/CAKES-coding/swe574-group2/develop/external_resources/Mockups/user-details/userDetails-taggedArticles.png" width="800"> 
 
<img src="https://raw.githubusercontent.com/CAKES-coding/swe574-group2/develop/external_resources/Mockups/user-details/userDetails-recentActivities.png" width="800"> 

## Scenario 2: [Tag a piece of an article](https://github.com/CAKES-coding/swe574-group2/wiki/Scenarios#scenario-2-tag-a-piece-of-an-article)

Nick Berrick tags "the third highly pathogenic coronavirus" fragment on "Mechanisms of SARS-CoV-2 Transmission and Pathogenesis" article with "covid19 pathology" keyword.**User:** Nick<br>

**Persona:** Nick Berrick is a medical researcher specialized on pathogenic coronaviruses. Recently, he has been investigating covid19.<br>

**Preconditions:**
1. Nick is logged in.
2. Home page is displayed.
3. Nick writes "covid19" on search box.
4. Nick clicks "search" button.
5. Nick sees the article list.
6. Nick clicks the first article which is "COVID-19 in Latin America: The implications of the first confirmed case in Brazil.".

**Steps:**
1. Nick sees the article details such as title, authors, abstract, keywords, tags.
2. Nick highlights the text of "the third highly pathogenic coronavirus".
3. Nick writes "covid19 pathology" on "add Tags" text box and clicks "Save tags" button.
4. Nick sees tag is saved and the text is highlighted.
	
**Acceptance Criteria**
1. Highlighted text is saved with the tag after "Save tags" button is clicked.

<img src="https://raw.githubusercontent.com/CAKES-coding/swe574-group2/develop/external_resources/Mockups/tag-highlight.png" width="800"> 

<img src="https://raw.githubusercontent.com/CAKES-coding/swe574-group2/develop/external_resources/Mockups/tag-highlight-add-tag.png" width="800"> 


## Scenario 3: [Suggestions based on tags and tagged articles](https://github.com/CAKES-coding/swe574-group2/wiki/Scenarios#scenario-3-suggestions-based-on-tags-and-tagged-articles)

**User:** Kaan

**Persona:** Kaan is a researcher specialized on coronaviruses. Recently, he has been investigating covid19 effects in South America. Kamil Kazan and Kazım Yayan are other researchers who previously used "covid19" and "South America" keywords to tag some articles.

**Preconditions:**
1. Kaan is logged in.
2. Kaan tagged some articles with "covid19" and "South America" keywords.

**Steps:**
1. Kaan returns to home page.
2. Kaan checks "suggestions" content of the page.
3. Kaan sees suggested articles such as "Current situation of COVID-19 in South America", "Genetic variants and source of introduction of SARS-CoV-2 in South America." and "South America prepares for the impact of COVID-19."
4. Kaan sees suggested users such as Kamil Kazan and Kazım Yayan.

**Acceptance Criteria**
1. Suggested articles are shown depending on user's tagged articles and tag keywords.
2. Suggested users are shown depending on user's tagged articles and tag keywords.

<img src="https://raw.githubusercontent.com/CAKES-coding/swe574-group2/develop/external_resources/Mockups/SeeSuggestions.png" width="800"> 


## Scenario 4: [Cenk searches for specific articles and filter in detail](https://github.com/CAKES-coding/swe574-group2/wiki/Scenarios#scenario-4-cenk-search-for-article-and-filter-in-detail)

**Persona:** An endocrinologist specializing in diabetes, and he passionately follows Prof. Dr. Richard Patterson's articles. 
 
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


<img src="https://raw.githubusercontent.com/CAKES-coding/swe574-group2/develop/external_resources/Mockups/SearchFilter.gif" width="800"> 



## Scenario 5: [Aydın upvotes and downvotes a tag](https://github.com/CAKES-coding/swe574-group2/wiki/Scenarios#scenario-5-ayd%C4%B1n-upvotes-and-downvotes-a-tag)

**User:** Aydın

**Persona:** A researcher in Cerrahpaşa University specialized in lung and chest diseases. Recently, he has been investigating potential treatments to minimize the detrimental effects of covid19 virus.
 
**Preconditions:**
1. Aydın is logged in.
2. Aydın types "covid19" on the search bar and clicks "search" button.
3. Aydın selects "Mechanisms of SARS-CoV-2 Transmission and Pathogenesis" article from the list.
4. Article details page is shown.
5. The article has already been tagged with some wikidata items such as "SARS-CoV-2" and "infectious diseases".

**Steps:**
1. Aydın reads article details.
2. Aydın checks tags such as "SARS-CoV-2" and "infection disases".
3. Aydın upvotes "SARS-Cov-2" tag.
4. Aydın downvotes "SARS-Cov-2" tag.

**Acceptance Criteria**
1. After upvote/downvote, overall count of votes shall be presented.
2. Same user can not vote for same tag on same article more than once.
3. Votes affect the results order. 

<img src="https://raw.githubusercontent.com/CAKES-coding/swe574-group2/develop/external_resources/Mockups/UpvoteDownvoteTag.gif" width="800"> 

<img src="https://raw.githubusercontent.com/CAKES-coding/swe574-group2/develop/external_resources/Mockups/TagListTotalVotes.png" width="800"> 

