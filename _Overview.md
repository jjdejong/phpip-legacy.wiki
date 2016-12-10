## Home Page ##
Upon logging in, you are directed to the home page. This page is also reached via the "Home" tab on the top right navigation bar.

![home-page](https://github.com/jjdejong/phpip/blob/master/install/screenshots/Home-page.png)

This home page shows your (the connected user's) personal portfolio status and open tasks.

  * **Categories**
The top left box shows the different matter categories you have, and how many matters you have in each. Click in a category row to display the list of your matters.

From this box you will also create new matters. Either click the "+" sign next to a category row to add a new matter to that category, or click "New matter".

  * **Open Tasks**
Your open tasks for the next year are listed in the two boxes on the right (renewals at the bottom, and tasks other than renewals at the top).

Here you can check the tasks you wish to clear and set the date at which they are cleared.

Clicking on a matter reference opens the matter's detail view.

Clicking on a task name brings up a dialog allowing you to see related tasks and edit them.

Users can select task types that they wish to follow more specifically, such as tasks requiring substantive work (drafting applications, responding to examiner actions...). Those tasks are displayed upon checking "Mine".

More specifically, all tasks connected to a matter are by default assigned to the user responsible for the matter and displayed when "All tasks" is checked. However, tasks can be individually reassigned to other users (through an **assigned\_to** field of the [task](Tables#task)). If the current user wishes to see a task in the "Mine" list, he will insert his user name in that task's **assigned\_to** field.

A task can in fact be reassigned to any user. Thus reassigned tasks will appear in that user's "All tasks" list and "Mine" list.

The system can be configured to automatically reassign specific tasks to specific users (such as administrative tasks) or to the matter's responsible user (so that they display in the "Mine" list). This is set in the **default\_responsible** and **use\_matter\_resp** fields of the [event\_name table](Tables#event_name).

  * **Users' tasks**
The bottom left box lists all the users who have open tasks (including reassigned tasks). The numbers represent the open tasks each user has. The date is the most urgent deadline.

Clicking on a user name switches to that user's personal home page, so that anyone can view anyone's tasks. (This system is meant to be transparent so that anyone can check that deadlines are met.)