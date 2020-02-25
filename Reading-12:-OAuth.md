### OAUTH 2.0
* It serves as a way to give users the ability to grant application access to services without giving that application their password.
* When you use google to login at another application, you are giving that application the keys to some of your personal information and access levels at google.


### How does it work
* The applications creates a "login using xxx" window that asks for permissions
* the user agrees
* a remote service (like google) contacts their application with a one time use Code
* the application calls back to a special address on the remote service to exchange the code for a token
* once the token has been granted, the application will be able to contact the remote service using the token to access information for the user.
* Essentially, the token is the user

### Access Code
* the client will need to grant the application permission. T o do this you will need to provide an <a> tag
* The ```<a>``` tag will take them to the authorization page

### Access Token
* The authorization service will redirect to a provided redirect URI callback with a code. Once you have the code you can exchange it for an access token by making a POST request.