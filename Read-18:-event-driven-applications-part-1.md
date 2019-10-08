Node.js core API is based on asynchronous event driven architectue in which certain kind of objects called emitters periodically emit events that cause listener objects. to be called.

all objects thaat emit events are members of EventEmitter class. These objects expose an eventemitter function that allows one or more functions to be attached to named events emitted by the object.

when the event emitter object emits an event, all of the functions attached to that specific event are called synchrnously. All values returned by the called listeners are ignored and will be discard.