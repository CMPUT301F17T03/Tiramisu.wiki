use case 1:

| Use Case Name     | Habits_add |
| ------------- | ------------- |
| Participating Actors| App user that would like to add a new habit |
| Goal | User success add habit  |
|Trigger |user choose which days of a week that this habit occur |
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
|------------- |------------- |
| | |
| | |







| | |



