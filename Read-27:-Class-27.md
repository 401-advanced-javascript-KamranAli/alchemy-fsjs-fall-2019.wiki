When React sees an element representing a user-defined component, it passes JSX attributes to this component as a single object. We call this object “props”

Components can refer to other components in their output. This lets us use the same component abstraction for any level of detail. A button, a form, a dialog, a screen: in React apps, all those are commonly expressed as components.

All React components must act like pure functions with respect to their props.

CONDITIONAL RENDERING:
You can use variables to store elements. This can help you conditionally render a part of the component while the rest of the output doesn’t change.

in rare cases you might want a component to hide itself even though it was rendered by another component. To do this return null instead of its render output.