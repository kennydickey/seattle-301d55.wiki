The method attribute defines how data is sent. The HTTP protocol (Links to an external site.) provides several ways to perform a request; HTML form data can be transmitted via a number of different methods, the most common being the GET method and the POST method

 

The GET method (Links to an external site.) is the method used by the browser to ask the server to send back a given resource: "Hey server, I want to get this resource." In this case, the browser sends an empty body. Because the body is empty, if a form is sent using this method the data sent to the server is appended to the URL.

 

The POST method (Links to an external site.) is a little different. It's the method the browser uses to talk to the server when asking for a response that takes into account the data provided in the body of the HTTP request: "Hey server, take a look at this data and send me back an appropriate result." If a form is sent using this method, the data is appended to the body of the HTTP request.