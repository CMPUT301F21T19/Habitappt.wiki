# CRC Cards
This wiki page contains all of the CRC cards pertaining to the UI diagram.

## **Habit:**
Class represents a habit a user can have. Contains information about the habit.
### Responsibility:

- Contains information about a habit such as
  - Title
  - Reason
  - Date to start
- Contains a visual indicator displaying how closely the user is following their habits over time.
- Contains habit events related to the habit.
- Contains a button to add a new habit event to this habit.
- Deletable.

### Collaborators:

- Edit Habit Activity
- Habit Event
- Edit Habit Event Activity

## **Habit Fragment:**
A fragment that displays a specific habits information, and a list of associated habit events.
### Responsibility:

- Contains information about a specific habit and displays all associated habit events

### Collaborators:

- Habit, Habit Event List

## **Edit Habit Activity:**
A activity that allows a user to edit a habits info, or create a new habit.
### Responsibility:

- Facilitates the editing and creation of new habits to add to the habit list

### Collaborators:

- Habit List (appends to this)

## **Habit List:**
A list that contains all of a users habits.
### Responsibility:

- Contains all habits of an individual user

### Collaborators:

- Habit, Edit Habit Activity

## **Daily Habit List:**
A list that contains all of the habits a user must complete today.
### Responsibility:

- Contains all of the habits that need to be completed today

### Collaborators

- Habit, Habit List

## **Habit Event:**
A class that represents a event associated to a specific habit.
### Responsibility:

- Contains information about a specific event associated to a single user&#39;s hobby
  - Image
  - Comment
  - Location
  - Associated habit
  - Date
- Deletable

### Collaborators:

- Habit, Habit List


## **Edit Habit Event Activity:**
A screen that allows a user to edit a habit events info, or add a new habit event.
### Responsibility:

- Facilitates the editing and creation of a new habit event

### Collaborators:

- Habit, Habit Event

## **Profile Activity:**
A activity that displays a users information, such as all of their habits and associated habit events, and all of the habits they must complete today.
### Responsibility:

- Displays all of a person&#39;s habits and daily habits
- Contains information about a user
  - Name
  - Email

### Collaborators:

- Habit, Habit Event, Habit List

## **Search Activity:**
A activity that allows a user to search and request to follow another user of habitappt.
### Responsibility:

- Lets a user search for other profiles in the system and make follow requests, or view the profiles of somebody that they already have permission to follow

### Collaborators:

- Notifications Activity, Profile Activity

## **Edit Profile Activity:**
A activity that allows a user to edit their profiles details.
### Responsibility:

- Lets a user edit their profile details
  - Password, username, etc.

### Collaborators:

- Profile Activity

## **Navigation Bar:**
A menu bar that appears at the bottom of every screen that allows a user to change between activities.
### Responsibility:

- Lets a user navigate to different activities from a floating menu bar at the bottom of their screen
  - Profile Activity (personal)
  - User Feed
  - Search Activity
  - Add habit event or habit

### Collaborators:

- Profile Activity, User Feed Activity, Search Activity, Edit Habit Activity, Edit Habit Event Activity