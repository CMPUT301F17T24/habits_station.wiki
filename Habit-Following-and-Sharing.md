# Habit Following and Sharing

### UC 05.01.01
| Title  | Description |
| ------------- | ------------- |
| Use Case Name |  Follow other’s habits | 
| Participating Actors |  Follow_Share | 
| Goal | Follow _Share allows the user to follow other’s habits (all/  partial / most recent) |
| Tigger | Follow_Share chooses the search option |
| Precondition | Follow_Share knows the keywords related to some habit |
| Postcondition | On Success, Followe_Share allows the user to follow other’s habits (all/  partial / most recent)
If failure,  Followe_Share denies the follow request |
| Basic Flow | 1.System prompts Follow_User to enter keywords
||2.Follow_Share submits the keyword
||3.System lists matching habits, prompting for a selection
||4.Follow_Share browses and select a habit
||5.Follow_Share chooses: follow 
||6.System checks if the habit is allowed to be followed  |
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


### UC 05.01.02
| Title  | Description |
| ------------- | ------------- |
| Use Case Name | Follow the user’s habits |
| Participating Actors | Follow_Share |
| Goal | Follow _Share allows the others to follow the current user’s habits (all/  partial / most recent) |
| Tigger | Follow_Share chooses the search option |
| Precondition | Follow_Share knows the keywords related to the current user’s habit |
| Postcondition | On Success, Followe_Share allows others to follow the current user’s habits (all/  partial / most recent) If failure,  Followe_Share denies other users’ requests |
| Basic Flow | 1.System prompts Follow_User to enter keywords
|| 2.Follow_Share submits the keyword
|| 3.System lists matching habits of the current user, prompting for a selection
|| 4.Follow_Share browses and select a habit
|| 5.Follow_Share chooses: follow 
|| 6.System checks if the current user’s  habit is allowed to be followed |
| Exceptions | 1.If there is no matching habit
|| 2.System displays an error
|| 3.System returns to step 1 |
| Qualities | System responds in 2 seconds
| Constraints |  ask for my permission
| Includes |
| extends | habit 
| Related Artifacts |
| Notes |
| Open Issues | 


### UC 05.03.01
| Title  | Description |
| ------------- | ------------- |
| Use Case Name | View habit list |
| Participating Actors | Follow_Share |
| Goal | Follow _Share shows the following users’ habit statuses (all/  partial / most recent) |
| Trigger | Follow_Share chooses the search option |
| Precondition | Follow_Share knows the current user’s following habits |
| Postcondition | On Success, Followe_Share shows the following users’ habit statuses (all/  partial / most recent) |
| Basic Flow | 1.System prompts Follow_User to do the next action
|| 2.Follow_Share chooses: view
|| 3.System shows the habit list,ordering by participant identifier then habit title. |
| Exceptions | 1.If there is no following habit
|| 2.System displays an error
|| 3.System returns to step 1 |
| Qualities | System responds in 2 seconds
| Constraints |   the habits are followed by the user
| Includes |
| Extends | habit
| Related Artifacts |
| Notes |
| Open Issues | 