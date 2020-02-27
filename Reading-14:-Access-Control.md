#### What are Access Controls?
* They are a selective restriction of resources
* It is important to limit access to clients based on credentials.
* A persons access can be based upon the token that they give to the server
* Some examples of limited access might be:
  - An admin is able to create content and manage user accounts
  - A guest only has access to read content
  - A logged in user can access read content as well as rating the content.

* This style of access control is called Role-Based Access Control (RBAC)
* RBAC can be beneficial because it is easier to implement changes to access for certain types of users.

* These constraints need to be handled on both the Back End (API layer) and the front end (Client Layer).
* Back End:
  - Maintain the users databased, maintain roles for each user, authenticate users, restrict access to features based on capabilities.
* Front End
  - initiate login process, store login tokens as cookies, manage login state, control physical and visual access components based on RBAC rules