### UC 6-1
| Title  | Description |
| ------------- | ------------- | 
| Use Case Name | Add current location |
| Participating Actors | Current user |
| Goal | Add current location to a habit |
| Trigger | When adding a habit, select display current location |
| Precondition | User has function "current location" enabled in their device | 
| Postcondition | Add current location to a habit and display it |
| Basic Flow | 1. Upon creating a habit, select display current location |
| Exceptions | 1. The function "current location" is disabled in user's device
|| 2. System displays an error message |
| Qualities |
| Constraints | 
| Includes |
| Extends |
| Related Artifacts | US 06.01.01
| Notes |
| Open Issues | 

### UC 6-2
| Title  | Description |
| ------------- | ------------- | 
| Use Case Name | View map (from filtered history list) |
| Participating Actors | Current user |
| Goal | To view locations of filtered habits |
| Trigger | User selects view map (from filtered history list) |
| Precondition | User has at least one habit in history list | 
| Postcondition | Display a map of filtered habits from history list |
| Basic Flow | 1. User clicks on habit history
|| 2. Select filter habits
|| 3. Select view map
|| 4. The map is displayed |
| Exceptions | 
| Qualities |
| Constraints |
| Includes |
| Extends |
| Related Artifacts | US 06.02.01
| Notes |
| Open Issues | 

### UC 6-3
| Title  | Description |
| ------------- | ------------- | 
| Use Case Name | View map of recent events (from follows) |
| Participating Actors | Current user|
| Goal | To view the locations of recent events from follows |
| Trigger | User selects view map (from follows) |
| Precondition | User has at least one follow | 
| Postcondition | Display a map of recent events from follows |
| Basic Flow | 1. User clicks on view follows
|| 2. Select display map of recent events |
| Exceptions | 1. User does not have follow |
| Qualities |
| Constraints |
| Includes |
| Extends |
| Related Artifacts | US 06.03.01
| Notes |
| Open Issues | 

### UC 6-4
| Title  | Description |
| ------------- | ------------- | 
| Use Case Name | Highlight habit |
| Participating Actors | Current user |
| Goal | To highlight habit events from self and from follows |
| Trigger | User selects highlight nearby habit events |
| Precondition | User has function "current location" enabled in their device | 
| Postcondition | Habits within 5km from self and follows are highlighted on a map |
| Basic Flow | 1. View map 
|| 2. Select highlight nearby habit events |
| Exceptions | 1.The function "current location" is disabled in user's device 
|| 2. System displays an error message |
| Qualities |
| Constraints | Only habit events within 5km of current location is displayed |
| Includes |
| Extends |
| Related Artifacts | US 06.04.01
| Notes |
| Open Issues | 