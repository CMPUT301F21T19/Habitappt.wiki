# CRC Cards
This wiki page contains all of the CRC cards pertaining to HabitAppt.
## **User:**
Description: This class represents a HabitAppt user. Contains methods for changing a users information, such as habits, habit events, and so on.
|Responsibilities:|Collaborators:|
|---------------|---------------|
|Accept and deny follow requests|FirebaseFireStore|
|Knows user email|FirebaseAuth|
|Knows user DB collections||

## **Follower:**
Description: This class represents a follower of the currently logged in user. Extends user class
|Responsibilities:|Collaborators:|
|---------------|---------------|
||User|

## **Following:**
Description: This class represents a user followed by the current user. Extends user class.
|Responsibilities:|Collaborators:|
|---------------|---------------|
||User|

## **Request:**
Description: This class represents a follow request.
|Responsibilities:|Collaborators:|
|---------------|---------------|
|Knows requester email||
|Knows requested email||

## **Habit:**
Description: Class represents a habit a user can have. Contains information about the habit.
|Responsibilities:|Collaborators:|
|---------------|---------------|
|Knows Title|Habit Event List|
|Knows Reason|Edit Habit Event|
|Knows Date To Start|Edit Habit|
|Contains a visual indicator displaying how closely the user is following their habits over time.|
|Contains a list of habit events related to the habit.|
|Contains a button to add a new habit event to this habit.|
|Deletable.|
--------------

## **View Habit Fragment:**
Description: A fragment that displays a specific habits information, and a list of associated habit events.
|Responsibilities:|Collaborators:|
|--------------|--------------|
|Displays information about a specific habit|Habit|
|Displays habit event list|Habit Event List|
|Contains button to edit a habit|Edit Habit Fragment|
|Contains button to edit a habit |Edit Habit Event Fragment|
|Gets updates from database|FireStore DB|

## **Edit Habit Fragment:**
Description: A fragment that allows a user to edit a habits info, or create a new habit.
|Responsibilities:|Collaborators:|
|-----------------|--------------|
|Facilitates the editing and creation of new habits to add to the habit list|View Habit Fragment|
|Change properties of a habit (title,reason,date to start,privacy)|FireStore DB|

## **HabitList:**
Description: A list that contains all of a users habits.
|Responsibility:|Collaborators:|
|---------------|--------------|
|Knows all habits of an individual user|Habit|
|Knows Visual Indicator of habits|Edit Habit Fragment|
|Knows Name of habit|FireStore DB|
|Gets update from database|

## **EventList:**
Description: A list that contains the events associated to a habit.
|Responsibility:|Collaborators:|
|---------------|--------------|
|Knows all the events associated to a habit|Habit|
|Knows name of habit|HabitEvent|
|Gets updates from database||

## **FollowingList:**
Description: A list that contains all of the users the current user is following
|Responsibility:|Collaborators:|
|---------------|--------------|
|Knows users following current user|Following|

## **FollowerList:**
Description: A list that contains all of the users following the current user
|Responsibility:|Collaborators:|
|---------------|--------------|
|Knows users current user is following|Follower|

## **RequestList:**
Description: A list that contains all of the incoming follow requests
|Responsibility:|Collaborators:|
|---------------|--------------|
|Knows users incoming follow requests|Request|

## **FirebaseFireStore:**
Description: The database used for this application.
|Responsibility:|Collaborators:|
|---------------|--------------|
|Knows all user information||
|Can intake queries to get user information||

## **FirebaseAuth:**
Description: The auth method used for this application.
|Responsibility:|Collaborators:|
|-----------------|------------|
|Validates user credentials||
|Gets current user information||

## **FirebaseStorage:**
Description: The storage api used for this application
|Responsibility:|Collaborators:|
|-----------------|------------|
|Stores images for habit event||

## **HabitList Fragment:**
Description: A abstract class that implements a fragment for viewing habit lists.
|Responsibility:|Collaborators:|
|---------------|--------------|
|Contains habits|Habit|
||Habit List|

## **DailyHabits Fragment:**
Description: A list that contains all of the habits a user must complete today. Extends HabitList Fragment
|Responsibility:|Collaborators:|
|---------------|--------------|
|Contains all of the habits that need to be completed today|Habit|
||Habit List|
||HabitList Fragment|

## **AllHabits Fragment:**
Description: A list that contains all of the habits a user has made. Extends HabitList Fragment
|Responsibility:|Collaborators:|
|---------------|--------------|
|Contains all of the habits a user has made|Habit|
||Habit List|
||HabitList Fragment|

## **Habit Event:**
Description: A class that represents a event associated to a specific habit.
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
Description: A fragment that allows a user to edit a habit events info, or add a new habit event.
|Responsibility:|Collaborators:|
|---------------|--------------|
|Facilitates the editing and creation of a new habit event|Habit|
|Add/ and or change properties of a habit event (image,comment,location,etc.)|Habit Event|
||View Habit Fragment|

## **Profile Fragment:**
Description: A fragment that displays a users information, such as all of their habits and associated habit events, and all of the habits they must complete today.
|Responsibility:|Collaborators:|
|---------------|--------------|
|Knows followers|FollowerList|
|Knows followings|FollowingList|
|Knows requests|RequestList|
|Contains a button that lets a user request to follow another user|MakeRequest Fragment|

## **ViewEvent Fragment:**
Description: A fragment for viewing a habit event.
|Responsibility:|Collaborators:|
|---------------|--------------|
|Knows habit event information|HabitEvent|
|Contains image for habit event|FirebaseStorage|

## **MakeRequest Fragment:**
Description: A fragment that allows a user to search and request to follow another user of habitappt.
|Responsibility:|Collaborators:|
|---------------|--------------|
|Make Follow Requests|User|

## **RequestRespond Fragment:**
Description: A fragment that allows a user to respond to incoming follow requests.
|Responsibility:|Collaborators:|
|---------------|--------------|
|Respond to follow requests|User|

## **Navigation Bar:**
Description: A menu bar that appears at the bottom of every screen that allows a user to change between activities.
|Responsibility:|Collaborators:|
|---------------|--------------|
|Lets a user navigate to different activities from a floating menu bar at the bottom of their screen|Profile Fragment|
||Daily Habit List|
||Habit List|

## **MainActivity:**
Description: MainActivity for HabitAppt. Contains logic for switching main fragments
|Responsibility:|Collaborators:|
|---------------|--------------|
||Profile Fragment|
||AllHabits Fragment|
||DailyHabits Fragment|

## **LocationActivity:**
Description: A activity for selecting the location of a habit event.
|Responsibility:|Collaborators:|
|---------------|--------------|
|Lets a user select a location||

## **LoginActivity:**
Description: A activity for logging in to HabitAppt.
|Responsibility:|Collaborators:|
|---------------|--------------|
|Lets a user login|FirebaseAuth|

## **SignUpActivity:**
Description: A activity for signing up for HabitAppt.
|Responsibility:|Collaborators:|
|---------------|--------------|
|Lets a user create an account|FirebaseAuth|



