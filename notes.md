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