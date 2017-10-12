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