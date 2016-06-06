# Task list, notes, whether assigned

- <strike>make a `.editR` config file</strike> (.editR config file already exists), add preview mode option (#15)
  - [ ] add preview mode option to config file, default false
    - in .editR? or (surely) through on-startup code somewhere...?
  - [ ] implement preview mode behaviour - find a way of clicking the button or calling the associated function on startup... better, find its eventual effect in the code (JavaScript/R ?)
- make it work with interactive charts (bokeh and ggvis) (#10)
  - investigate (priority)
- 'save on exit' hook (#9)
  - after the `runApp` function exits, prompt the user to save changes to the file if the temp file and master file differ
  - optionally add args to editR(file, saveOnExit=TRUE) so a FALSE could force behaviour (set in config .editR file)
- inline equation syntax highlighting (#18)
  - investigate