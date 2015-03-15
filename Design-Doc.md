A freeform jsbin-meets-onenote sort of thing - textboxes that can be wired to each other.

Every textbox is Ace

Each text has a "recognize as script" top toolbar. This bar is a different color for textboxes that parse as valid JS.

when on:

- script is run on change
- syntax checking is more frequent(?)
- output is presented

output is normally linked via a "thick cable" coming out of the script - cable has options to "collapse parent" which stacks the parent onto the retval box, or (if output is a string) "sever", which makes the retval an editable, separate object, and disables script mode on the parent. (re-enabling script mode will generate a new linked output

outputs are based on return from the script - some special types ("render this html", etc) can be made by using a global library's functions (eg. `return sandpad.render($0)`). these are placed on the page if not already placed, and linked to a bar on the bottom.

possible return types:

- string: read-only text from that string in a box.
- DOM element: element in iframe
- function: linked black box with input and output.
- other types: toString.

ability to copy boxes from other acebins for a common library/libraries.
also option to copy other acebins whole for forking, templates, etc.

also: a way to add a resolve/reject pair as inputs for returning async values.