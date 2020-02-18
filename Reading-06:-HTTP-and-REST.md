## HTTP (Hyper Text Transfer Protocol)
* stateless request-response application layer protocol
* the foundation of the world wide web

##### HTTP Requests
* Formatted in text and transferred using TCP
* The first line of the requests contains the METHOD, URL, and HTTP Version.
* Following this are the request HEADERS. A header is a key value pair 
  - Safe methods should only be used for information retrieval and should not change the server state
  - Idempotent methods means if two identical requests are made they should get an identical response.
  - Cacheable means the client should be able to cache the response

##### HTTP Response
* Formatted in text and transferred using TCP
* The first line contains the HTTP version, Status Code, and Status Message
* The following lines are the request headers.  The header section is terminated with an empty line.

## REST (Representational State Transfer)
* It is a way to reference, manipulate and transfer state.
* The RESTful endpoint is a URL that identifies the resource.
* You are able to effect state. In other words, performing CRUD operations over http.
REST Method	CRUD Operation	Function


| REST     | CRUD | Function  |
| :---        |    :----:   |          ---: |
| GET      |READ       | Retrieve 1 or More Records   |
| POST   | CREATE        | Create a new record     |
|PUT    | UPDATE |   Update a record and replace entire object |
|PATCH | UPDATE	  | Update a record and replace the pieces you care about |
|DESTROY | DELETE | Remove a record |
|TRACE | ...| send requested input back to user (debugging) |
|HEAD | ..| only sends back header, no body |
|OPTIONS | ...| describes communication options for the specified resource |

* RESTful endpoints deliver data in JSON format.

##### REST Documentation (Swagger)
* The standard for documenting REST APIs is with a "live" documentation system open API
* Gives developers a way to both see the API and actually use it.  The documentation allows for live requests from it.
