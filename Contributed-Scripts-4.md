## Contents
* [Create a phrase from a script](#create-a-phrase-from-a-script)

## Create a phrase from a script:
- **Author**: Elliria
- **Purpose** This script creates a phrase. If its name already exists, a new phrase is created by the same name with a number appended to it. This script was successfully tested in AutoKey 0.95.10.
  ```python
  # Store the phrase folder in a variable (the default name is My Phrases):
  folder = engine.get_folder("My Phrases")
  # Store the phrase name in a variable:
  phrase_name = "New phrase"
  # Store the phrase contents in a variable:
  phrase_contents = "hello world"
  # Create the new phrase:
  engine.create_phrase(folder, phrase_name, phrase_contents)
  # Display a closing dialog:
  dialog.info_dialog("Info", "Done. Close and reopen AutoKey to see the phrase.")
  ```
