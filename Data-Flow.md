# DATA FLOW

One-directional. Hierarchy of components is maintained, in which each component depends only on its parent and its internal state. Data is passed from parent to children in top-down manner as props. If ancestor component relies on state of its descendant, callback is passed down to be used by descendant to update ancestor.
