# Filter Habit History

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
Exceptions | No habit existed
Related Use Cases | UC 04.02.01 & UC 04.03.01
| Qualities |
| Constraints |
| Includes |
| Extends | 
| Related Artifacts |
| Notes |
| Open Issues | 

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
Exceptions | No habit match the type
Related Use Cases | UC 04.01.01
| Qualities |
| Constraints |
| Includes |
| Extends | 
| Related Artifacts |
| Notes |
| Open Issues | 

### UC 04.03.01

**Item** | **Description**
--- | ---
Title | Filter the habits (on a given word from the comment)
Primary Actor | User
Goal | Filter all habits with a particular word in the text of the comment.
Trigger | Select “Filter by Comment”.
Precondition | User wants to view the habit history list with a particular word.
Postcondition | Habit history list with a particular word in the comment will be displayed.
Basic Flow | 1.	Click “Filter by Comment” button. 
||2.	Enter the word 
||3.	Display all habit history with a particular word in the comment.
Exceptions | No habit has given word in the comment
Related Use Cases | UC 04.01.01
| Qualities |
| Constraints |
| Includes |
| Extends | 
| Related Artifacts |
| Notes |
| Open Issues | 