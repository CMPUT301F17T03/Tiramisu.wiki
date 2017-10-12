use case 1:

| Use Case Name     | Habits_add |
| ------------- | ------------- |
| Participating Actors| participant that would like to add a new habit |
| Goal | User success add habit  |
| Trigger |participant choose add habit option |
| Precondition |user knows brief title, reason, and date to start of the habit |
| Postcondition | On success, a new habit will be added |
Basic Flow:
|  1| System will prompts participant to input habit name, reason, and date to start|
|  2| System remind participant that input date should be yyyy-mm-dd format|
|  3| participant submits name, reason, and date to start  |
|  4| System save the data and add a new habit to the database  |
|  5| System goes back to the habit view figure  |
Exceptions:
| 2.1| if user input nothing| 
| 2.1.1| show a notice that input can't be null| 
| 2.1.2| go back and ask user to input again | 
| 2.2| if user input a date not in yyyy-mm-dd format| 
| 2.2.1| show a notice that input date should be yyyy-mm-dd format| 
| 2.2.2| go back and ask user to input again|
| 2.3| if user input a habit name over 20 characters or reason over 30 characters |
| 2.3.1| show a notice that the input name/reason is too long|
| 2.3.2| go back and ask user to input again|

use case 2:

| Use Case Name     | Habits_view |
| ------------- | ------------- |
| Participating Actors| participants that would like to view habits |
| Goal | User success view habits  |
| Trigger | participant choose view habit option |
| Precondition | There are some habits already saved  |
| Postcondition | On success, a new habit will be added |







| | |



