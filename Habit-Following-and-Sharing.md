### UC 5-1
| Title  | Description |
| ------------- | ------------- |
| Use Case Name | Follow other’s habits | 
| Participating Actors | Current user | 
| Goal | Allows the current user to follow other’s habits |
| Trigger | Current user chooses to follow the habit |
| Precondition | Current user knows the keywords related to some habit |
| Postcondition | On Success, current user is permitted to follow other’s habits. |
| Basic Flow | 1. System prompts current user to enter keyword
|| 2. Current user submits the keyword
|| 3. System lists matching habits, prompting for a selection
|| 4. Current user browses and select a habit to follow 
|| 5. System checks if the habit is allowed to be followed |
| Exceptions | 1. If there are no matching habit
|| 2. System displays an error message
|| 3. System returns to step 1 |
| Qualities | System responds in 2 seconds |
| Constraints | Requires other user's permission |
| Includes |
| Extends | UC 1 Habit |
| Related Artifacts | US 05.01.01
| Notes |
| Open Issues | 


### UC 5-2
| Title  | Description |
| ------------- | ------------- |
| Use Case Name | Follow the user’s habits |
| Participating Actors | Other user |
| Goal | Allow other users to follow the current user’s habits |
| Trigger | Other user chooses to follow the current user |
| Precondition | Other user knows the keywords related to the current user’s habit |
| Postcondition | On Success, other user is allowed to follow the current user’s habits  |
| Basic Flow | 1. System prompts other user to enter keywords
|| 2. Other user submits a keyword
|| 3. System lists matching habits of the current user, prompting for a selection
|| 4. Other user browses and select a habit to follow 
|| 5. System checks if the current user’s  habit is allowed to be followed |
| Exceptions | 1. If there are no matching habit
|| 2. System displays an error message
|| 3. System returns to step 1 |
| Qualities | System responds in 2 seconds
| Constraints | Requires current user's permission
| Includes |
| Extends | UC 1 Habit |
| Related Artifacts | US 05.02.01
| Notes |
| Open Issues | 


### UC 5-3
| Title  | Description |
| ------------- | ------------- |
| Use Case Name | View follows' list |
| Participating Actors | Current user |
| Goal | Display the habit statuses of all following habits |
| Trigger | Current user chooses to view the list of habit status |
| Precondition | Current user has following habits |
| Postcondition | On Success, current user views the following users’ habit statuses |
| Basic Flow | 1.System prompts current user to do the next action
|| 2. Current user selects to view follow's habit list
|| 3. Habit list is displayed |
| Exceptions | 1.If there are no following habits
|| 2. System displays an error message
|| 3. System returns to step 1 |
| Qualities | System responds in 2 seconds
| Constraints | The habits are followed by current user, ordered by username, for each name order by habit title |
| Includes |
| Extends | UC 1 Habit |
| Related Artifacts | US 05.03.01
| Notes |
| Open Issues | 