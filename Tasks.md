# Tasks

Tasks are a way to manage all the work that needs to be done, such as finding contact details for politicians etc.

## How tasks are created (and deleted)

Tasks cannot be created manually - they are only created by the code. Whenever something in the database is changed it is checked to see if anything needs to be done with it. For example when you create or edit a person the code checks to see if there is a phone number for that person. If not a task is created to find a phone number.

Task are deleted when they no longer need to be done. For example if a person now has a phone number then the task to find it is deleted.

## Doing tasks

There is an interface that will show you the next task that needs to be done. You can either complete the task (eg find a phone number) or defer the task for a bit. For example if you know that 