# Consuming REST APIs

A REST API lets one program ask another for data or actions over HTTP. The client
sends a request to an endpoint, and the server sends back a response, usually as JSON.
The method describes the intent: GET reads data, POST creates it, PUT or PATCH updates
it, and DELETE removes it.

From client code, a request is made with a function such as fetch. Because the reply
does not arrive at once, the call is asynchronous, and the code waits for it with
async and await rather than blocking. The response carries a status code that tells
the client whether the request succeeded, was rejected, or hit a server error, and
good client code checks that code before using the body.

Integrating an API means fitting these calls into the application: sending the right
data, reading the response, handling the failure cases, and showing the result to the
user. Keeping the network code in one place makes the rest of the application simpler
to follow.
