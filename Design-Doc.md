A freeform jsbin-meets-onenote sort of thing - textboxes that can be wired to each other.

Every textbox is Ace

Each text has a "recognize as script" top toolbar. This bar is a different color for textboxes that parse as valid JS.

when on:

- script is run on change
- syntax checking is more frequent(?)
- output is presented
- bottoms of boxes can have wires pulled into input ports, which are declared before the code in the box runs (with given names defaulting to $0 etc)
  - if a wire is attached to a box with script mode that gets turned off / a function that ceases to be a function (error or other retval), its wire disappears and remains on the bottom in a "ghost" mode that will be automatically reattached/appeared if its target re-appears (or can be removed)
- strategy for fighting loops?

output is normally linked via a "thick cable" coming out of the script - cable has options to "collapse parent" which stacks the parent onto the retval box (first line is shown, as the affordance for expansion - acts like title), and (if output is a string) "sever", which makes the retval an editable, separate object, and disables script mode on the parent. (re-enabling script mode will generate a new linked output alongside / where the output was before being unlinked.)

outputs are based on return from the script - some special types ("render this html", etc) can be made by using a global library's functions (eg. `return sandpad.render($0)`). these are placed on the page if not already placed, and linked to a bar on the bottom.

possible return types:

- string: read-only text from that string in a box.
- DOM element: element in iframe (or, if element is iframe, just element-iframe?)
- function: linked black box with input and output.
  - I'm thinking input and output might be left and right: one primary advantage being that this distinguishes the function's inputs from the factory input
    - no wait, inputs come in on the left anyway. output can come from the bottom.
      - no it can't because the bottom is where the function itself is pulled. so function output goes out the right.
  - if calling the function creates a function, that function needs to be clicked to get a UI instantiated, so as to prevent infinite recursion issues.
- other types: toString.
- errors will be reported in output boxes.

ability to copy boxes from other acebins for a common library/libraries.
also option to copy other acebins whole for forking, templates, etc.

also: a way to add a resolve/reject pair as inputs for returning async values.