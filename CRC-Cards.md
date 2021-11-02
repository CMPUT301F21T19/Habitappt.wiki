# CRC Cards
This wiki page contains all of the CRC cards pertaining to HabitAppt.

## **Habit:**
Description: Class represents a habit a user can have. Contains information about the habit.
|Responsibilities:|Collaborators:|
|---------------|---------------|
|Knows Title|Habit Event List|
|Knows Reason|Edit Habit Event Activity|
|Knows Date To Start|Edit Habit Activity|
|Contains a visual indicator displaying how closely the user is following their habits over time.|
|Contains a list of habit events related to the habit.|
|Contains a button to add a new habit event to this habit.|
|Deletable.|
--------------

## **View Habit Fragment:**
A fragment that displays a specific habits information, and a list of associated habit events.
|Responsibilities:|Collaborators:|
|--------------|--------------|
|Displays information about a specific habit|Habit|
|Displays habit event list|Habit Event List|
|Contains button to edit a habit|Edit Habit Fragment|
|Contains button to edit a habit activity|Edit Habit Event Fragment|
|Gets updates from database|FireStore DB|


## **Edit Habit Fragment:**
A fragment that allows a user to edit a habits info, or create a new habit.
|Responsibilities:|Collaborators:|
|-----------------|--------------|
|Facilitates the editing and creation of new habits to add to the habit list|View Habit Fragment|
|Change properties of a habit (title,reason,date to start,privacy)|FireStore DB|

## **Habit List:**
A list that contains all of a users habits.
|Responsibility:|Collaborators:|
|---------------|--------------|
|Knows all habits of an individual user|Habit|
|Knows Visual Indicator of habits|Edit Habit Fragment|
|Knows Name of habit|FireStore DB|
|Gets update from database|

## **FireStore DB:**
The database used for this application.
|Responsibility:|Collaborators:|
|---------------|--------------|
|Knows all user information||
|Can intake queries to get user information||


## **Daily Habit List:**
A list that contains all of the habits a user must complete today.
|Responsibility:|Collaborators:|
|---------------|--------------|
|Contains all of the habits that need to be completed today|Habit|
||Habit List|



## **Habit Event:**
A class that represents a event associated to a specific habit.
|Responsibility:|Collaborators:|
|---------------|--------------|
|Contains information about a specific event associated to a single user&#39;s habbit|Habit|
|Knows Optional Image||
|Knows Comment||
|Knows Location||
|Knows associated habit||
|Knows date event made||
|Deletable.||



## **Edit Habit Event Fragment:**
A fragment that allows a user to edit a habit events info, or add a new habit event.
|Responsibility:|Collaborators:|
|---------------|--------------|
|Facilitates the editing and creation of a new habit event|Habit|
|Add/ and or change properties of a habit event (image,comment,location,etc.)|Habit Event|
||View Habit Fragment|

## **Profile Fragment:**
A activity that displays a users information, such as all of their habits and associated habit events, and all of the habits they must complete today.
|Responsibility:|Collaborators:|
|---------------|--------------|
|Displays all of a person&#39;s public habits and daily habits|Habit|
|Knows information about a user|Habit Event|
|If viewing your own profile lets a user see their followers and following|Habit List|
|Contains a button that lets a user request to follow another user||


## **Search Fragment:**
A fragment that allows a user to search and request to follow another user of habitappt.
|Responsibility:|Collaborators:|
|---------------|--------------|
|Search for users|Profile Fragment|
|Make Follow Requests||

## **Edit Profile Fragment:**
A activity that allows a user to edit their profiles details.
|Responsibility:|Collaborators:|
|---------------|--------------|
|Lets a user edit their profile details|Profile Fragment|
||Search Fragment|

## **Navigation Bar:**
A menu bar that appears at the bottom of every screen that allows a user to change between activities.
|Responsibility:|Collaborators:|
|---------------|--------------|
|Lets a user navigate to different activities from a floating menu bar at the bottom of their screen|Profile Fragment|
||Daily Habit List|
||Habit List|

