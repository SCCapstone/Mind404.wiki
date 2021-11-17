# Requirements

**1.1    Login**

This is the first interactive screen the user will see.

<img width="200" height="400" src="https://github.com/SCCapstone/Mind404/blob/10677fb6fe550813069a9c8038dd76a4a301ce5c/images/Main%20Menu.png">


**1.2    Create an account**

There are two possible accounts to create. Accounts will be stored in either JSON or another backend database.

Attributes to be created in account creation process.

FirstName: String 

LastName: String

EmailAddress: String

Location: String

Occupation: String

UserName: String

Password: String

CreditCard: String

<img width="200" height="400" src="https://github.com/SCCapstone/Mind404/blob/10677fb6fe550813069a9c8038dd76a4a301ce5c/images/Create%20Account%20as%20service%20provider.png">
<img width="200" height="400" src="https://github.com/SCCapstone/Mind404/blob/10677fb6fe550813069a9c8038dd76a4a301ce5c/images/Create%20Account%20as%20service%20user.png">

**1.3.1  Edit profile**

Users will be able to edit their profile as needed.

Users are able to edit all of their account information which includes

FirstName: String

LastName: String

EmailAdress: String

Location: String

Occupation: String

UserName: String

Password: String

CreditCard: String

<img width="200" height="400" src="https://github.com/SCCapstone/Mind404/blob/b63adae3669cf8107fa7842f0c915d40c473e33b/images/Profile%20Edit.png">

**1.3.2  Add contact information**

Users will be able to add and update users contact information.

firstName: String

lastName: String

phoneNumber: String

emailAdress: String

<img width="200" height="400" src="https://github.com/SCCapstone/Mind404/blob/main/images/Contact%20Info.png">

**1.4    Update user settings**

There will be a settings menu with multiple options.

Update Contact information (all information provided above)

Notification settings: Which allow user to turn off and on notifications that will be sent with regards to things such as job listings and job confirmations.

Edit Payment methods, able to change creditCard: String 

Edit Profile: (page and information up above)


<img width="200" height="400" src="https://github.com/SCCapstone/Mind404/blob/main/images/Settings.png">

**1.5    Delete account**

There will be an option to delete account/profile.

<img width="200" height="400" src="https://github.com/SCCapstone/Mind404/blob/main/images/Delete%20Profile.png">

**1.6    View past services**

User will have ability to view past services.

This will be done through a list<pastServices> search done through the user.

<img width="200" height="400" src="https://github.com/SCCapstone/Mind404/blob/main/images/Past%20Services.png">

**1.7    View past customers**

Providers should be able to see their past customers.

This will be done through a list<pastServices> and grabbing attribute customer:String

<img width="200" height="400" src="https://github.com/SCCapstone/Mind404/blob/main/images/Past%20Customers.png">

**2.1    View services**

A list of services will be shown to a user posted by other users. 

Services attributes shown entail 

name_of_service: String

price: int

date_created: String

location: String


<img width="200" height="400" src="https://github.com/SCCapstone/Mind404/blob/main/images/Service%20Page.png">

**2.2    Filter through services**

User will have ability to filter through the services by price, date posted, kind of job and location of service. 

<img width="200" height="400" src="https://github.com/SCCapstone/Mind404/blob/main/images/Service%20Page.png">

**2.3    View services on a map**

The home screen will have a map of services nearby.

<img width="200" height="400" src="https://github.com/SCCapstone/Mind404/blob/main/images/Home%20Page.png">

**2.4    Post services**

The user will be able to post any service(s) they are offering.

<img width="200" height="400" src="https://github.com/SCCapstone/Mind404/blob/main/images/Service%20Post.png">

**3.1    Purchase service**

Users will be able to purchase a service from a provider that fits the task they need completed as time frame necessary.

<img width="200" height="400" src="https://github.com/SCCapstone/Mind404/blob/main/images/Booking%20Page.png">

**3.2    Pay through use of service such as PayPal**

Users will be able to select various payment methods in order to complete the transaction between provider and consumer.

<img width="200" height="400" src="https://github.com/SCCapstone/Mind404/blob/main/images/Booking%20Page.png">
<img width="200" height="400" src="https://github.com/SCCapstone/Mind404/blob/main/images/Booking%20Thanks.png">

**4.1   Communicate with other users via email**

Users will be able to contact providers based on their provided contact information

<img width="200" height="400" src="https://github.com/SCCapstone/Mind404/blob/main/images/Appointments%20Page.PNG">

**5.1    Rate as customer**

Users will be able to leave ratings on providers based on previous services by clicking on the profile's rating.

Attributes used to rate a service provider as a customer

stars: int, showing a rating out of 5 based upon satisfaction of service. 

recommendation: String, user recommends things to service provider based upon opinion of user. 


<img width="200" height="400" src="https://github.com/SCCapstone/Mind404/blob/main/images/Updated Profile Page.PNG">

**6.1    cancel service**

User will be able to view and cancel scheduled appointments at their discretion

When user cancels a service, this changes the status: boolean attribute attached to the service object.

<img width="200" height="400" src="https://github.com/SCCapstone/Mind404/blob/main/images/Appointments%20Page.PNG">

**7.1    App looks well formatted on android phones**

Overall aesthetic of the app will be easy to use and visually understandable so that the user has minimal issues navigating features

**7.2    Color Scheme is pleasing**

Color scheme will be orange, gray and white as shown in wireframes.

**7.3    Functionality of buttons is sound**

Buttons will not be left without purpose after being inserted into the UI (no function less buttons) 

**7.4    Smooth Navigation**

App will be easy to navigate and settings and features will be simple to access

**8.1    Maintain accurate database**

Services and users on the app will be consistently and constantly updated in order to preserve accuracy on the app.

**8.2    User information is secure**

User personal and private information will be protected and secured on a database

