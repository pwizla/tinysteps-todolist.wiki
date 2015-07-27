This page features all completed tasks while developing the "My Todo List" web app :-)   
Information about work in progress is on the [Home](https://github.com/pwizla/tinysteps-todolist/wiki) page of this wiki.

# Tasks handling

- Implement task re-ordering by drag'n'drop
- Make completed tasks deletable one by one (shift-click on a completed item to do this)

# Save / Restore

- Save lists content (HTML5 LocalStorage)

# UI customization

## Settings Panel

- Create a Settings panel that slides from the right of the page.
- Handle panel display
    - Provide an hamburger icon control to show the Settings panel
        - Create an hamburger icon with pure CSS
        - Bind clicking on the hamburger icon to a jQuery event
    - Provide a Close button to hide the Settings Panel
        - Write it in the index.html
        - Decide about the styling of the button  and code it with CSS
        - Bind the click on this "Close" button to some (existing) jQuery code
- Make the Done list hidable with an option
    - Write a jQuery function that toggles display of the "Done" list
    - Bind the function to a click on a checkbox available in the Settings panel
    - Stylize the checkbox according to the Settings styleguide
- Provide option to turn on/off delete on Shift-click
    - Add code in index.html to display the new option
    - Code behavior with jQuery
        - Create a boolean variable shiftClickDeletesCompletedItem and initialize value to True
        - Detect click on related checkbox
        - Click modifies the boolean (becomes False, for instance)
        - Update code for Shift-Click function to take into account the value of this boolean




# Documentation & In-app Help

- Display tooltips when hovering UI elements