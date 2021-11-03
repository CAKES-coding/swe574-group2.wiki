# CODER

## 1. Create new branch
Create a new branch whenever you start a new issue, feature or bugfix. Name your branch with a good summary of the issue.
Use below conventions for branch naming.
### Feature
`feature/add-search-button`
### Bugfix
`bugfix/overlapping-labels`

## 2. Commit and push
Commit frequently. Especially whenever you think a small part is done, even a single method. 
Use `squash` if necessary.
Commit message should be;
* Brief, 
* Easy to read,
* Imperative statements.
'Add new label to home page.'
'Inject LocationManager dependency.'
'Change home template theme variables. Fix static file name typo.'
After commits, push to remote repository.

## 3. Make sure you finished the issue
Re-read the summary and description of the issue in GitHub and make sure that you finished it.
- Make sure all descriptions and comments provided.
- Make sure someone can easily read you code.

## 4. Make sure to thoroughly test the issue
- Test UI-wise and run unit tests to cover-up all the implemented features.
- Write descriptions for unit tests to indicate which cases are covered up, so that your reviewer can easily identify any missing cases.

## 5. Check usages of modified methods
During coding some methods could be changed, we need to check their usages and make sure that logic is not broken.

## 6. Check for duplicate code, A.K.A copy/paste
Revisit your code and changes to see if there is any duplicate code. If so, create a method for the duplicate part and use it instead.

## 7. Create pull request
On GitHub, create the pull request from the feature branch to main branch.
[feature branch] > [develop branch]
`feature/add-search-button` > `develop`
Resolve any merge conflict before asking for PR.

## 8. Add reviewer the pull request
If you believe that the implementation requires more than a couple of eyes, you can add multiple reviewers. Select one of the team members, and assign as the reviewer.

# REVIEWER

## 1. What does this PR do?
Make sure you understand what issue you are reviewing. What parts it touches to existing code, what parts are being affected.

## 2. Does this PR do what it’s supposed to do?
While reviewing, ask yourself frequently 'Is this related to the issue?'. If there is a change unnecessary to the issue write a comment indicating the part 'The change here doesn’t seem to relate to you PR. Can you create a separate PR for this?'.

## 3. Does this PR do what it’s supposed to do correctly?
This is the most critical part of the review. Coder might come up with a solution, but is it a good solution? Could it be a pain in the future. Is there a logic fault? Are there any exceptions missing handler?

## 4. Is the code readable?
While reviewing the code, is there any part you do not understand? If so, this might happen with other team members as well. 
- Ask for more description or comment, explaining the part. 
- Ask to divide long lines of code. 
- Generally a method should not exceed at most **50** lines. If it exceeds ask for a division.
- Too many nested loops? Ask for better management, provide solutions. Instead of 10 'if's, a 'switch' can suite better.
- Any static number comes out of nowhere? Ask for a change, either with a local variable or exported variable.
- Ambiguous naming for variables could be a problem in the future. Make sure all variables have pretty names, even if they are long.

## 5. Can the code be shorter?
The solution might be satisfying. But is there any better solution? 
- Check return values.
- Check for duplicate code.

## 6. Test, test, TEST and more test.
- Check if the unit tests cover all code implemented.
- Check if the unit tests cover all the cases. _null arrays, 0 values_
- Check if there is any gap or missing point. If so, provide with a unit test request.
- Fetch the branch in your local, and try it out yourself. See if the project is running. Open your browser and see UI changes yourself.
- Check method descriptions with parameters, if any is missing ask for it. _We are not going to remember everything._

## 7. Approve 🎉
Good Job! If you reached this far as a reviewer, then you can approve the pull request.
If you find any mentioned cases above, then **reject** it, add comment, ask for what you expect in the future.

## 8. Complete pull request
Now you can complete the pull request.