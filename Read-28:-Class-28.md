The reconciliation process is the way React updates the DOM, by making changes to the component based on the change in state. When the request to setState() is triggered, React creates a new tree containing the reactive elements in the component (along with the updated state). This tree is used to figure out how the Search component’s UI should change in response to the state change by comparing it with the elements of the previous tree. React knows which changes to implement and will only update the parts of the DOM where necessary. This is why React is fast.

That sounds like a lot, but to sum up the flow:
-We have a search component that displays a search term
-That search term is currently empty
-The user submits a search term
-That term is captured and stored by setState as a value
-Reconciliation takes place and React notices the change in value
-React instructs the search component to update the value and the search term is merged in

When working with setState(), these are the major things you should know:
-Update to a component state should be done using setState()
-You can pass an object or a function to setState()
-Pass a function when you can to update state multiple times
-Do not depend on this.state immediately after calling setState() and make use of the updater function instead.

The most obvious one difference is the syntax. A functional component is just a plain JavaScript function which accepts props as an argument and returns a React element.
A class component requires you to extend from React.Component and create a render function which returns a React element. This requires more code but will also give you some benefits which you will see later on.

