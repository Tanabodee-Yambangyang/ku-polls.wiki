## Goal

The objective of this iteration is to produce an app that others can install and run.
***
## Features

- An installer can recreate the database and your polls using any database.
- Installer can read the instructions to install the apps in Github.
- Installer can read the How to run instruction that include using the virtual env.

***
## Tasks
- Create data fixtures for the users and polls data
- Remove the database from git.
- Write instructions for someone to install the app from Github.
- Test the installation instructions.
- Add “How to Run” instructions


***
## Evaluation Criteria

- Installer can install the application from the How to install instruction.
- Users can run the application from the How run instruction.
- All codes pass flake8.

***
## Retrospective Summary

### What went right?
The application works properly according to the requirements. Installation instructions and how to run commands have been added to Github.

### What went wrong?
The developer forgot to create a directory called data, so the migration failed on the first try. The developer typed the wrong command for running the migration and it makes the job delayed.

### What has been learned?
I've learned a lot of new useful commands and the proper ways to produce an app.