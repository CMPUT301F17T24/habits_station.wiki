# Habits

### US 01.01.01
| Title  | Description |
| ------------- | ------------- | 
| Use Case Name| Add new habit|
| Participating Actors | People who want to manage habits |
| Goal| Add a new habit|
| Trigger | Click add |
| Precondition | User know what habit is and habit’s detail| 
| Postcondition | Append a habit into list and show up on screen |
| Basic Flow | 1.user enter habit name 
|| 2.enter why add the habit
|| 3.when to start
|| 4.how often to do it|
| Exceptions | 
| Qualities |
| Constraints |1.len(habit_title) <= 20 && len(habit_reason) <= 30 |
| Includes |
| Extends |
| Related Artifacts |
| Notes |
| Open Issues | 

### US 01.02.01 
| Title  | Description |
| ------------- | ------------- | 
| Use Case Name | Show schedule |
| Participating Actors | People who want to manage habits|
| Goal |Show what day in a week user should do habit|
| Trigger |user click detail of a habit|
| Precondition | User already set a date |
| Postcondition | Show up on schedule |
| Basic Flow |1. set up in add a habit or edit habit
|| 2.show up on schedule|
| Exceptions | |
| Qualities |
| Constraints |
| Includes |
| Extends | add habit, edit habit, view detail|
| Related Artifacts |
| Notes |
| Open Issues | 

### US 01.03.01
| Title  | Description |
| ------------- | ------------- | 
| Use Case Name | View details  
| Participating Actors | People who want to manage habits |
| Goal | Show details of a habit |
| Trigger | Click one habit |
| Precondition | Habit exists |
| Postcondition | A new detail page shows up |
| Basic Flow | 1 click
|| 2 show up |
| Exceptions | | 
| Qualities |tiltle, reason, date to start, how often a week are needed |
| Constraints |
| Includes |
| Extends |
| Related Artifacts |
| Notes |
| Open Issues | 

### US 01.04.01
| Title  | Description |
| ------------- | ------------- |
| Use Case Name | Edit detail |
| Participating Actors | People who want to manage habits |
| Goal | Details are updated |
| Trigger | User clicks edit |
| Precondition | Habit exists |
| Postcondition | Info has been updated |
| Basic Flow | 1. Click
|| 2. Enter information |
| Exceptions | 1 lack of information
|| 2..len(habit_title) <= 20 && len(habit_reason) <= 30 |
| Qualities | can edit title, reason, date to start, frequency |
| Constraints | date to start are not valid(later than today) |
| Includes |
| Extends | view detail |
| Related Artifacts |
| Notes |
| Open Issues | 


### US 01.05.01
| Title  | Description |
| ------------- | ------------- |
| Use Case Name | Delete habit
| Participating Actors | People who want to manage habits
| Goal | One habit has been deleted
| Trigger | User click delete
| Precondition | Habit exists
| Postcondition | Habit Gone
| Basic Flow | 1.User click delete
|| 2.User confirm|
| Exceptions |
| Qualities |this habit wont show on habit list after deleted it
| Constraints |
| Includes |
| Extends |
| Related Artifacts |
| Notes |
| Open Issues | 

### US 01.07.01
| Title  | Description |
| ------------- | ------------- |
| Use Case Name | Check schedule
| Participating Actors | People who want to manage habits
| Goal | Check schedule 
| Trigger | Click check schedule
| Precondition | Already has habits and date
| Postcondition | Schedule shows up
| Basic Flow | 1.Click schedule
|| 2. Schedule shows up
| Exceptions |There is no habit
| Qualities |
| Constraints |
| Includes |
| Extends |view details
| Related Artifacts |
| Notes |
| Open Issues | 

### US 01.08.01
| Title  | Description |
| ------------- | ------------- |
| Use Case Name | Check stats
| Participating Actors | People who want to manage habits
| Goal | Check what kind of habit 
| Trigger | Click status of a habit in detail
| Precondition | Habit exists
| Postcondition | visual & statistical status show up
| Basic Flow | 1 click detail of a habit
||2. Click status
| Exceptions | habit not exist
| Qualities | one graph and stats show up
| Constraints |
| Includes |
| Extends | view details
| Related Artifacts |
| Notes |
| Open Issues | 

