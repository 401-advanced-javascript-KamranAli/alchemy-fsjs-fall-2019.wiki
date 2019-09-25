Express is essentially a series of middleware function calls.

req and res are both used for functions utilized by middleware, next is the third object that you can apply to this.

middleware functions can perform the following tasks:
-execute any code
-make changes to the request and response objects
-end the request-response cycle

router-level middleware works in the same way as application-level middleware, except it is bound to an instance of express.router()

error handling middleware is the same as the other middleware functions except it has 4 args: err, req, res, and next.