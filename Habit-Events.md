### 2.1
| Title  | Description |
| ------------- | ------------- |
| Use Case Name | History list |
| Participating Actors | Participant of habit management |
| Goal | To add a habit event into habit history upon finish a habit |
| Trigger | A habit has completed (click finish) |
| Precondition | A habit in-progress exists |
| Postcondition | On success, add habit event into history list |
| Basic Flow | 1. A habit in-progress is finished (click finish)
|| 2. Add habit event into history list
|| 3. Show the history list |
| Exceptions | 1. If there are no habit in-progress | 
| Qualities |
| Constraints |
| Includes |
| Extends |
| Related Artifacts |
| Notes |
| Open Issues | 

### 2.2
| Title  | Description |
| ------------- | ------------- |
| Use Case Name | Comment |
| Participating Actors | Participant of habit management |
| Goal | Add a comment to habit events |
| Trigger | Click comment |
| Precondition | Habit events exist in habit history |
| Postcondition | On Success, add comment |
| Basic Flow | 1. Click comment
|| 2. System shows a textbox to enter
|| 3. User enters comment
|| 4. Comment is added to the habit event |
| Exceptions | 1. The input is invalid |
| Qualities | Show text in good shape, no missing character |
| Constraints | Length of comment no more than 20 characters |
| Includes |
| Extends | Edit details (habit events) |
| Related Artifacts |
| Notes |
| Open Issues | 

### 2.3
| Title  | Description |
| ------------- | ------------- |
| Use Case Name | Add photo |
| Participating Actors | Participant of habit management |
| Goal | Add a photo to habit events |
| Trigger | Click add photo |
| Precondition | User has a photo |
| Postcondition | On Success, add photo to habit |
| Basic Flow | 1. Click add photo |
|| 2. Select a photo
|| 3. Add photo to the habit event |
| Exceptions | 1. The photo is oversized |
| Qualities | Show photo, with no crop or distorsion |
| Constraints | The size of photo does not exceed 65536 bytes |
| Includes | 
| Extends | Edit details (habit events) |
| Related Artifacts |
| Notes |
| Open Issues | 

### 2.4
| Title  | Description |
| ------------- | ------------- |
| Use Case Name | View detail |
| Participating Actors | Participant of habit management |
| Goal | View details of habit events |
| Trigger | User click view habit event details |
| Precondition | Habit event exists in habit history |
| Postcondition | On Success, show habit event details |
| Basic Flow | 1. Click view details of a habit event
|| 2. The details of habit event display |
| Exceptions | 1. Nothing to show |
|| 2. System do not response |
| Qualities | Show details with no missing information |
| Constraints |
| Includes | Edit details (habit events)
| Extends |
| Related Artifacts |
| Notes |
| Open Issues | 


### 2.5
| Title  | Description |
| ------------- | ------------- |
| Use Case Name | Edit details |
| Participating Actors | Participant of habit management |
| Goal | Edit details of habit events |
| Trigger | Click edit on habit details |
| Precondition | Habit event exists in habit history |
| Postcondition | On Success, details are edited |
| Basic Flow | 1. Click edit habit details
|| 2. Show a textbox for user input
|| 3. Update the details |
| Exceptions | 
| Qualities | Check exceptions, show editing activity in 2 sec |
| Constraints | Comment is no more than 20 characters, the photo size is not over 65536 bytes |
| Includes | 
| Extends | View details (habit events)
| Related Artifacts |
| Notes |
| Open Issues | 


### 2.6
| Title  | Description |
| ------------- | ------------- |
| Use Case Name | Delete habit event |
| Participating Actors | Participant of habit management |
| Goal | To remove a habit event from history |
| Trigger | Click delete |
| Precondition | Habit event exists in habit history |
| Postcondition | On Success, delete the habit event |
| Basic Flow | 1. Click delete
|| 2. Habit event is removed from the list |
| Exceptions | 
| Qualities | Check exceptions, update correct details
| Constraints |
| Includes |
| Extends | Edit details (habit events)
| Related Artifacts |
| Notes |
| Open Issues | 


### 2.7
| Title  | Description |
| ------------- | ------------- |
| Use Case Name | Limit photo size |
| Participating Actors | System administrator |
| Goal | Assure the photo size is not overlimit (65536 bytes) |
| Trigger | User add photo |
| Precondition | Participant selects add photo |
| Postcondition | On Success, add photo to habit |
| Basic Flow | 1. Participant clicks add photo
|| 2. Participant selects a photo
|| 3. System check the size of photo |
| Exceptions | 1. The photo is oversized |
| Qualities | Restrict the participant from adding oversized photos |
| Constraints |
| Includes |
| Extends | Edit details (habit events)
| Related Artifacts |
| Notes |
| Open Issues | 