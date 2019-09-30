HTTP Basic authentication implementation is the simplest technique for enforcing access controls to web resources because it does not require cookies, session identifiers, or login pages.

In basic HTTP authentication, a request contains a header field in the form of authorization: Basic <credentials> where credentials in the base64 encoding of id and password joined by a single colon:.