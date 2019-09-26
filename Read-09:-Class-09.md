Router.param(name, callback)

req = the request object
res = the response object
next = the next middleware function

Param callbacks functions will only local to the router they are defined by. Param callbacks defined on router will be trigger only by route paramets defined on router routes.
a param callback will be called once in a request and response cycle.

Middleware also known as pre and post hooks, are functions passed to control during execution of async functions. middleware is specified on the schema level and is useful for writing plugins.

mongoose has 4 types of middleware: document, model, aggregate, and query. 