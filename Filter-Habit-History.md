### UC 4-1

| **Item** | **Description** |
| --- | --- |
| Use Case Name | View habit history |
| Participating Actors | Current user |
| Goal | View all habit history list in reversed chronological order |
| Trigger | After user login successfully |
| Precondition | User has an associated account with habits |
| Postcondition | On Success, habit history list will be displayed in reversed chronological order |
| Basic Flow | 1. User login successfully
|| 2. The list of all habit history sorted by date and time, in reverse chronological order (most recent coming first) and displayed on the screen. |
| Exceptions | 1. No habit exists 
|| 2. Display an error message |
| Related Use Cases | UC 4-2 Filtered habit history (particular type)
|| UC 4-3 Filtered habit history (keyword) |
| Qualities |
| Constraints |
| Includes |
| Extends | 
| Related Artifacts | US 04.01.01
| Notes |
| Open Issues | 

### UC 4-2

| **Item** | **Description** |
| --- | --- |
| Use Case Name | Filtered habit history (particular type) |
| Participating Actor | Current user |
| Goal | Filter the habits with a type | 
| Trigger | Select a habit type keyword |
| Precondition | User wants to view the habit history of a specific type |
| Postcondition | On Success, habits of that type are displayed |
| Basic Flow | 1. Click “Filter”
|| 2. Choose a type keyword 
|| 3. The habits of the type are displayed |
| Exceptions | 1. No habit in habit history 
|| 2. No habit match the type
|| 3. Display the corresponding error message |
| Related Use Cases | UC 4-1 View habit history |
| Qualities |
| Constraints |
| Includes |
| Extends | 
| Related Artifacts | US 04.02.01
| Notes |
| Open Issues | 

### UC 4-3

| **Item** | **Description** |
| --- | --- |
| Use Case Name | Filtered habit history (keyword) |
| Participating Actor | Current user |
| Goal | Filter all habits with a keyword in comments |
| Trigger | Select “Filter by Comment” |
| Precondition | User wants to view the habit history list by keyword |
| Postcondition | Habit history list with a keyword in the comment is displayed |
| Basic Flow | 1. Click “Filter by Comment”
|| 2. Enter a keyword
|| 3. Display all habit history with the keyword in the comment |
| Exceptions | 1. No habit in habit history
|| 2. No habit has given keyword in the comment 
|| 3. Display the corresponding error message |
| Related Use Cases | UC 4-1 View habit history |
| Qualities |
| Constraints |
| Includes |
| Extends | 
| Related Artifacts | US 04.03.01
| Notes |
| Open Issues | 