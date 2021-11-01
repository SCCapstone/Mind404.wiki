Identify any security issues raised by your software. For example:

* Identify sensitive information kept by your software. Explain how you plan to protect it.
* Identify possible attack vectors, that is, ways malicious users could try to use your software to escalate their privileges. This includes root access to your server, access to other user's sensitive information (say via XSS attacks), root access to your database, etc. Explain protection 

Our app contains various information that needs to be protected to ensure user privacy.  User's email, name, birth date, credit card information, phone number, and previous service information will be stored by the app.  This information will be stored and protected through Google's Firebase.  Firebase allows developers to utilize Firebase Security Rules Language in order to set up authentication and define data and rules for each user, preventing unauthorized access to private information.  All of said information being stored securely by Firebase.

