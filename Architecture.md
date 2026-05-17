# Data Table
| Model | Fields |
| ------------- | ------------- |
| Exercise   | name: String, associatedEquipment: Equipment, weight: Float, reps: Int, sets: Int, muscleGroup: String  |
| User(Students)  | name: String, userID: String, isStudent: Boolean, UNCWEmail: String, passwordHash: String, fitnessGoals: String, joinDate: Date, height: Float, userWeight: Float  |
| Equipment | name: String, isNotAvailable: Boolean, weight: Float, multiUse: Boolean, weightLimit: Float, location: String |
| Homepage | recPicture: Media |
| Leaderboard  | userID: Int, streak: Int, position: Int, totalWorkouts: Int  |
| Friends | name: String, id: Str, numFriends: Int, dateAdded: Date, status: String |
| Media | mediaID: String, recPuctureID: String, announcements: String |

Update this soon

# Domain Model
<img width="886" height="777" alt="Screenshot 2026-02-16 at 1 28 57 PM" src="https://github.com/user-attachments/assets/26ea8dbf-6c72-44ec-a0d2-7a06515f8d75" />

# Component Model
<img width="886" height="777" alt="Screenshot 2026-02-16 at 1 28 57 PM" src="https://github.com/user-attachments/assets/dd469f4e-b878-4cfe-a12f-33045d11e5e4" />

* A UserManager component may be responsible for creating new users, user login, and guest login.
* A HomePage component may be responsible for navigation through the site and for where the leaderboard is located.
* A WorkoutCreation component may be responsible for creating a new workout for the day, where to view today's workout, and the submenu for it.
* A Profile component may be responsible for managing the user's profile page.
* A Friend component may be responsible for managing the friend's profile, adding a friend, and the friends page.
* A Security component may be responsible for security functionality to logging in and securely storing and changing passwords.
* A local database, for storing user account information and saved workout information using MySQL and Prisma, that you will set up and configure.


