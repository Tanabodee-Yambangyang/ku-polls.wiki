## Goal

The objective of this iteration is to improve the navigation and page layout, add an end date for a poll, and add some useful methods so that views can query a poll using methods instead of testing attributes directly. Another objective is to externalize configuration data for security and portability.

***
## Features

- The administrator can now set the question's `end_date`.
- The question will not accept a new vote after the `end_date`.
- For the question whose `end_date` has passed, access to the voting page will be denied. Users who attempted to visit the voting page will be routed to the index page for the polling application.
- Show the error message on each page when users do what is not allowed.
- There are now 2 buttons next to the Questions on the index page of the poll. One will take you to the poll results page, while the other will take you to the voting page. For the question whose `end_date` has passed, the voting button will automatically be hidden.

***
## Tasks
- Add end_date attribute
- Add two methods `is_published` and `can_vote`
- Create **unit tests** for `is_published` and `can_vote`
- Create error message on the page when voting is not allowed
- Improve navigation between pages
- Improve the appearance of voting results page
- Add a **results** links for each question
- Redirect the base URL of the web site to the polls index page
- Add `.env` file with the values

***
## Evaluation Criteria

- Every unit test needs to succeed.
- The appropriately published question must appear on the Poll's index page.
- The vote button for each question pertaining to the can vote correctly must be visible on the poll's index page.
- Voting on the question must be limited because the `end_date` has passed. A redirect to the poll's index page must be made for any attempt to access the voting page.

***
## Retrospective Summary

### What went right?

The second iteration has been completed. The application can run properly. All features and requirements have been added.

### What went wrong?

Development is delayed for two reasons: 1.Developer start working quite late 2.The developer forgot to run the migration and later encountered this error.

### What has been learned?

I've learned a lot about Model structure. And learn a lot about implementing html file.

### What will we commit to improve in the next iteration?

* Start the work early.
* Check for errors carefully.
