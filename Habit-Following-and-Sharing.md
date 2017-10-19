# Habit Following and Sharing

### UC 5.1.1
| Title  | Description |
| ------------- | ------------- |
| Use Case Name |  Follow other’s habits | 
| Participating Actors |  Current user | 
| Goal | Allows the current user to follow other’s habits |
| Tigger | Current user chooses to follow the habit |
| Precondition | Current user knows the keywords related to some habit |
| Postcondition | On Success, Current user is permitted to follow other’s habits.  |
| Basic Flow | 1.System prompts Current user to enter keywords
||2.Current user submits the keyword
||3.System lists matching habits, prompting for a selection
||4.Current user browses and select a habit to follow 
||5.System checks if the habit is allowed to be followed  |
| Exceptions |1.If there is no matching habit
||2.System displays an error
||3.System returns to step 1  |
| Qualities | System responds in 2 seconds
| Constraints | ask for other's permission
| Includes |
| extends | habit
| Related Artifacts |
| Notes |
| Open Issues | 


### UC 5.1.2
| Title  | Description |
| ------------- | ------------- |
| Use Case Name | Follow the user’s habits |
| Participating Actors | Other user |
| Goal | Other User is allowed to follow the current user’s habits |
| Tigger | Other user chooses to follow |
| Precondition | Other user knows the keywords related to the current user’s habit |
| Postcondition | On Success, Other user is allowed to follow the current user’s habits  |
| Basic Flow | 1.System prompts Other user to enter keywords
|| 2.Other user submits the keyword
|| 3.System lists matching habits of the current user, prompting for a selection
|| 4.Other user browses and select a habit to follow 
|| 5.System checks if the current user’s  habit is allowed to be followed |
| Exceptions | 1.If there is no matching habit
|| 2.System displays an error
|| 3.System returns to step 1 |
| Qualities | System responds in 2 seconds
| Constraints |  ask for current user's permission
| Includes |
| extends | habit 
| Related Artifacts |
| Notes |
| Open Issues | 


### UC 5.3.1
| Title  | Description |
| ------------- | ------------- |
| Use Case Name | View habit list |
| Participating Actors | Current user |
| Goal | Current user shows the habit statuses of all the following habits|
| Trigger | Current user chooses to view the list of habit status  |
| Precondition | Current user has following habits |
| Postcondition | On Success, Current user views the following users’ habit statuses |
| Basic Flow | 1.System prompts Current user to do the next action
|| 2.Current user wants to view the list
|| 3.System shows the habit list |
| Exceptions | 1.If there is no following habit
|| 2.System displays an error
|| 3.System returns to step 1 |
| Qualities | System responds in 2 seconds
| Constraints |   the habits are followed by the user, the habits are ordering by participant identifier then habit title.
| Includes |
| Extends | habit
| Related Artifacts |
| Notes |
| Open Issues | 