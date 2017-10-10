# **UC Menu**

## Habits
* 01.01.01 Add new habit (title, reason, date_to_start)

*    01.02.01 plan(date)		                               //show alarm in date format

*    01.03.01 view_details

*    01.04.01 edit_detail

*    01.05.01 delete_habbit

*    01.06.01 len(habit_title) <= 20 && len(habit_reason) <= 30

*    01.07.01	check_schedule                                //check_today_plan

*    01.08.01 check_habit_type 		                      //visual & statistical status → what’s left		

## Habit Events
*    02.01.01 Add a history list holds all old habits

*    02.02.01 The user can add comment to habit events

*    02.03.01 The user can add photos to habit events

*    02.04.01 The user able to view the detail of habit events

*    02.05.01 The user able to edit the detail of habit events associated with individual user

*    02.06.01 The user able to delete the habit event associated with individual user

*    02.07.01 Limit the photos of habit events to 65536 bytes

## Profile
*    03.01.01 Sign up.

*    03.02.01 Sign in.

## Filter Habit History
*    04.01.01 A list of habit history can be sorted in reverse chronological order (most recent coming first).

*    04.02.01 Filter a user’s habit history list to show only a particular type of habit given.

*    04.03.01 Filter a user’s habit history list to show only habit events whose comment text contains a given word.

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

-------------------------------- 
### UC 03.01.01

**Item** | **Description**
--- | ---
Title | Sign up
Primary Actor | User
Goal | Form a new account for user
Trigger | Click “sign up” button
Precondition | new user or exist user wants a new account
Postcondition | A new account with unique username for the user is created
Basic Flow | 1.	User clicks the “create account” button on main page 2.	User enters a unique account name 3.	User clicks “sign up” button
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
Basic Flow | 1.	Sign in page displayed 2.	User enters the username 3.	All habits of the user are displayed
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
Trigger | After user log in successfully
Precondition | User has an associated account with number of habits
Postcondition | All habit history list will be displayed chronological order.
Basic Flow | 1.	User log in successfully. 2.	The list of all habit history sorted by date and time, in reverse chronological order (most recent coming first) and displayed on the screen.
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
Basic Flow | 1.	Click “Filter” button. 2.	Choose a type keyword. 3.	The habits of the type are displayed.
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
Basic Flow | 1.	Click “Filter by Comment” button. 2.	Enter the word 3.	Display all habit history with a particular word in the comment.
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


### UC 05.03.01
| Title  | Description |
| ------------- | ------------- |
| Use Case Name | View habit list |
| Participating Actors | Follow_Share |
| Goal | Follow _Share shows the following users’ habit statuses (all/  partial / most recent) |
| Tigger | Follow_Share chooses the search option |
| Precondition | Follow_Share knows the current user’s following habits |
| Postcondition | On Success, Followe_Share shows the following users’ habit statuses (all/  partial / most recent) |
| Basic Flow |1.System prompts Follow_User to do the next action
||2.Follow_Share chooses: view
||3.System shows the habit list,ordering by participant identifier then habit title. |
| Exceptions | 1.If there is no following habit
||2.System displays an error
||3.System returns to step 1 |