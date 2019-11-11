Redux is a predictable state container for JavaScript apps
It helps you write applications that behave consistently…
For example, in larger apps with a lot of moving pieces, state management becomes a huge concern. Redux ticks that off quite well without performance concerns or trading off testability.
One other reason a lot of developers love Redux is the developer experience that comes with it. A lot of other tools have begun to do similar things, but big credits to Redux.
State is read-only:
The only way to change the state is to emit an action, an object describing what happened.

One key phrase in the above sentence is state container.
Technically, you want the state of your application to be managed by Redux.
This is what makes Redux a state container.
Your React component state still exists. Redux doesn’t take it away.
However, Redux will efficiently manage your overall application state. Like a bank vault, it’s got a store to do that.

Reducers are the most important concept in Redux. A more experienced engr. may argue in favour of middlewares.

