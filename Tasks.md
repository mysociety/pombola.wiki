# Tasks

Tasks are a way to manage all the work that needs to be done, such as finding contact details for politicians etc.

## How tasks are created (and deleted)

Tasks cannot be created manually - they are only created by the code. Whenever something in the database is changed it is checked to see if anything needs to be done with it. For example when you create or edit a person the code checks to see if there is a phone number for that person. If not a task is created to find a phone number.

Task are deleted when they no longer need to be done. For example if a person now has a phone number then the task to find it is deleted.

## Doing tasks

There is [an interface](http://mzalendo.mysociety.org/admin/tasks/task/do/) that will show you the next task that needs to be done. You can either complete the task (e.g. find a phone number) or defer the task for a bit. For example if you know that this person will not have a phone number you can defer the task for six months. This means that you will not get asked to find details that have recently been checked.

When you start to do a task it is deferred by twenty minutes. This means that no-one else will try to do the task whilst you are doing it so it is safe to have several people working on it at once. In future some tasks may be suitable for crowd sourcing and this will enable large numbers of people to work on them at once.

Every task has a notes field that can be used to store information for the next time that the task is attempted. An example might be to remember a web page that is currently down, or to phone an office that is closed for holidays. Remember that tasks are deleted as soon as they are done so these notes will be deleted too.

Each time a task is deferred an entry is made in the task log, and the attempt count is increased. These are useful for debugging and making sure that difficult tasks do not prevent simple ones from getting done.

## Task ordering

The ordering is simplistic but should be effective. Each task has a priority, an attempt count and a defer until timestamp. Tasks are presented to be done by first selecting only those that have a defer until timestamp that is in the past (i.e. they are due to be done). These tasks are then presented in priority order, highest priority first. If there are several tasks with the same priority then those that have been attempted the fewest times come first.

This algorithm may need to be tweaked in future.

The priority is currently set depending on the type of task. It is possible to change the priority for an individual task but that is not implemented yet.
