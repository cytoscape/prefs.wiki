
The key design decision I want to establish first is whether the design is to be  a) a **fixed size** configuration of 3 rows of 5 buttons, or b) a resizable window which is **customizable** by apps and the user?


**Fixed size** is easier to write, easier to test, lower risk, easier to learn and use.  Users like the simplicity.  More likely to ship on time and work as expected.  Apps can contribute their own preferences to the dialog, but only within the Apps subpanel, App preferences would be restricted by space to a maximum 10 - 15 fields, and essentially be based on the existing tunables pattern.  The interface for editing large lists is limited by window size.  

A **customizable** configuration is extensible, more feature enabling, closer to Cytoscape's philosophy of expandability. Subject to negative interactions or feature creep.  App developers like the flexibility.  Apps can add their buttons to the home page, users can edit positions and visibility of buttons a la the iPhone.  Apps can make preferences panels of any size and complexity.  Resizable window facilitates work with large lists.

My plan is to start with the fixed size, and redo it as the customizable when the need is presented, but depending on your feedback, the need for extensibility may be immediate.

Let me know what you think!

