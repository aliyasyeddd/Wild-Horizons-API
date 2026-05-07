Create a const to store the server.
It should hold a new instance of the http module’s createServer method.

That method takes in a callback function with two params: 
  The request object
  The response object

The response object exposes the end() method. Call it and pass in a string.

Our instance of createServer has access to a listen() method. 
Call it passing in two arguments:
  The port
  A callback function which can log "server connected on port 8000"



And just to be clear, when you use res dot write, you still need to include res.end()
We must finish the response else the browser will not know that the response has ended
res.write('This is some data \n')
res.write('This is some more data \n')
res.end()
-> which sends some content over HTTP and then ends the response.
res.end('This is from the server')

And then here in db.js in the database folder, we've got this function,
which is an async function as if we were making a request to a database.
That just adds a little more realism so you can get into the async mindset 
because accessing a database is an async process.
Remember the HTTP protocol demands we send a string, not an array of objects 

When sending data, specifying the content type or MIME type is important.

What req.headers is then is an object which holds all incoming request
headers as key value pairs and under host which is what we're using right
here we've got localhost eight thousand which is exactly what we've got here.
So by saying req.headers dot host we're getting access to the base URL
and the URL constructor can put this information together and give us a full
URL object which is what we need.

the path name stays constant. It strips the query strings away and just gives us the relative URL.

And by default, browsers enforce a same origin policy. And this means that a request can only be made to the same protocol, domain, and port as the one serving the web page.