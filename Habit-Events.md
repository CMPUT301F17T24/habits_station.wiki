### UC 2-1
| Title  | Description |
| ------------- | ------------- |
| Use Case Name | Add habit event |
| Participating Actors | Current user |
| Goal | To add a habit event into habit history upon finish a habit |
| Trigger | A habit has completed (click finish) |
| Precondition | A habit is in-progress |
| Postcondition | On success, add habit event into history list |
| Basic Flow | 1. A habit in-progress is finished (click finish)
|| 2. Add habit event into history list
|| 3. Show the history list |
| Exceptions | 1. If there are no habit in-progress | 
| Qualities |
| Constraints |
| Includes |
| Extends |
| Related Artifacts | US 02.01.01
| Notes |
| Open Issues | 

### UC 2-2
| Title  | Description |
| ------------- | ------------- |
| Use Case Name | Comment |
| Participating Actors | Current user |
| Goal | Add a comment to habit events |
| Trigger | Click comment |
| Precondition | A habit is in-progress |
| Postcondition | On Success, add comment |
| Basic Flow | 1. Click comment
|| 2. System shows a textbox to enter
|| 3. User enters comment
|| 4. Comment is added to the habit event |
| Exceptions | 1. The input is invalid 
|| 2. System displays error message |
| Qualities | Show text in good shape, no missing character |
| Constraints | Length of comment no more than 20 characters |
| Includes |
| Extends | UC 2-5 Edit details (habit events) |
| Related Artifacts | US 02.02.01
| Notes |
| Open Issues | 

### UC 2-3
| Title  | Description |
| ------------- | ------------- |
| Use Case Name | Add photo |
| Participating Actors | Current user |
| Goal | Add a photo to habit events |
| Trigger | Click add photo |
| Precondition | User has a photo |
| Postcondition | On Success, add photo to habit |
| Basic Flow | 1. Click add photo |
|| 2. Select a photo
|| 3. Add photo to the habit event |
| Exceptions | 1. The photo is oversized 
|| 2. System displays an error message |
| Qualities | Show photo, with no crop or distorsion |
| Constraints | The size of photo does not exceed 65536 bytes |
| Includes | 
| Extends | UC 2-1 Add habit event
||  UC 2-5 Edit details (habit events) |
| Related Artifacts | US 02.03.01
| Notes |
| Open Issues | 

### UC 2-4
| Title  | Description |
| ------------- | ------------- |
| Use Case Name | View detail |
| Participating Actors | Current user |
| Goal | View details of habit events |
| Trigger | User click view habit event details |
| Precondition | Habit event exists |
| Postcondition | On Success, show habit event details |
| Basic Flow | 1. Click view details of a habit event
|| 2. The details of habit event display |
| Exceptions | 1. Nothing to show |
|| 2. System do not respond |
| Qualities | Show details with no missing information |
| Constraints |
| Includes | UC 2-5 Edit details (habit events) |
| Extends |
| Related Artifacts | US 02.04.01
| Notes |
| Open Issues | 


### UC 2-5
| Title  | Description |
| ------------- | ------------- |
| Use Case Name | Edit details |
| Participating Actors | Current user |
| Goal | Edit details of habit events |
| Trigger | Click edit on habit details |
| Precondition | Habit event exists |
| Postcondition | On Success, details are edited |
| Basic Flow | 1. Click edit habit details
|| 2. Show a textbox for user input
|| 3. Update the details |
| Exceptions | 
| Qualities | Check exceptions, show editing activity in 2 sec |
| Constraints | Comment is no more than 20 characters, the photo size is not over 65536 bytes |
| Includes | 
| Extends | UC 2-4 View details (habit events) |
| Related Artifacts | US 02.05.01
| Notes |
| Open Issues | 


### UC 2-6
| Title  | Description |
| ------------- | ------------- |
| Use Case Name | Delete habit event |
| Participating Actors | Current user |
| Goal | To remove a habit event from list |
| Trigger | Click delete |
| Precondition | Habit event exists |
| Postcondition | On Success, delete the habit event |
| Basic Flow | 1. Click delete
|| 2. Habit event is removed from the list |
| Exceptions | 
| Qualities | The habit is successfully removed from the list
| Constraints |
| Includes |
| Extends | UC 2-5 Edit details (habit events) |
| Related Artifacts | US 02.06.01
| Notes |
| Open Issues | 


### UC 2-7
| Title  | Description |
| ------------- | ------------- |
| Use Case Name | Limit photo size |
| Participating Actors | System administrator |
| Goal | Assure the photo size is not overlimit (65536 bytes) |
| Trigger | User add photo |
| Precondition | User selects add photo |
| Postcondition | On Success, add photo to habit |
| Basic Flow | 1. User clicks add photo
|| 2. User selects a photo
|| 3. System check the size of photo |
| Exceptions | 1. The photo is oversized 
|| 2. The photo is unsuccessfully added |
| Qualities | Restrict the user from adding oversized photos |
| Constraints |
| Includes |
| Extends | UC 2-5 Edit details (habit events) |
| Related Artifacts | US 02.07.01
| Notes |
| Open Issues | 