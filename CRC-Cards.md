# CRC Cards

## **Habit:**

### Responsibility:

- Contains information about a habit such as
  - Title
  - Reason
  - Date to start
- Contains a visual indicator displaying how closely the user is following their habits over time.
- Deletable.

### Collaborators:

- Edit Habit Activity

## **Edit Habit Activity:**

### Responsibility:

- Facilitates the editing and creation of new habits to add to the habit list

### Collaborators:

- Habit List (appends to this)

## **Habit List:**

### Responsibility:

- Contains all habits of an individual user

### Collaborators:

- Habit, Edit Habit Activity

## **Daily Habit List:**

### Responsibility:

- Contains all of the habits that need to be completed today

### Collaborators

- Habit, Habit List

## **Habit Event:**

### Responsibility:

- Contains information about a specific event associated to a single user&#39;s hobby
  - Image
  - Comment
  - Location
  - Associated habit
- Deletable

### Collaborators:

- Habit, Habit List

## **Edit Habit Event Activity:**

### Responsibility:

- Facilitates the editing and creation of a new habit event

### Collaborators:

- Habit, Habit Event

## **User Feed Activity:**

### Responsibility:

- Displays habit events of all followed users

### Collaborators:

- Habit Event, Profile Activity

## **Profile Activity:**

### Responsibility:

- Displays all of a person&#39;s habits and habit activities
- Contains information about a user
  - Name
  - Email

### Collaborators:

- Habit, Habit Event, Habit List

## **Notifications Activity:**

### Responsibility:

- Display all follow requests made by other users

### Collaborators:

- Profile Activity

## **Search Activity:**

### Responsibility:

- Lets a user search for other profiles in the system and make follow requests, or view the profiles of somebody that they already have permission to follow

### Collaborators:

- Notifications Activity, Profile Activity

## **Edit Profile Activity:**

### Responsibility:

- Lets a user edit their profile details
  - Password, email, name, etc.

### Collaborators:

- Profile Activity

## **Navigation Bar:**

### Responsibility:

- Lets a user navigate to different activities from a floating menu bar at the bottom of their screen
  - Profile Activity (personal)
  - User Feed
  - Search Activity
  - Add habit event or habit

### Collaborators:

- Profile Activity, User Feed Activity, Search Activity, Edit Habit Activity, Edit Habit Event Activity