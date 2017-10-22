## Habits

### 1.1
| Title  | Description |
| ------------- | ------------- | 
| Use Case Name | Add new habit |
| Participating Actors | Participant of habit management |
| Goal| Add a new habit |
| Trigger | Click add |
| Precondition | User know what habit they want to add and the details of it | 
| Postcondition | Append a habit into list and show up on screen |
| Basic Flow | 1. User enter habit name 
|| 2. Enter why add the habit
|| 3. When to start
|| 4. How often to do it |
| Exceptions | 
| Qualities |
| Constraints | 1. The title of the habit should not exceed 20 characters
|| 2. The habit reason should not exceed 30 characters |
| Includes |
| Extends |
| Related Artifacts |
| Notes |
| Open Issues | 

### 1.2
| Title  | Description |
| ------------- | ------------- | 
| Use Case Name | Show schedule |
| Participating Actors | Participant of habit management |
| Goal | Show what day in a week user should do habit |
| Trigger | Click view detail of a habit |
| Precondition | User already set a date |
| Postcondition | Show up on schedule |
| Basic Flow | 1. Set up in add a habit or edit habit
|| 2. Show up on schedule |
| Exceptions | |
| Qualities |
| Constraints |
| Includes |
| Extends | Add habit, Edit habit, View detail |
| Related Artifacts |
| Notes |
| Open Issues | 

### 1.3
| Title  | Description |
| ------------- | ------------- | 
| Use Case Name | View details |
| Participating Actors | Participant of habit management |
| Goal | Show details of a habit |
| Trigger | Click on one habit |
| Precondition | Habit exists |
| Postcondition | A new detail page shows up |
| Basic Flow | 1. Click on the habit
|| 2. Details of the habit show up |
| Exceptions | | 
| Qualities | Title, reason, date to start, active days schedule in a week of the habit |
| Constraints |
| Includes |
| Extends |
| Related Artifacts |
| Notes |
| Open Issues | 

### 1.4
| Title  | Description |
| ------------- | ------------- |
| Use Case Name | Edit details |
| Participating Actors | Participant of habit management |
| Goal | Details are updated |
| Trigger | Click on edit inside view details |
| Precondition | Habit exists |
| Postcondition | Info has been updated |
| Basic Flow | 1. Click on edit details
|| 2. Enter new information 
|| 3. Save changes
| Exceptions | 1. Lack of information
|| 2. Habit title is more than 20 characters |
|| 3. Habit reason is more than 30 characters |
| Qualities | Can edit title, reason, date to start, frequency |
| Constraints | Date to start are not valid(later than today) |
| Includes |
| Extends | View details |
| Related Artifacts |
| Notes |
| Open Issues | 


### 1.5
| Title  | Description |
| ------------- | ------------- |
| Use Case Name | Delete habit |
| Participating Actors | Participant of habit management |
| Goal | To delete a habit from habit list |
| Trigger | Click delete |
| Precondition | Habit exists |
| Postcondition | Habit deleted |
| Basic Flow | 1. Click delete
|| 2. Confirm |
| Exceptions |
| Qualities | Deleted habits does not show up in the habit list |
| Constraints |
| Includes |
| Extends | View details |
| Related Artifacts |
| Notes |
| Open Issues | 

### 1.6
| Title  | Description |
| ------------- | ------------- |
| Use Case Name | Check schedule |
| Participating Actors | Participant of habit management |
| Goal | To view the schedule of the habit |
| Trigger | Click check schedule |
| Precondition | Habit exists and has a date |
| Postcondition | Schedule shows up |
| Basic Flow | 1. Click check schedule
|| 2. Schedule shows up
| Exceptions | There is no habit
| Qualities |
| Constraints |
| Includes |
| Extends | View details
| Related Artifacts |
| Notes |
| Open Issues | 

### 1.7
| Title  | Description |
| ------------- | ------------- |
| Use Case Name | Check stats |
| Participating Actors | Participant of habit management |
| Goal | To visualize how closely the participant is following a habit |
| Trigger | Click on status in habit details |
| Precondition | Habit exists |
| Postcondition | Visual & Statistical status show up |
| Basic Flow | 1. Click details of a habit |
|| 2. Click status |
| Exceptions | 1. Habit not exist |
| Qualities | A graph and stats show up |
| Constraints |
| Includes |
| Extends | View details |
| Related Artifacts |
| Notes |
| Open Issues | 

