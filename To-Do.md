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

Unlisted issues:
- should add a [`stopApp`](http://stackoverflow.com/questions/27365575/how-to-exit-a-shiny-app-and-return-a-value) function tied to the browser tab closing (or for Linux app the window closing), otherwise servers potentially build up and as more documents are used, become a CPU hog (surely?)
- auto-save option (as Google Docs does)
- option to turn off writing suggestions (not always appropriate/useful for writing)
- tables have no spacing