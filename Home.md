Welcome to the **tinysteps-todolist** wiki!

# Roadmap

This section lists all the currently identified tasks to complete before shipping releases.    
All tasks should have an attached issue.   

## Target release: 1.0 Beta

All these features and their tasks (and sub-tasks where needed) must be completed before releasing the beta version.

### Design

#### Fix basic UI issues

- Make buttons real buttons (semantically; see [issue #13](https://github.com/pwizla/tinysteps-todolist/issues/13))
- Disable (or hide?) the "All Done!", "Undo All" and "Delete All" buttons when they are useless (see [issue #12](https://github.com/pwizla/tinysteps-todolist/issues/12))
- Update tooltips to display the "Shift-Click to DELETE" part only when Shift-Click is enabled in the Settings (see [issue #39](https://github.com/pwizla/tinysteps-todolist/issues/39))   

#### Adaptive layout

In the likes of the Mobile First / Progressive Enhancement / Responsive Web Design philosophies.  
- _Redesign the UI with a Mobile First approach (work in progress, needs more thinking)_
- Apply principles of Progressive Enhancement to the app:
    - Divide the main stylesheet into multiple stylesheets; in particular, create a 'theme' stylesheet used for the only few CSS declarations that differ between default and dark theme (see [issue #43](https://github.com/pwizla/tinysteps-todolist/issues/43))   

#### Customizable layout
- Make lists resizable (see [issue #26](https://github.com/pwizla/tinysteps-todolist/issues/26))   

### Features

#### Tasks handling

- Implement the sub-task feature (see [issue #15](https://github.com/pwizla/tinysteps-todolist/issues/15))
- Make tasks editable (see [issue #2](https://github.com/pwizla/tinysteps-todolist/issues/2))

#### Save / Restore

- Give the ability to create and save multiple todo lists (see [issue #14](https://github.com/pwizla/tinysteps-todolist/issues/14))

#### UI customization

##### Theming

- Create more themes (or let the user choose font size, fonts, colors, etc.)   *To be determined.*

##### Settings Panel

- *Define all options available in the Settings panel.*
- *Define a style guide for the Settings panel content.*
- Provide option to turn on/off lists resizing (see [issue #27](https://github.com/pwizla/tinysteps-todolist/issues/27))    
- Offer to save settings (or maybe just auto-save?) (see [issue #41](https://github.com/pwizla/tinysteps-todolist/issues/41))   
- Show app version and link to author (see [issue #30](https://github.com/pwizla/tinysteps-todolist/issues/30))   

### "Offline" management

- Fallback on jQuery CDN (see [issue #28](https://github.com/pwizla/tinysteps-todolist/issues/28)) 
- Fallback on jQuery UI CDN (see [issue #29](https://github.com/pwizla/tinysteps-todolist/issues/29))     

### Documentation & In-app Help

- Create in-app tutorial (see [issue #11](https://github.com/pwizla/tinysteps-todolist/issues/11))

## Target release: Undefined

### Task handling

- Find / filter tasks (see [issue #36](https://github.com/pwizla/tinysteps-todolist/issues/36))   

*** 

# History

If you want to have a look at the history of this app:
- the [Accomplishments](https://github.com/pwizla/tinysteps-todolist/wiki/Accomplishments) page lists what's already been done,
- and the [Releases](https://github.com/pwizla/tinysteps-todolist/releases) page offers a recap of version history and features.