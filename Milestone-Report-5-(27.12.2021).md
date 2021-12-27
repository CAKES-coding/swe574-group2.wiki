# [Suggest an Article & User](https://github.com/CAKES-coding/swe574-group2/milestone/10) (57%)

### Morale: 😵 
We all are very tired. This was the last milestone before the last feature milestone. We had to work extra to make it in time. 



| Due by               | January 03, 2021 |
|:---------------------|------------------:|
| Last issue merged on | - |


👈 Preceding milestone: [Follow a user (100%)](https://github.com/CAKES-coding/swe574-group2/milestone/9)

👉 Succeeding milestone: [Final Delivery (25%)](https://github.com/CAKES-coding/swe574-group2/milestone/11)


### Issues (11/19): 
1. [x] [#77 User detail page](https://github.com/CAKES-coding/swe574-group2/issues/77)
2. [x] [#80 Add profile page[PR]](https://github.com/CAKES-coding/swe574-group2/pull/80)


### 📈 Workflow
[![](https://mermaid.ink/img/eyJjb2RlIjoiZ2FudHRcbiAgICB0aXRsZSBNaWxlc3RvbmUgV29ya2Zsb3dcbiAgICBkYXRlRm9ybWF0IFlZWVktTU0tRERcbiAgICAgICAgNzcgOiBhMSwgMjAyMS0xMS0yMyAsIDVkXG4gICAgICAgIDgwIDogYTIsIDIwMjEtMTEtMjgsIDFkXG4gICAgICAgIDg5IDogYTMsIDIwMjEtMTEtMjksIDdkXG4gICAgICAgIDkyIDogYTQsIDIwMjEtMTItMDEsIDFkXG4gICAgICAgIDExMyA6IGE1LCAyMDIxLTEyLTA2LCAxMGRcbiAgICAgICAgMTE4IDogYTYsIDIwMjEtMTItMDgsIDExZFxuICAgICAgICAxMjEgOiBhOCwgMjAyMS0xMi0xMCwgNWRcbiAgICAgICAgMTIyIDogYTksIDIwMjEtMTItMTUsIDFkXG4gICAgICAgIDEyNSA6IGExMCwgMjAyMS0xMi0xNywgMWRcbiAgICAgICAgMTMxIDogYTEwLCAyMDIxLTEyLTE2LCAxZFxuICAgICAgICAxMzIgOiBhMTAsIDIwMjEtMTItMTQsIDVkXG4gICAgICAgIDE0MSA6IGExMCwgMjAyMS0xMi0xOCwgMWRcbiAgICAgICAgMTQzIDogYTEwLCAyMDIxLTEyLTE4LCAxZFxuICAgICAgICAxNDQgOiBhMTAsIDIwMjEtMTItMTksIDFkIiwibWVybWFpZCI6eyJ0aGVtZSI6ImRhcmsifSwidXBkYXRlRWRpdG9yIjpmYWxzZSwiYXV0b1N5bmMiOnRydWUsInVwZGF0ZURpYWdyYW0iOmZhbHNlfQ)](https://mermaid-js.github.io/mermaid-live-editor/edit/#eyJjb2RlIjoiZ2FudHRcbiAgICB0aXRsZSBNaWxlc3RvbmUgV29ya2Zsb3dcbiAgICBkYXRlRm9ybWF0IFlZWVktTU0tRERcbiAgICAgICAgNzcgOiBhMSwgMjAyMS0xMS0yMyAsIDVkXG4gICAgICAgIDgwIDogYTIsIDIwMjEtMTEtMjgsIDFkXG4gICAgICAgIDg5IDogYTMsIDIwMjEtMTEtMjksIDdkXG4gICAgICAgIDkyIDogYTQsIDIwMjEtMTItMDEsIDFkXG4gICAgICAgIDExMyA6IGE1LCAyMDIxLTEyLTA2LCAxMGRcbiAgICAgICAgMTE4IDogYTYsIDIwMjEtMTItMDgsIDExZFxuICAgICAgICAxMjEgOiBhOCwgMjAyMS0xMi0xMCwgNWRcbiAgICAgICAgMTIyIDogYTksIDIwMjEtMTItMTUsIDFkXG4gICAgICAgIDEyNSA6IGExMCwgMjAyMS0xMi0xNywgMWRcbiAgICAgICAgMTMxIDogYTEwLCAyMDIxLTEyLTE2LCAxZFxuICAgICAgICAxMzIgOiBhMTAsIDIwMjEtMTItMTQsIDVkXG4gICAgICAgIDE0MSA6IGExMCwgMjAyMS0xMi0xOCwgMWRcbiAgICAgICAgMTQzIDogYTEwLCAyMDIxLTEyLTE4LCAxZFxuICAgICAgICAxNDQgOiBhMTAsIDIwMjEtMTItMTksIDFkIiwibWVybWFpZCI6IntcbiAgXCJ0aGVtZVwiOiBcImRhcmtcIlxufSIsInVwZGF0ZUVkaXRvciI6ZmFsc2UsImF1dG9TeW5jIjp0cnVlLCJ1cGRhdGVEaWFncmFtIjpmYWxzZX0)


### 💬 Discussions:
- On the homepage, we have now feeds from various activities. These activities will contain url's of users and articles. We have discussed how to approach to this problem.


### 𝌢 Decisions:
- It's better to parse the URLs in the backend side, then send a ready to go link to HTML. We decided to create feedDTO (Data Transfer Object) class as an utility class. We separated the url creation from frontend and isolated it in backend.


### 🔭 Observations:
- The team meetings took 4 hours in two different sessions.
- Except Suggestion Milestone, the project requirements are completed.


### 📝 Lessons learned: 

#### 😡 Mad
- Activity creation for feed had too much boiler plate code. It had to be refactored to be more dynamic.

#### 😊 Glad
- In [#146](https://github.com/CAKES-coding/swe574-group2/pull/146) Semih made a refactor that reduced 424 lines of code to 288 lines.
- In team meeting, every team member was able to express their ideas and contribute to the team meetings in a better way. We believe that, last week's mad action became a glad one.

#### 😔 Sad
- We wanted to have our team meeting together in person, and try to have a discussion using affinity diagram. However, due to bad weather condition we postponed it.


