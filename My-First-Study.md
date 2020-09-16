This is a walk-through tutorial on how to create a common study with one questionnaire, one question, and one participant.

Before you start, make sure you are logged into Somnus with a researcher account. You should see 4 tabs in the bottom menu, including "Editor" and "Data", which are not available to study participants:

![Home screen as a researcher](img/home_researcher.png)

Click the "Editor" button to open the editing area used for creating and editing studies.

## 1. Create a study

We start out by creating a study, which will be the main container for our questionnaires and everything related.

While on the "Studies" sub-tab, scroll to the bottom and enter a name into the "New Study" field, then click "Create":

![New study](img/new-study.png)

You should now see a new Card created for your study. It contains tools to manage access for other researchers and to add participants.

## 2. Create a questionnaire

Now that we have a study in place, we can create a questionnaire for it.

Switch to the "Questionnaires" sub-tab and click the floating "+" button at the bottom right. A form pops up where you enter a name for the new questionaire, and select the study it should be associated with from the drop-down select. Once filled out, click "Save".

![Questionnaire form](img/questionnaire-form.png)

A new entry appears for the just-created questionnaire. Clicking the entry opens the pop-up form again for editing that questionnaire. There are two additional buttons, one for duplicating a questionnaire, and another one to schedule days and time when it should be presented to certain participants.

## 3. Create a question

So far, our questionnaire is empty, so let's create a question for it.

Switch to the "Questions" sub-tab and click the floating "+" button at the bottom right. Again, this opens a pop-up form asking for a name, which questionnaire it belongs to, and what answer type is expected. When done filling out, click "Save".

![Question form](img/question-form.png)

## 4. Create accounts for participants

Study participants need a user account on Somnus, so they can be linked to studies and receive scheduled questions.

Switch to the "Users" sub-tab and click the "+" button. Enter a username (later used for login), then click "Create".

![Create user](img/create-user.png)

## 5. Add user to the study

Go back to the "Studies" sub-tab, find the study created before, and click the "+" button under "Participants". Now select the just-created user in the list that appears.

## 6. Schedule dates and times for showing the questionnaire

Switch to the questionnaires tab and click the "Schedules" button next to the questionnaire created earlier. The only participant is listed there, but nothing scheduled yet. Click the participant, opening a form for configuring the schedule.

Enter start and end dates and times, as well as how many times the questionnaire should be posed each day. It will be presented to that participant every day in the date range, with the first daily occurrence at the start time, the last one at the end time, and all others evenly distributed in-between. At the bottom, the form shows the resulting presentation times throughout a day.

![Schedule editor form](img/schedule-editor.png)

## 7. Send password token to participans

Before logging in for the first time, Somnus users need to set a password. This is done with a so-called password-reset token; a code which allows for setting a new password. Such a token is valid only for a limited amount of time, and can only be used once.

Switch to the "Users" sub-tab, click a user, and click "Generate new token". Copy the appeared token and send it to the participant. Please make sure to keep that code as secret/confidential as practically possible, e.g. don't share it on publically visible documents. One option is to send individual emails to participants, containing their own code.