---
title: "Database automations"
emoji: null
description: "Improve your efficiency by automating the most tedious parts of your work."
url: "https://www.notion.com/help/database-automations"
key: "help:database-automations"
coverImage: "https://img.youtube.com/vi/55zNDdiEZRg/maxresdefault.jpg"
category: "Automations"
categoryKey: "category:automations"
---

Database automations take actions when something changes in a database. For example, an automation can assign a task when its status changes or send a Slack notification when someone adds a page.

Each automation has a trigger, which starts the automation, and one or more actions, which determine what happens next.

Keep in mind:

* Automations can’t act on pages with restricted access. You can check and change page access in the share menu.

* Database automations can’t be triggered by other automations. For example, a recurring template or an automation that creates a page won’t trigger another database automation.

* Button actions can trigger database automations. For example, a button that creates a page can trigger an automation.

## Who can use database automations?

* Database automations are available on paid plans across all platforms.

* Database automations can be created, edited, or deleted by paid plan users who have full access to the database.

* Guests can’t create database automations.

* Free Plan users can't create database automations, including ones that send Slack notifications. If you try to add a `Send Slack notification` to action on the Free Plan, you'll see a prompt to upgrade your plan.

* Slack automations can only be edited by the automation creator.

* Free Plan users can turn existing template automations on or off, but can’t add or change their actions. Slack notification, Send mail, and Send webhook actions won’t run on the Free Plan.

## Create a database automation

1. At the top of your database, select `⚡` → `New automation`.

2\. Give your automation a name, if you’d like.

3\. Select `New trigger` and choose a trigger. To add more triggers, select `Add trigger`.

4\. Select `New action` and choose an action. To add more actions, select `Add action`.

5\. Select `Create`.

You can also add a button property to your database to take actions when you select the button.

Did you know you can also add a button property to your database? With the click of a button, actions can be taken on your database on your behalf. [Learn more here →](https://www.notion.com/help/database-buttons)

## Database automation triggers

A trigger is the event that starts an automation. An automation can have one or more triggers.

For multiple triggers, choose whether the automation runs `When any triggers occur` or `When all triggers occur`. Select `any` or `all` in the trigger header to switch between these options.

If you choose `all` and use multiple `is edited` triggers, the edits must happen within about three seconds of each other. Otherwise, the automation might not run. To avoid this, you can:

* Create a separate automation for each trigger.

* Choose a more specific trigger, such as `is set to` or `contains`.

You can choose from three types of triggers:

* **`Page added`****:** Runs when a new page is added to the database.

* **`A property`** or **`Any property edited`**: Runs when a specific property or any property in the database is edited. Choose a property from the `Property` section of the trigger menu. For name, person, number, text, select, and relation properties, you can choose which kinds of edits trigger the automation. For example, you could set a contact’s state to New Jersey when their phone number starts with 732.

* **`Every…`****:** Runs on a schedule you set, such as daily, weekly, or monthly. You can also choose a time, start and end dates, and time zone.

The `Every…` trigger works with all actions except `Edit property`. You can’t combine a recurring trigger with another type of trigger.

You can also add multiple conditions to a trigger so that more than one condition must be true for the automation to run.

## Database automation actions

An automation can take one or more actions. To add or edit pages with an automation, make sure you have permission to edit the relevant pages and databases. Pages being edited must not be in `Private` or `Shared`.

Choose from these actions:

* **`Edit property`****:** Edits properties of the page that triggered the automation. For multi-select, people, and relation properties, you can add or remove individual values without replacing all values. For example, an automation can add your name to a task’s people property while keeping other assignees.

* **`Add page to…`****:** Adds a page to a database you choose and edits its properties.

* **`Edit pages in…`****:** Edits pages and properties in a database you choose.

* **`Archive pages…`****:** Archives the pages you specify in a database. This action is available on the Business and Enterprise Plans.

* **`Send notification to…`****:** Sends a message to up to 20 people in your workspace, or to people associated with a people property in your database.

* **`Send mail…`****:** Sends an email from your Gmail account to one or more recipients.

* **`Send webhook`****:** Sends an HTTP POST request to a specified URL.

* **`Send Slack notification to…`****:** Sends a custom notification to a Slack channel. You can add one Slack notification action per database automation. This feature is only available on paid plans.

* **`Define variables`****:** Creates a custom variable using mentions and formulas. You can use the variable in other actions in the automation.

### Send mail

The `Send mail…` action sends an email from your Gmail account when an automation is triggered.

Before you start:

* You need a Gmail account.

* Only the person who linked the Gmail account can edit the linked mail action.

* Emails may take up to two minutes to arrive.

* Gmail limits the number of recipients per message and the number of emails you can send in a day.

To set up an email action:

1. At the top of your database, select `⚡` → `New automation`, or open an existing automation.

2. Select `New action` or `Add action` → `Send mail…`.

3. Check the account next to `Send mail from`. To use another Gmail account, select your email address → `Add Gmail Account`.

4. Set up your email:

   * **`To`****:** Choose a person property, a workspace member, or an email address. The address can be outside your workspace or organization.

   * **`CC/BCC`****:** Add optional CC or BCC recipients.

   * **`Subject`****:** Enter a subject. Select `@` to add a mention or trigger-page property, or `∑` to add a formula.

   * **`Message`****:** Enter a message. Select `@` to add a mention or trigger-page property, or `∑` to add a formula.

   * **`Send with display name`****:** Add an opti

     onal display name. You can use `@` to add a mention or trigger-page property, or `∑` to add a formula.

     ![hc: display name for gmail automation](https://images.ctfassets.net/spoqsaf9291f/QudfXyEND9ZCYOnERZ7zB/f665b5cfc16160b39ba81b2680ca03a6/Reference_Visuals_Group_122__2_.png)

   * **`Send replies to`****:** Optionally, choose a person property or workspace member to receive replies instead of the sending address.

### Define variables

You can create a custom variable using mentions and formulas, then use it in other actions in the same automation.

1. At the top of your database, select `⚡` → `New automation`, or open an existing automation.

2. Select `New action` or `Add action` → `Define variables`.

3. Select `Variable 1` to name, edit, or duplicate the variable. To add another variable,select `Add variable`.

4. Select `@` or `∑` in the variable field to define it.

5. Use the variable in another action in your automation.

For example, you can use a variable to mark all sub-items complete when a parent task is marked complete:

1. At the top of your database, select `⚡` → `New automation`, or open an existing automation.

2. Set the trigger to `Status set to Complete`.

3. Select `New action` or `Add action` → `Define variables`.

4. Select `∑` below `Variable 1`.

5. In the formula window, select `Trigger page` from the list of properties.

6. Add a period after `Trigger page` so the formula reads `Trigger page.`. The trigger page’s properties will appear in the list.

7. Select `Sub-item`. The formula will read `Trigger page.Sub-item`.

8. Select `Save`. The variable now refers to the sub-items of the page that triggers the automation.

9. In the automation settings, select `Add action` → `Edit pages in…`.

10. Open `Select database` and select `Variable 1`.

11. Open `Edit a property` and select `Status`.

12. Open `Select` and select `Complete`.

13. Select `Save`.

When you mark a parent task complete, the automation will also mark its sub-items complete.

## Use mentions & formulas in actions

You can use mentions and formulas in database automation actions, but not in triggers. For example, you can:

* Add a date to the name of a new database page.

* Send a notification that mentions a page.

* Calculate how long a resolved ticket took to complete and include the result in a message.

To add a mention or formula:

1. At the top of your database, select `⚡` → `New automation`, or open an existing automation.

2. Select `New action` or `Add action`, then choose an action.

3. In an action field, select `@` to add a mention or trigger-page property. Select `∑` to add a formula.

4. Select `Save`.

## Troubleshoot database automation errors

If an automation has errors while you’re creating or editing it, you’ll see information about what needs to be fixed. You won’t be able to save it until you make the required corrections.

An automation that previously worked may pause if it encounters an error. Notion sends notifications for some errors, such as a missing database or property, or an invalid Gmail or Slack connection. You may not receive a notification for other errors, including formula or webhook issues.

To fix and resume a paused automation:

1. Open the notification, if you received one, and fix the automation.

2. Open the database and select `⚡` at the top.

3. Hover over the automation and select `•••`.

4. Turn on `Active`.

Other things to check:

* **Empty fields in date calculations:** An automation may fail if a formula such as

  `dateAdd` uses an empty or undefined field. Create a filtered view that includes only pages where the field isn’t empty, then set the automation to run on that view.

* **View filters:** If the automation runs on a specific view, make sure the view includes the pages the automation needs to act on.

## Edit, pause, or delete database automations

1. At the top of your database, select `⚡`.

2. Hover over the automation and select `•••`.

3. Select `Edit`, `Duplicate`, or `Delete`. To pause the automation, turn off `Active`. Turn it back on to resume the automation.

Editing a Slack notification action requires edit access to the connected Slack account. For a personal connection, that’s the person who connected it.


## FAQs

### How frequently does Notion check for property changes?

Database automations group page edits within a three-second window before evaluating triggers. For example, if a change is made and then reversed within that window, the automation may not see a property change.


### Can an automation run on a single database view?

Yes. When you create an automation, you can choose whether it applies to the entire database or a specific view. If the view’s filters change, the automation applies to the updated set of pages.


### Can guests with full access to a database create automations?

No. Guests can’t create database automations.


### Why isn’t my database automation triggering?

Check whether:

* Another automation is expected to trigger it. Database automations can’t be triggered by other automations. Try a non-automated trigger instead.

* The page no longer matches the view’s filters after an edit. The page must still match the view when the trigger occurs.

* The database is locked.

* Your workspace is on the Free Plan and the automation sends a Slack notification. Slack notifications from database automations only work on paid plans.
