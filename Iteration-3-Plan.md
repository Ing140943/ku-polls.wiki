# Iteration goal
In the third iteration, our goal is to implement user authentication to our KU polls web application. Unauthenticated user can only view a list of polls and poll's result but can't vote for it. Authenticated user can view and submit a vote for each question. In order to acquire a fair poll's result, application should restrict each account to vote only 1 time for a particular question. If authenticated user select a question that voted already, question should display the previous answer and a new vote should overwrite previous one(only if poll is valid).

## Features
Authentication that restrict only authenticated user to vote for poll(1 per account).
Registration to create an account.
Login to gain an access to vote for the poll and Logout after finish.
Overwrite previous vote by a new vote if poll is valid.
Requirement for unit testing iteration3
## Evaluation Criteria
Web visitor can view a list of polls and poll's result.
Web visitor can register to create an account.
After create an account, web visitor can login to the website.
User can view and submit a vote for each question.
If user select a voted question, application is display a previous vote.
If question is valid, user's new vote will overwrite a previous vote.
If question is not valid, user's can't overwrite a previous vote.