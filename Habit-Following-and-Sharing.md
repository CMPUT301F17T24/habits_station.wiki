### 5.1
| Title  | Description |
| ------------- | ------------- |
| Use Case Name | Follow other’s habits | 
| Participating Actors | Current user | 
| Goal | Allows the current user to follow other’s habits |
| Trigger | Current user chooses to follow another user |
| Precondition | Current user knows who to follow |
| Postcondition | On Success, current user is permitted to follow other’s habits. |
| Basic Flow | 1. Current user clicks follow
|| 2. Current user enter another username
|| 3. The user of the username entered is prompted to grant permission
|| -------------------- Upon permission granted --------------------
|| 4. Click on the profile of other users
|| 5. Status of the user's habits displayed
|| 6. Click on view habit events on one of the habit
|| 7. Habit events displayed |
| Exceptions | 1. Permission not granted
|| 2. System displays a message of access denied |
| Qualities |
| Constraints | Requires other user's permission |
| Includes |
| Extends | Habit |
| Related Artifacts |
| Notes |
| Open Issues | 


### 5.2
| Title  | Description |
| ------------- | ------------- |
| Use Case Name | Follow the user’s habits |
| Participating Actors | Other user |
| Goal | Allow other users to follow the current user’s habits |
| Trigger | Other user chooses to follow |
| Precondition | Other users knows the current user |
| Postcondition | On Success, other user is allowed to follow the current user’s habits  |
| Basic Flow | 1. Other user submits a follow request to current user
|| 2. Current user is prompted to accept or reject
|| -------------------- After accepting request --------------------
|| 3. Other users with permission are allowed to view your profile and your habit details, as the process in the use case "Follow other’s habits" |
| Exceptions | 1. Current user rejects follow request
|| 2.System sends a message to the user sending the request |
| Qualities | 
| Constraints | Requires current user's permission
| Includes |
| extends | habit 
| Related Artifacts |
| Notes |
| Open Issues | 


### 5.3
| Title  | Description |
| ------------- | ------------- |
| Use Case Name | View follows' list |
| Participating Actors | Current user |
| Goal | Display the habit statuses of all other users that are granted to follow by current user |
| Trigger | Current user chooses to view the list of follows |
| Precondition | Current user has other users allowed to follow |
| Postcondition | On Success, current user views the following users’ habit statuses |
| Basic Flow | 1. Current user selects to view follow's habit list
|| 2. Habit list is displayed |
| Exceptions | 1.If there are no follows
|| 2. System displays an error message
|| 3. System returns to step 1 |
| Qualities | 
| Constraints | The habits are ordered by participant name, for each name order by habit title.
| Includes |
| Extends | Habit
| Related Artifacts |
| Notes |
| Open Issues | 