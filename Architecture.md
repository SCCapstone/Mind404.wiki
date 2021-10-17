Languages: 
React-native: Allows us to build android applications.

Frameworks:
React-native: Allows us to build android applications.

Libraries:
<br />react-native vector-icons: Allows us to add custom icons into our application. 
<br />react-native-map-link: Easy accessibility to users location while inside our application.  
<br />react-native-navigation (or react navigation): Allows us to implement navigation functionality into our application.  
<br />react-native-firebase/auth (authentication library for accounts https://firebase.google.com/products/auth/): Provide sdks that allow us to easily authenticate users in our applications. 

Services:
Google Firebase: Service that will allow us to host data stored from our application and reporting/ fixing bug crashes.

API's:
 api

Package/Build Manager:
npm: Used to publish, discover, install and run android package application. 

Personal Work Plan

Tyler: Location services

Adam: Database, payment services

Douglas: Account creation, messaging, two-factor authentication

Raymond: Graphics/Front end

Petros: Settings (User, payment, etc.)


Release: android studio

Development VM's/Containers:
Android Studio- emulator source
Visual Studio Code- code development
npm - connection with emulator

UML/State Maintenance:
![uml mind404](https://user-images.githubusercontent.com/59397322/137643747-39129c7e-fc60-4212-9c4b-c011e24210ab.jpeg)

Firebase schema:
/////set of tables/documents with list of attributes and their types/////

Common queries:

Views of App:

<img width="200" height="400" src="https://github.com/SCCapstone/Mind404/blob/main/images/Splash%20Screen.png">

### Splash Screen
<p>LargeLogo- displays the large Grubber Logo</p>
<p>SplashBackground- 1 of 2 app backgrounds, this one shows on splash and login</p>

<p>_____________________________________________________</p>
<img width="200" height="400" src="https://github.com/SCCapstone/Mind404/blob/main/images/Main%20Menu.png">

### Main Menu
<p>LargeLogo- displays the large Grubber Logo</p>
<p>SplashBackground- 1 of 2 app backgrounds, this one shows on splash and login</p>
<p>Buttons- this component will house all individual buttons in the app; in this case login, create Account, and Continue as guest will lead all to the respective screens<\p>

<p>_____________________________________________________</p>
<img width="200" height="400" src="https://github.com/SCCapstone/Mind404/blob/main/images/Login%20Screen.png">

### Login Screen
<p>MainBackground- grubber background</p>
<p>TextField- will take in user information entered into textbox</p>
<p>Buttons- login, click here to sign up</p>

<p>_____________________________________________________</p>
<img width="200" height="400" src="https://github.com/SCCapstone/Mind404/blob/main/images/Create%20Account.png">

### Create Account
<p>MainBackground- grubber background</p>
<p>Buttons- create account as user, create account as provider</p>

<p>_____________________________________________________</p>
<img width="200" height="400" src="https://github.com/SCCapstone/Mind404/blob/main/images/Create%20Account%20as%20service%20user.png">

### Create an Account as user
<p>MainBackground- grubber background</p>
<p>TextField- gathers and distributes corresponding information the user enters</p>
<p>Buttons- Submit, creates account<\p>

<p>_____________________________________________________</p>
<img width="200" height="400" src="https://github.com/SCCapstone/Mind404/blob/main/images/Create%20Account%20as%20service%20provider.png">

### Create an account as provider
<p>MainBackground- grubber background</p>
<p>TextField- gathers and distributes corresponding information the user enters</p>
<p>Buttons- Submit, creates account<\p>

<p>_____________________________________________________</p>
<img width="200" height="400" src="https://github.com/SCCapstone/Mind404/blob/main/images/Registration%20Thanks.png">

### Registration Thanks
<p>MainBackground- grubber background</p>
<p>LargeLogo- displays large grubber logo<\p>
<p>Buttons- Return to logo, returns user to login</p>

<p>_____________________________________________________</p>
<img width="200" height="400" src="https://github.com/SCCapstone/Mind404/blob/main/images/Home%20Page.png">

### Home Page
<p>MainBackground- grubber background</p>
<p>MenuBar- display four main menu buttons for navigation</p>
<p>Map- displays map with local service providers</p>

<p>_____________________________________________________</p>
<img width="200" height="400" src="https://github.com/SCCapstone/Mind404/blob/main/images/Updated%20Profile%20Page.PNG">

### Profile Page
<p>MainBackground- grubber background</p>
<p>MenuBar- display four main menu buttons for navigation</p>
<p>StarRating- displays profiles rating</p>
<p>Buttons- book, sends user to booking confirmation</p>

<p>_____________________________________________________</p>
<img width="200" height="400" src="https://github.com/SCCapstone/Mind404/blob/main/images/Booking%20Page.png">

### Booking Page
<p>MainBackground- grubber background</p>
<p>MenuBar- display four main menu buttons for navigation</p>
<p>Buttons- SelectService, dropdown menu to select service</p>
<p>Calendar- allows user selection on date</p>
<p>Payment- contains payment method and authorization features</p>

<p>_____________________________________________________</p>
<img width="200" height="400" src="https://github.com/SCCapstone/Mind404/blob/main/images/Booking%20Thanks.png">

### Booking Thanks
<p>MainBackground- grubber background</p>
<p>LargeLogo- displays large Grubber logo</p>
<p>Buttons- Return home, returns user to home</p>

<p>_____________________________________________________</p>
<img width="200" height="400" src="https://github.com/SCCapstone/Mind404/blob/main/images/Appointments%20Page.PNG">

### Appointments
<p>MainBackground- grubber background</p>
<p>MenuBar- display four main menu buttons for navigation</p>
<p>Buttons- cancel, allows user to cancel appointments, Contact, displays providers contact information</p>
<p>LargeLogo- Display large Grubber logo</p>

<p>_____________________________________________________</p>
<img width="200" height="400" src="https://github.com/SCCapstone/Mind404/blob/main/images/Settings.png">

### Settings
<p>MainBackground- grubber background</p>
<p>MenuBar- display four main menu buttons for navigation</p>
<p>Buttons- buttons for each of the listed buttons bringing the user to the specified location</p>

<p>_____________________________________________________</p>
<img width="200" height="400" src="https://github.com/SCCapstone/Mind404/blob/main/images/Service%20Page.png">

### Service Page
<p>MainBackground- grubber background</p>
<p>MenuBar- display four main menu buttons for navigation</p>
<p>FilterButton- brings up filter menu<\p>
<p>Services- displays services bubble containing pertinent information of services</p>

<p>_____________________________________________________</p>
<img width="200" height="400" src="https://github.com/SCCapstone/Mind404/blob/main/images/Filter%20page.png">

### Filter Page
<p>MainBackground- grubber background</p>
<p>MenuBar- display four main menu buttons for navigation</p>
<p>FilterButton- brings up filter menu<\p>
<p>FilterMenu- shows user optional filter options and filters services based on user selection</p>

<p>_____________________________________________________</p>
<img width="200" height="400" src="https://github.com/SCCapstone/Mind404/blob/main/images/Opened%20Listing%20Page.png">

### Opened Listing Page
<p>MainBackground- grubber background</p>
<p>MenuBar- display four main menu buttons for navigation</p>
<p>StarRating- displays providers rating</p>

<p>_____________________________________________________</p>
<img width="200" height="400" src="https://github.com/SCCapstone/Mind404/blob/main/images/Contact%20Info.png">

### Contact Info
<p>MainBackground- grubber background</p>
<p>TextField- takes in user's information</p>
<p>Buttons- Update, updates user info</p>

<p>_____________________________________________________</p>
<img width="200" height="400" src="https://github.com/SCCapstone/Mind404/blob/main/images/Delete%20Profile.png">

### Delete Profile
<p>MainBackground- grubber background</p>
<p>Buttons- Yes, Return Home</p>

<p>_____________________________________________________</p>
<img width="200" height="400" src="https://github.com/SCCapstone/Mind404/blob/main/images/Past%20Customers.png">

### Past Customers
<p>MainBackground- grubber background</p>
<p>MenuBar- display four main menu buttons for navigation</p>
<p>ProfileBox- displays a users profile info</p>

<p>_____________________________________________________</p>
<img width="200" height="400" src="https://github.com/SCCapstone/Mind404/blob/main/images/Past%20Services.png">

### Past Services
<p>MainBackground- grubber background</p>
<p>MenuBar- display four main menu buttons for navigation</p>
<p>ServiceBox- displays services information</p>
<p>FilterButton- brings up filter menu<\p>

<p>_____________________________________________________</p>
<img width="200" height="400" src="https://github.com/SCCapstone/Mind404/blob/main/images/Profile%20Edit.png">

### Profile Edit
<p>MainBackground- grubber background</p>
<p>MenuBar- display four main menu buttons for navigation</p>
<p>TextField- takes in user information</p>

<p>_____________________________________________________</p>
<img width="200" height="400" src="https://github.com/SCCapstone/Mind404/blob/main/images/Settings.png">

### Settings
<p>MainBackground- grubber background</p>
<p>MenuBar- display four main menu buttons for navigation</p>
<p>Buttons- Update Email, Change Name, Notification Services, Privacy, Payment Methods, Registered Addresses, Edit Profile and Change Password<\p>
<p>Icon- home icon will take user to home page<\p>

<p>_____________________________________________________</p>
<img width="200" height="400" src="https://github.com/SCCapstone/Mind404/blob/main/images/Notification%20Services.png">

### Notification Services
<p>MainBackground- grubber background</p>
<p>CheckBoxes- toggle settings on or off</p>
<p>Buttons- save button which saves the settings<\p>

<p>_____________________________________________________</p>
<img width="200" height="400" src="https://github.com/SCCapstone/Mind404/blob/main/images/Privacy.png">

### Privacy
<p>MainBackground- grubber background</p>
<p>CheckBoxes- toggle settings on or off</p>
<p>Buttons- save button which saves the settings<\p>

<p>_____________________________________________________</p>
<img width="200" height="400" src="https://github.com/SCCapstone/Mind404/blob/main/images/Change%20Password.png">

### Change Password
<p>MainBackground- grubber background</p>
<p>TextField- takes in user's information</p>
<p>Buttons- update button which updates the user's information<\p>
***<p>
![](file:///Users/douglaswendel/Desktop/Architecture%20Milestone/Screen%20Shot%202021-10-17%20at%205.37.16%20PM.png)

<p>_____________________________________________________</p>

<p>Database Queries<p>

<p>1.	Selecting a user by ID 
<p>WHERE id = x
<p>This is to simply select a user by their id upon the creation of their account. 

<p>New Firebase(‘https://grubber-4a87a-default-rtdb.firebaseio.com//user/1%27). 
<p>Once(‘value’, function(snap) {
<p>Console.log(‘I found the user’, snap.val());
<p>});


<p>2.	Finding a users email address
<p>WHERE email = x

<p>New Firebase(https://grubber-4a87a-default-rtdb.firebaseio.com/user)
<p>.startAt(‘dpwendel@email.sc.edu’)
<p>.endAt(‘dpwendel@email.sc.edu’)
<p>.once(‘value’, function(snap) {
<p>Console.log(‘accounts with this email address are ‘ , snap.val())
<p>});

<p>3.	Finding a users phone number
<p>WHERE phone number = x

<p>New Firebase(https://grubber-4a87a-default-rtdb.firebaseio.com/user)
<p>.startAt(‘8439951802)
<p>.endAt(‘8439951802’)
<p>.once(‘value’, function(snap) {
<p>Console.log(‘accounts with this phone number are ‘ , snap.val())
<p>});
