## Goal              
For the second iteration, our goal for this iteration is to improve the navigation, the appearance of the voting result page. We also want to add an ending date for voting a poll. And the last thing is to externalize configuration data for the security section.
## Iteration Features        
1. The polls owner can config an ending date for themselves.
2. The polls can redirect the user to the index page in some cases.
3. On the polls index page, should have a "vote" and "result" link for each question.
4. For the polls detail page, it should have "Back to List of Polls".
5. For the polls result on the page, it should have "Back to List of Polls".
## Acceptance Criteria
1. The visitors are not allowed for voting the polls which already end.                  
2. The polls should redirect the user to the polls index page and show an error meaasge if the user navigate to the polls detail page when voting is not allowed.
3. The visitors can go to the "vote" and "result" page from the polls index page.
4. The visitors can go back to see the list of polls from the detail page or result page.