# Habit Events

### US 02.01.01
| Title  | Description |
| ------------- | ------------- |
| Use Case Name | History list |
| Participating Actors | Habit events |
| Goal | Add a history list holds all old habits |
| Trigger | Habit events uses a history list |
| Precondition | Existing at least one habit event |
| Postcondition | On Success, add habit event into history list |
| Basic Flow | 1.System add habit event into list
|| 2.System shows the history list |
| Exceptions | 1.If there is no available habit events
|| 2.System displays an message| 
| Qualities | Show list in 2 sec
| Constraints |
| Includes |
| Extends |
| Related Artifacts |
| Notes |
| Open Issues | 

### US 02.02.01
| Title  | Description |
| ------------- | ------------- |
| Use Case Name | Comment |
| Participating Actors | Habit events |
| Goal | Add a comment to habit events |
| Trigger | User click comment |
| Precondition | User click comment |
| Postcondition | On Success, add comment |
| Basic Flow | 1.System listen to the user click
|| 2.System shows the textview
|| 3.System add comment |
| Exceptions | 1.If there is input invalid
|| 2.System displays an message |
| Qualities | Show text in good shape, no missing character 
| Constraints | Length of comment 
| Includes |
| Extends | User case 02.05.01 
| Related Artifacts |
| Notes |
| Open Issues | 

### US 02.03.01
| Title  | Description |
| ------------- | ------------- |
| Use Case Name | Add photo |
| Participating Actors | Habit events |
| Goal | Add a photo to habit events |
| Tigger | User click photo |
| Precondition | User click photo |
| Postcondition | On Success, add photo to habit |
| Basic Flow | 1.System listen to the user click
|| 2.System let user choose the photo
|| 3.System add photo |
| Exceptions | 1.If there is oversize
|| 2.System displays an error |
| Qualities | Show photo, with no crop or distorsion
| Constraints | Size of photo does not go over the limit
| Includes | 
| Extends | User case 02.05.01 
| Related Artifacts |
| Notes |
| Open Issues | 

### US 02.04.01
| Title  | Description |
| ------------- | ------------- |
| Use Case Name | View detail |
| Participating Actors | Habit events |
| Goal | View details of habit events |
| Trigger | User click habit events |
| Precondition | User click habit event |
| Postcondition | On Success,show details in view |
| Basic Flow | 1.System listen to the user click
|| 2.System shows the detail view |
| Exceptions | 1.If nothing to show
|| 2.System do not response |
| Qualities | Show details within 2 sec, no missing information
| Constraints |
| Includes | User case 02.05.01 
| Extends |
| Related Artifacts |
| Notes |
| Open Issues | 


### US 02.05.01
| Title  | Description |
| ------------- | ------------- |
| Use Case Name | Edit detail |
| Participating Actors | Habit events |
| Goal | Edit detail of habit events |
| Trigger | User click comment |
| Precondition | User click comment |
| Postcondition | On Success, edit details |
| Basic Flow | 1.System listen to the user click
|| 2.System check the user eligibility of editing
|| 3.System show textview let user input
|| 4.System update the details |
| Exceptions | 1.If user do not have permit to edit
|| 2.System displays an message |
| Qualities | Check exceptions, show editing activity in 2 sec
| Constraints |
| Includes | 
| Extends | US 02.04.01
| Related Artifacts |
| Notes |
| Open Issues | 


### US 02.06.01
| Title  | Description |
| ------------- | ------------- |
| Use Case Name | Delete habit event |
| Participating Actors | Habit events |
| Goal | Delete a habit events |
| Trigger | User click delete |
| Precondition | Exist a bait event |
| Postcondition | On Success, delete the habit event |
| Basic Flow | 1.System listen to the user click
|| 2.System check the user eligibility of editing
|| 3.System delete the habit event |
| Exceptions | 1.If user do not have permit to delete
|| 2.System displays an message |
| Qualities | Check exceptions, update correct details
| Constraints | If add photo, make sure the size is limited. Similarly, if edit text, make sure the not over length
| Includes |
| Extends | User case 02.05.01 
| Related Artifacts |
| Notes |
| Open Issues | 


### US 02.07.01
| Title  | Description |
| ------------- | ------------- |
| Use Case Name | Limit photo |
| Participating Actors | Habit events |
| Goal | Check a photo size |
| Trigger | User add photo |
| Precondition | User add photo |
| Postcondition | On Success, add photo to habit |
| Basic Flow | 1.System listen to the user click
|| 2.System let user choose the photo
|| 3.System check the size of photo
|| 4.System add the photo |
| Exceptions | 1.If there is oversize
|| 2.System displays an error |
| Qualities | Make sure check the size
| Constraints |
| Includes |
| Extends | User case 02.05.01 
| Related Artifacts |
| Notes |
| Open Issues | 