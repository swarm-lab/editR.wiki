# Task list, notes, whether assigned

- make a `.editR` config file (#15)
- 'save on exit' hook (#9)
  - after the `runApp` function exits, prompt the user to save changes to the file if the temp file and master file differ
  - optionally add args to editR(file, saveOnExit=TRUE) so a FALSE could force behaviour (set in config .editR file)
- make it work with interactive charts (bokeh and ggvis) (#10)
  - investigate (priority)
- inline equation syntax highlighting (#18)
  - investigate