# **UC Menu**

## Habits
* 01.01.01 Add new habit

*    01.02.01 Show alarm		                              

*    01.03.01 view details

*    01.04.01  Edit detail 

*    01.05.01  Delete habit

*    01.06.01 len(habit_title) <= 20 && len(habit_reason) <= 30

*    01.07.01	Check schedule                             

*    01.08.01 Check habit type 	                      		

## Habit Events
*    02.01.01 Add history list 

*    02.02.01 Add comment

*    02.03.01 Add photo

*    02.04.01 View detail

*    02.05.01 Edit detail

*    02.06.01 Delete habit event 

*    02.07.01 Limit photo

## Profile
*    03.01.01 Sign up.

*    03.02.01 Sign in.

## Filter Habit History
*    04.01.01 Sort the list of habit history in reverse chronological order (most recent coming first).

*    04.02.01 Filter habit history (given a particular type).

*    04.03.01 Filter habit history (given a word from comment text).

## Habit Following and Sharing
*    05.01.01  Follow other’s habits  

*    05.02.01  Follow the user’s habits

*    05.03.01 View habit list

## Geolocation and Maps
*    06.01.01 add_current_location(optional)

*    06.02.01 view_map(from filtered habit history)

*    06.03.01 view_map_recentEvents(from follows)

*    06.04.01 highlight_habit(from mine or follows within 5km)

## Offline Behavior
*    07.01.01	add, edit, or delete a habit event while offline, and have any of these changes synchronized once I get connectivity.


## "Wow" Factor
---------------------------------------------------- 

# UC Menu Details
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



-------------------------------- 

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
| Qualities |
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
| Qualities |
| Constraints |
| Includes |
| Extends |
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
| Qualities |
| Constraints |
| Includes |
| Extends |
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
| Qualities |
| Constraints |
| Includes |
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
| Qualities |
| Constraints |
| Includes |
| Extends |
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
| Qualities |
| Constraints |
| Includes |
| Extends |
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
| Qualities |
| Constraints |
| Includes |
| Extends |
| Related Artifacts |
| Notes |
| Open Issues | 



-------------------------------- 
### UC 03.01.01

**Item** | **Description**
--- | ---
Title | Sign up
Primary Actor | User
Goal | Form a new account for user
Trigger | Click “sign up” button
Precondition | New user or exist user wants a new account
Postcondition | A new account with unique username for the user is created
Basic Flow | 1.	User clicks the “create account” button on main page 
||2.	User enters a unique account name 
||3.	User clicks “sign up” button
Exceptions | •	Duplicate account name
Related Use Cases
Related User Stories
Test Cases

### UC 03.02.01

**Item** | **Description**
--- | ---
Title | Sign in
Primary Actor | User
Goal | Sign in a user’s account
Trigger | Click the “sign in” button
Precondition | User has an associated account
Postcondition | Main page of all the corresponding habits displayed
Basic Flow | 1.	Sign in page displayed 
||2.	User enters the username 
||3.	All habits of the user are displayed
Exceptions | •	Can’t find the username
Related Use Cases
Related User Stories
Test Cases
-------------------------------- 
### UC 04.01.01

**Item** | **Description**
--- | ---
Title | Sort habits in reverse chronological order
Primary Actor | User
Goal | View all habit history list in chronological order.
Trigger | After user login successfully
Precondition | User has an associated account with number of habits
Postcondition | All habit history list will be displayed chronological order.
Basic Flow | 1.	User login successfully. 
||2.	The list of all habit history sorted by date and time, in reverse chronological order (most recent coming first) and displayed on the screen.
Exceptions
Related Use Cases | UC 04.02.01 & UC 04.03.01
Related User Stories
Test Cases

### UC 04.02.01

**Item** | **Description**
--- | ---
Title | Filter the habits (on a particular type)
Primary Actor | User
Goal | Filter the habits with a type 
Trigger | Select a type keyword
Precondition | User wants to view the habit history under a specific type.
Postcondition | Habits under that type are displayed.
Basic Flow | 1.	Click “Filter” button. 
||2.	Choose a type keyword. 
||3.	The habits of the type are displayed.
Exceptions
Related Use Cases | UC 04.01.01
Related User Stories
Test Cases

### UC 04.03.01

**Item** | **Description**
--- | ---
Title | Filter the habits (on a given word from the comment)
Primary Actor | User
Goal | Filter all habits with a particular word in the text of comment.
Trigger | Select “Filter by Comment”.
Precondition | User wants to view the habit history list with a particular word.
Postcondition | Habit history list with a particular word in the comment will be displayed.
Basic Flow | 1.	Click “Filter by Comment” button. 
||2.	Enter the word 
||3.	Display all habit history with a particular word in the comment.
Exceptions
Related Use Cases | UC 04.01.01
Related User Stories
Test Cases
-------------------------------- 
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
| Qualities |
| Constraints |
| Includes |
| extends |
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
| Qualities |
| Constraints |
| Includes |
| extends |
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
| Qualities |
| Constraints |
| Includes |
| Extends |
| Related Artifacts |
| Notes |
| Open Issues | 

## Geolocation and Maps
### US 06.01.01
| Title  | Description |
| ------------- | ------------- | 
| Use Case Name | Add current location |
| Participating Actors | People who wants manage habits |
| Goal | Add current location to a habit |
| Trigger | When adding a habit, select display current location |
| Precondition | User has function "current location" enabled in their device | 
| Postcondition | Append current location to a habit and display it |
| Basic Flow | 1.Upon creating a habit, select display current location |
| Exceptions | 1.The function "current location" is disabled in user's device
|| 2.Add habit is failed (see add new habit) |
| Qualities |
| Constraints |
| Includes |
| Extends |
| Related Artifacts |
| Notes |
| Open Issues | 

### US 06.02.01
| Title  | Description |
| ------------- | ------------- | 
| Use Case Name | View map (from filtered history) |
| Participating Actors | People who wants manage habits |
| Goal | To view locations of filtered habits |
| Trigger | User selects view map (from filtered history) |
| Precondition | User has at least one filtered habit in history | 
| Postcondition | Display map from filtered history |
| Basic Flow | 1.User clicks on view filtered history 
|| 2.Select display map |
| Exceptions | 
| Qualities |
| Constraints |
| Includes |
| Extends |
| Related Artifacts |
| Notes |
| Open Issues | 

### US 06.03.01
| Title  | Description |
| ------------- | ------------- | 
| Use Case Name | View map of recent events (from follows) |
| Participating Actors | People who wants manage habits |
| Goal | To view the locations of recent events from follows |
| Trigger | User selects view map (from follows) |
| Precondition | User has at least one follow | 
| Postcondition | Display a map of recent events from follows |
| Basic Flow | 1.User clicks on view follows
|| 2.Select display map of recent events |
| Exceptions |
| Qualities |
| Constraints |
| Includes |
| Extends |
| Related Artifacts |
| Notes |
| Open Issues | 

### US 06.04.01
| Title  | Description |
| ------------- | ------------- | 
| Use Case Name | Highlight habit |
| Participating Actors | People who wants manage habits |
| Goal | To highlight habits from self and from follows within 5km |
| Trigger | User selects highlight nearby habits |
| Precondition | User has function "current location" enabled in their device | 
| Postcondition | Habits within 5km from self and follows are highlighted on a map |
| Basic Flow | 1.View map 
|| 2.Select highlight nearby habits |
| Exceptions | 1.The function "current location" is disabled in user's device |
| Qualities |
| Constraints |
| Includes |
| Extends |
| Related Artifacts |
| Notes |
| Open Issues | 