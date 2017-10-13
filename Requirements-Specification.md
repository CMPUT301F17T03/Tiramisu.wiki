# Use cases: 

|US number|Use Case|User Stories Satisfies|
|-------------| ------------- | ------------- |
|US 01.01.01 |[Habits_add ](#us-010101)|US 01.01.01, US 01.06.01 |
|US 01.01.02 |[week_select](#us-010102) |US 01.02.01 |
|US 01.02.01 |[Habits_list  ](#us-010201) |US 01.03.01 |
|US 01.02.02 |[Habits_view  ](#us-010202) |US 01.03.01 |
|US 01.02.03 |[Habits_edit  ](#us-010203) |US 01.04.01, US 01.06.01 |
|US 01.02.04 |[Habits_delete  ](#us-010204) |US 01.05.01 |
|US 01.02.05 |[list_event  ](#us-010205) |US 02.04.01 |
|US 01.02.06 |[view_event  ](#us-010206) |US 02.04.01 |
|US 02.01.01 |[Need_to_do  ](#us-020101) |US 01.07.01 |
|US 02.02.01 |[habit_stat  ](#us-020201) |US 01.08.01 |
|US 02.03.01 |[add_event  ](#us-020301) |US 02.01.01,US 02.02.01 |
|US 02.04.01 |[Event_Image ](#us-020401) |US 02.03.01,US 02.07.01 |
|US 02.05.01 |[Event_edit  ](#us-020501) |US 02.05.01 |
|US 02.06.01 |[Event_delete  ](#us-020601) |US 02.06.01 |
|US 03.01.01 |[Habits_login  ](#us-030101) |US 03.01.01 |
|US 03.02.01 |[Habits_signup ](#us-030201) |US 03.01.01 |
|US 04.01.01 |[Habit_history  ](#us-040101) |US 04.01.01,US 04.01.02，US 04.01.03 |
|US 05.01.01 |[Attach_location_to_Habit_Event  ](#us-050101) |US 06.01.01 |
|US 05.02.01 |[View_Map_of_Habit_Event  ](#us-050201) |US 06.02.01 |
|US 05.03.01 |[View_Map_of_Habits_from_Friends ](#us-050301) |US 06.03.01 |
|US 05.04.01 |[Highlight_locations  ](#us-050401) |US 06.04.01 |
|US 06.01.01 |[Follow_request ](#us-060101) |US 05.02.01 |
|US 06.02.01 |[Follow_grant  ](#us-060201) |US 05.02.01 |
|US 06.03.01 |[View_Followed_stat  ](#us-060301) |US 05.03.01 |
|US 07.01.01 |[AddDeleteEditWhileOffline   ](#us-070101) |US 07.01.01 |
|US 08.01.01 |[UniqueIdentity   ](#us-080101) | |

###whether filter type and comment can be made in one button

# US 01.01.01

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
|  5| System goes to week select  |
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
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes||
|Open Issues||
|Test Source||

# US 01.01.02

| Use Case Name     | week_select|
| ------------- | ------------- |
| Participating Actors| participant that would like to select a date of week to do this habit |
| Goal | User success add week to habit  |
| Trigger |participant click finish add |
| Precondition |user finished input information of add |
| Postcondition | On success, a new habit will be added |
Basic Flow:
| 1| User click finish add|
| 2| User is prompt to select which days of a week this habit should happen|
| 3| User click Done|
| 4| User's plan is saved|
Exception:
| | |
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes||
|Open Issues||
|Test Source||

# US 01.02.01

| Use Case Name     | Habits_list |
| ------------- | ------------- |
| Participating Actors| participants that would like to list all habits |
| Goal | User success list habits  |
| Trigger | participant choose view habit option |
| Precondition | There are some habits already saved  |
| Postcondition | On success a list view will be shown that contain all the lists |
Basic Flow:
| 1| User click view habits|
| 2| System makes a list view that shows all the list|
Exceptions:
| 2.1| If there is no habit saved |
| 2.1.1| show a notice that no habit is saved|
| 2.1.2| go back and ask user to add******************|
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes||
|Open Issues||
|Test Source||

# US 01.02.02

| Use Case Name     | Habits_view |
| ------------- | ------------- |
| Participating Actors| participants that would like to view a habit |
| Goal | User success view a habit  |
| Trigger | participant user select a habit from the habit list |
| Precondition | All the habits are listed  |
| Postcondition | On success all the information about this habit will be shown  |
Basic Flow:
| 1| User select a habit from the habit list|
| 2| System shows the information of the selected list|
| 3| System makes two buttons "edit" and "delete" |
Exceptions:
| |  |
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes||
|Open Issues||
|Test Source||

# US 01.02.03


| Use Case Name     | Habits_edit |
| ------------- | ------------- |
| Participating Actors| participants that would like to edit a habit |
| Goal | User success edit a habit  |
| Trigger | Participant click edit button |
| Precondition | User is now viewing the information of a habit|
| Postcondition | On success the habit is changed by user  |
Basic Flow:
| 1| User click edit button while viewing the information of a habit|
| 2| list all the elements can be edit, habit title, reason, and date to start|
| 3| make a button named save, beside the elements to be edit |
| 4| prompt user to edit them|
| 5| User save the change by press "save" button|
| 6| Save user input and go back to Habits_view| 
Exceptions:
| 5.1| if user input nothing| 
| 5.1.1| show a notice that input can't be null| 
| 5.1.2| go back and ask user to input again | 
| 5.2| if user input a date not in yyyy-mm-dd format| 
| 5.2.1| show a notice that input date should be yyyy-mm-dd format| 
| 5.2.2| go back and ask user to input again|
| 5.3| if user input a habit name over 20 characters or reason over 30 characters |
| 5.3.1| show a notice that the input name/reason is too long|
| 5.3.2| go back and ask user to input again|
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes||
|Open Issues||
|Test Source||

# US 01.02.04


| Use Case Name     | Habits_delete |
| ------------- | ------------- |
| Participating Actors| participants that would like to delete a habit |
| Goal | User success delete a habit  |
| Trigger | Participant click delete button |
| Precondition | User is now viewing the information of a habit|
| Postcondition | On success this habit is deleted by user  |
Basic Flow:
| 1| Participant click delete button|
| 2| ask whether user confirm to delete|
| 3| delete all the information of this habit|
| 4| go back to habits list |
Exceptions:
| | |
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes||
|Open Issues||
|Test Source||

# US 01.02.05

| Use Case Name     | list_event |
| ------------- | ------------- |
| Participating Actors| participants that would like to view the event of a habit |
| Goal | User success view the list of all the events under this habit  |
| Trigger | Participant click "View Event"|
| Precondition | user is on habit view page|
| Postcondition | On success user success view the list of all the events under this habit|
Basic Flow:
| 1| Participant click "View Event"|
| 2| System make a list view of all the events under this habit|
Exception:
| 2.1| If there is no event under this habit|
| 2.1.1| show a notice that no event is saved|
| 2.1.2| go back |
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes||
|Open Issues||
|Test Source||


# US 01.02.06

| Use Case Name     | view_event |
| ------------- | ------------- |
| Participating Actors| participants that would like to view the event of a habit |
| Goal | User success view the events under this habit  |
| Trigger | Participant click a event from the list|
| Precondition | user knows which event he would like to view|
| Postcondition | On success user success view the information of the event|
Basic Flow:
| 1| user click a event from the list|
| 2| System shows the information under this event|
| 3| System shows the photo under this event|
Exception:
| | |
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes||
|Open Issues||
|Test Source||

# US 02.01.01

| Use Case Name     | Need_to_do |
| ------------- | ------------- |
| Participating Actors| participants that would like to see what is need to do today |
| Goal | User success view what is need to do today  |
| Trigger | Participant click today button or open the app|
| Precondition | ################################|
| Postcondition | On success system shows habit need to do today  |
Basic Flow:
| 1| user click today or open the app|
| 2| System pass in today's date to find which habit date match today|
| 3| System shows what is need to do today|
Exception:
| 2.1| If there is nothing found on today|
| 2.1.1| Tell user there is no plan today|
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes||
|Open Issues||
|Test Source||

# US 02.02.01

| Use Case Name     | habit_stat |
| ------------- | ------------- |
| Participating Actors| participants that would like to see how closely he fit the plan |
| Goal | User success view how closely he fit the plan  |
| Trigger | Participant click statistic|
| Precondition | user is on the habit type page|
| Postcondition | On success system shows a plot and calculate the percentage of this type's habit is followed  |
Basic Flow:
| 1| user click statistic|
| 2| System makes a bar chart that shows planned habits and followed habits|
| 3| System calculate and show the percentage of habits followed on this type|
Exception:
| | |
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes||
|Open Issues||
|Test Source||

# US 02.03.01

| Use Case Name     | add_event |
| ------------- | ------------- |
| Participating Actors| participants that would like to add the event following his plan |
| Goal | User success add a event  |
| Trigger | Participant click event|
| Precondition | user is on main page|
| Postcondition | On success user success add the event |
Basic Flow:
| 1| user click event|
| 2| System checks today what is on the plan|
| 3| System makes a list view of habits that should be happened today|
| 4| System prompt user to click one of the listed habits to add a event |
| 5| User can make a comment on the event|
| 6| User can add a photo to the event by click "ADD PHOTO"|
| 7| User can click "complete this event" to finish add event|
Exception:
| 2.1| If there is no plan on today|
| 2.1.1| Tell user there is no plan today|
| 5.1| if user input the comment with over 20 characters |
| 5.1.1| show a notice that the comment is too long|
| 5.1.2| go back and ask user to input again|
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes||
|Open Issues||
|Test Source||

# US 02.04.01

| Use Case Name     | Event_Image |
| ------------- | ------------- |
| Participating Actors| participants that would like to add a photo to the event |
| Goal | User success add a photo to the event  |
| Trigger | Participant click "ADD PHOTO"|
| Precondition | user is on event_edit or event_add page|
| Postcondition | On success user success add the photo to the event|
Basic Flow:
| 1| user click "ADD PHOTO"|
| 2| user is prompt to select a photo|
| 3| user is prompt to confirm his select|
| 4| the photo is saved to data base under this event|
| 5| Show a message to tell that the photo is successfully added|
exception:
| 3.1| if the image is over 65536 bytes|
| 3.1.1| show a notice that the photo is not in fitting size|
| 3.1.2| go back and ask user to select photo again|
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes||
|Open Issues||
|Test Source||

# US 02.05.01

| Use Case Name     | Event_edit |
| ------------- | ------------- |
| Participating Actors| participants that would like to edit the details of an event|
| Goal | User success edit the event  |
| Trigger | Participant click "edit"|
| Precondition | user is on event_view page|
| Postcondition | On success the event is edit by user|
Basic Flow:
| 1| User click "edit" |
| 2| User can edit the comment of the event|
| 3| User can edit the photo of the event|
| 4| User can click "complete this event" to finish edit event|
Exception:
| 2.1| if user input the comment with over 20 characters |
| 2.1.1| show a notice that the comment is too long|
| 2.1.2| go back and ask user to input again|
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes||
|Open Issues||
|Test Source||

# US 02.06.01

| Use Case Name     | Event_delete |
| ------------- | ------------- |
| Participating Actors| participants that would like to delete an event|
| Goal | User success delete the event  |
| Trigger | Participant click "delete"|
| Precondition | user is on event_view page|
| Postcondition | On success the event is deleted by user|
Basic Flow:
| 1| User click "delete"|
| 2| Ask user whether he confirm to delete the event|
| 3| System delete the event|
| 4| Go back to main page|
| 5| Show a information, delete success|
Exception:
| | |
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes||
|Open Issues||
|Test Source||

# US 03.01.01

| Use Case Name     | Habits_login |
| ------------- | ------------- |
| Participating Actors| participants that would like to login this app|
| Goal | User success login this app |
| Trigger | Participant open this app|
| Precondition | user is on the welcome page|
| Postcondition | On success can get into the app and use all its functions|
Basic Flow:
| 1| User open app|
| 2| User is prompt to enter username and password|
| 3| User is prompt to click login to login |
| 4| User login successfully, get to main page|
Exception:
| 2.1| user input a wrong password to the username or the username is not exist|
| 2.1.1| tell the user that the password is wrong or this is not a valid user|
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes||
|Open Issues||
|Test Source||

# US 03.02.01

| Use Case Name     | Habits_signup |
| ------------- | ------------- |
| Participating Actors| participants that would like to sign up this app|
| Goal | User success login or sign up to this app |
| Trigger | Participant open this app|
| Precondition | user is on the welcome page|
| Postcondition | On success can get into the app and use all its functions|
Basic Flow:
| 1| User open app|
| 2| User click sing up|
| 3| User is prompt to enter the username|
| 4| User is prompt to enter the password and confirm the password|
| 5| User is prompt to click sign up now|
| 6| System is assigned a unique id to this username |
| 7| System goes to main page|
Exception:
| | |
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes||
|Open Issues||
|Test Source||

# US 04.01.01

| Use Case Name     | Habit_history |
| ------------- | ------------- |
| Participating Actors| participants that would like to view the habit history|
| Goal | User success view the list and the information of a history habit event|
| Trigger | Participant click "HABIT EVENT HISTORY"|
| Precondition | user is on the main page|
| Postcondition | On success can view the information of a history habit event|
Basic Flow:
| 1| User click "HABIT EVENT HISTORY"|
| 2| User enter the type that he would like to view|
| 3| User is prompt to click Type to filter|
| 4| User enter the comment that he would like to view|
| 5| User is prompt to click Type to filter|
| 6| System show the list of history event |
| 7| User is prompt to click the event that would like to view|
| 8| System show the information of the selected event|
Exception:
| | |
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes||
|Open Issues||
|Test Source||

# US 05.01.01

| Use Case Name     | Attach_location_to_Habit_Event |
| ------------- | ------------- |
| Participating Actors| participant that would like to attach the current location to a habit event |
| Goal | User success attach current location  |
| Trigger |participant choose the attach current location option |
| Precondition |user knows they want to attach the current location|
| Postcondition | On success, the user attaches to the current location to a habit event|
Basic Flow:
|  1| System will ask participant to choose if they want to attach to current location|
|  2| participant check the little box of on the screen to attach the current location |
|  3| System record the location information and data of the habit event  |
|  4| participant click complete this event button to complete the choice  |
|  5| System goes back to the habit view figure  |
Exceptions:
| 1.1| if user does not choose to attach to the current location| 
| 1.1.1| go back to the habit view figure without saving location data| 
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes||
|Open Issues||
|Test Source||

# US 05.02.01

| Use Case Name     | View_Map_of_Habit_Event |
| ------------- | ------------- |
| Participating Actors| participant that would like to view a map of habit events |
| Goal | User success view a map of habit events  |
| Trigger |participant choose to view the map of habits  |
| Precondition |user knows they want to view the map of habit event|
| Postcondition | On success, the user can see a map of habit events|
Basic Flow:
|  1| participant choose the button to view the map|
|  2| system displays a map with a list of habit history the participant had filtered|
Exceptions:
| |                                                   | 
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes||
|Open Issues||
|Test Source||

# US 05.03.01

| Use Case Name     | View_Map_of_Habits_from_Friends|
| ------------- | ------------- |
| Participating Actors| participant that would like to view maps of recent habit events from his following friends |
| Goal | User success view the maps of recent habit events from his following friends  |
| Trigger |participant choose the followed option from the map screen |
| Precondition |users knows they want to view their friends' maps|
| Postcondition | On success, the user views the maps of recent habit events from his following friends|
Basic Flow:
|  1| participant goes into the map page|
|  2| System provides the option for participant to choose the friends' maps by listing a followed button|
|  3| participant choose the followed button  |
|  4| system displays the list of users friends |
|  5| participant choose one of the friends from the list |
|  6| System displays the maps of the user's friends  |
Exceptions:
| |                                                        | 
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes||
|Open Issues||
|Test Source||

# US 05.04.01

| Use Case Name     | Highlight_locations |
| ------------- | ------------- |
| Participating Actors| participant that would like to highlight habit events |
| Goal | User success highlight habit events of them or by participants they were following that are within 5 km of their current location|
| Trigger |participant choose the highlight option|
| Precondition |user knows they want to highlight habit events of them or by participants they were following that are within 5 km of their current location|
| Postcondition | On success, the user highlight habit events of them or by participants they were following that are within 5 km of their current location|
Basic Flow:
|  1| participant enter the map and choose highlight option|
|  2| System will display the list of users within 5 km of the participant's current location, including the participant himself with a start behind his name|
|  3| System will ask participant to choose if they want to highlight the location on the map of the user or their friends|
|  4| participant choose one of the users from the list|
|  5| System will display a highlight sign on the of the event that the participant just chose |
Exceptions:
| |                                                     | 
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes||
|Open Issues||
|Test Source||

# US 06.01.01

| Use Case Name | Follow_request |
| ------------- | ---------------|
|Participating Actors | App users|
|Goal | Get permission from the other users to follow his habits statuses |
|Trigger | Actor views the list of habits |
|Precondition | Actor finds at least one habit that is interested |
|Postcondition | The request sends successfully |
Basic Flow:
|  1| Actor clicks in habit list |
|  2| Actor views the list until he finds one he wanna to follow |
|  3| Actor requests for following |
Exception 1:
| 2.1| Actor does not find any interested habit to follow |
| 2.1.1| Actor returns to last page/activity |
Exception 2:
| 3.1| Request fails to send |
| 3.1.1| Message pops out to notify actor the problem |
| 3.1.2| Request is cached |
| 3.1.3| The request is sent again while the network is available |
| 3.1.4| The user is being requested can see the request now |
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts| US 06.03.01 |
|Notes||
|Open Issues||
|Test Source||

# US 06.02.01

| Use Case Name     | Follow_grant |
| ------------- | ------------- |
| Participating Actors| App users |
| Goal |  Grant another participant permission to follow the statuses of all my habits|
| Trigger | Actor clicks in Request list  |
| Precondition | Actor gets at least one request from the other participants|
| Postcondition | Approved is sent successfully |
Basic Flow:
|  1| Actor clicks in requests list |
|  2| Actor gets requests from other participants |
|  3| Actor has choices either to accept or to reject |
|  4| Actor confirms his choice |
|  5| The request is not shown on the list anymore |
|  6| Actor can go with another request or goes back to last page/activity | 
Exception 1:
| 4.1| Confirmation fails to send |
| 4.1.1| Message pops out to notify actor the problem |
| 4.1.2| Confirmation is cached |
| 4.1.3| Confirmation is sent again while the network is available |
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes||
|Open Issues||
|Test Source||

# US 06.03.01

| Use Case Name     | View_Followed_stat|
| ------------- | ------------- |
| Participating Actors| App users |
| Goal |  Check all the habit statuses that actor is following|
| Trigger | Actor clicks in following_habit list  |
| Precondition | Actor is granted to follow at least one habit from the other participants|
| Postcondition | Status of habits from other participants are shown properly |
Basic Flow:
|  1| Actor clicks in following_habit list |
|  2| App displays the habit list in ordered by participant identifier |
|  3| Actor can choose anyone to see the status of the selected habit |
Exception:
| |
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts|US 01.02.02|
| | US 08.01.01 |
|Notes||
|Open Issues||
|Test Source||

# US 07.01.01

| Use Case Name     | AddDeleteEditWhileOffline  |
| ------------- | ------------- |
| Participating Actors| App users |
| Goal | Synchronization while get connecting|
| Trigger | Actor selects Add/Edit/Delete option  |
| Precondition | Actor has signed in before offline|
|  |Actor has at least one habit event in the list|
| Postcondition |Actor has added/edited/deleted as he wants |
Basic Flow:
|  1| Actor is able to access the app while offline |
|  2| Actor chooses activity he wanna do |
|  3| Changing during offline is stored in cache |
|  4| Synchronization will be done automatically |
Exception 1:
| 2.1| Actor has no habit events |
| 2.1.1| A warning that no habit events exist is displayed to the user |
| 2.1.2| Actor returns to the previous page |
Exception 2:
| 2.2| Actor is not able to load the list of habits|
| 2.2.1| A warning that no habit events exist is displayed to the user |
| 2.2.2| Actor returns to the previous page |
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes||
|Open Issues||
|Test Source||

# US 08.01.01
| Use Case Name     | UniqueIdentity  |
| ------------- | ------------- |
| Participating Actors| New App users |
| Goal | System assigns a unique id to new user automatically |
| Trigger | New user clicks the signup to create a new account  |
| Precondition | Actor fills all requirements and meets the constraints|
| Postcondition |New account is created successfully |
Basic Flow:
|  1| Actor clicks on signup button |
|  2| System prompts actor to enter the information |
|  3| Actor enters all the information and does not violate any constraints |
|  4| System assigns a unique id to new user automatically |
Exception 1:
| 3.1| Actor does not enter the proper information |
| 3.1.1| System displays a warning message and ask actor tries again |
| 3.1.2| Actor fixes the error and signup again |
Exception 2:
| 3.2| SignUp fails to send |
| 3.2.1| Message pops out to notify actor the problem |
| 3.2.2| System prompts to ask actor tries again when network is available |
Exception 3:
| 4.1| System fails to assign a unique id to actor’s new account |
| 4.1.1| Message pops out to mention account is not created successfully |
| 4.1.2| User is asked to sign up again or leaves the app |
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes||
|Open Issues||
|Test Source||
