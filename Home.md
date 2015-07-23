Welcome to the **tinysteps-todolist** wiki!

# Roadmap

Lists all the currently identified tasks to complete before shipping releases.   

##### Typographic conventions

* *Items in italics* have yet to be defined more precisely.   
* ~~Crossed out items~~ are completed tasks.

> Blockquotes are notes for work in-progress.


## Target release: 1.0 Beta

All these features and their tasks (and sub-tasks where needed) must be completed before releasing the beta version.

### Design

#### Fix basic UI issues

- Make buttons real buttons (semantically; see [issue #13](https://github.com/pwizla/tinysteps-todolist/issues/13))
- Disable (or hide?) the "All Done!", "Undo All" and "Delete All" buttons when they are useless (see [issue #12](https://github.com/pwizla/tinysteps-todolist/issues/12))

#### Adaptive layout

In the likes of the Mobile First / Progressive Enhancement / Responsive Web Design philosophies.   
*Topic and content to be defined*.

### Features

#### Tasks handling

- ~~Implement task re-ordering by drag'n'drop~~
- Implement the sub-task feature (see [issue #15](https://github.com/pwizla/tinysteps-todolist/issues/15))
- Make tasks editable (see [issue #2](https://github.com/pwizla/tinysteps-todolist/issues/2))

#### Save / Restore

- ~~Save lists content (HTML5 LocalStorage)~~
- Give the ability to create and save multiple todo lists.

#### UI customization

##### Settings Panel

- ~~Create a Settings panel that slides from the right of the page.~~
- *Define all options available in the Settings panel.*
- *Define a style guide for the Settings panel content.*
- Handle panel display
    - Provide an hamburger icon control to show the Settings panel
        - Create an hamburger icon with pure CSS
        - Bind clicking on the hamburger icon to a jQuery event
    - Provide a Close button to hide the Settings Panel
        - Write it in the index.html
        - Decide about the styling of the button  and code it with CSS
> probably a simple "Close" text to fit the flat / minimalist interface

        - Bind the click on this "Close" button to some (existing) jQuery code
> the same toggle function used to show the panel from the hamburger icon, most probably

- Make the Done list hidable with an option
    - ~~Write a jQuery function that toggles display of the "Done" list~~
    - ~~Bind the function to a click on a checkbox available in the Settings panel~~
    - Stylize the checkbox according to the Settings styleguide