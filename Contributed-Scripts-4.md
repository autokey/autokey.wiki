## Contents
* [Create a phrase from a script](#create-a-phrase-from-a-script)
* [Create one or more phrases from a CSV file](#create-one-or-more-phrases-from-a-CSV-file)
* [Create one or more phrases from a text file](#create-one-or-more-phrases-from-a-text-file)
* [Type a string in a fixed Keyboard Layout \(locale, language\)](#type-a-string-in-a-fixed-keyboard-layout-locale-language)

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
## Create one or more phrases from a CSV file:
- **Author**: Elliria
- **Purpose** This script reads the contents of the specified CSV file row by row and creates a new phrase from each row while ignoring empty rows. This script was successfully tested in AutoKey 0.95.10.
- **Note** Customize the script by replacing the example **file_path** and **folder** locations with those you'd like to use.
  ```python
  # Import the CSV module:
  import csv
  # Try to open the CSV file and create one or more phrases from it:
  try:
      # Store a starting value for the row_count variable:
      row_count = 0
      # Store the path to the CSV file in a variable:
      file_path = "/home/elliria/Desktop/example.csv"
      # Store the folder that the phrases are in in a variable:
      folder = engine.get_folder("My Phrases")
      # Open the CSV file:
      with open(file_path,'r') as csvfile:
          for row in csv.reader(csvfile):
              # If the row isn't empty after stripping:
              if str(row).strip():
                  # Add 1 to the line_count value:
                  row_count += 1
                  # Store a phrase name that uses the current row_count:
                  phrase_name = f"Phrase{row_count}"
                  # Create the new phrase:
                  engine.create_phrase(folder, phrase_name, str(row))
          # Display a closing dialog:
          dialog.info_dialog("Info", "Done. Close and reopen AutoKey to see them.")                
  # If the file doesn't exist:
  except FileNotFoundError:
      # Display an error dialog:
      dialog.info_dialog("Error", f"File not found: {file_path}")
      # Exit without continuing the script:
      exit()
  ```

## Create one or more phrases from a text file:
- **Author**: Elliria
- **Purpose** This script reads the contents of the specified text file line by line and creates a new phrase from each line while ignoring empty lines. This script was successfully tested in AutoKey 0.95.10.
- **Note** Customize the script by replacing the example **file_path** and **folder** locations with those you'd like to use.
  ```python
  # Try to open the text file and create one or more phrases from it:
  try:
      # Store a starting value for the line_count variable:
      line_count = 0
      # Store the path to the text file in a variable:
      file_path = "/home/elliria/Desktop/example.txt"
      # Store the folder that the phrases are in in a variable:
      folder = engine.get_folder("My Phrases")
      # Open the file:
      with open(file_path, "r") as f:
          for line in f:
              # If the line isn't empty after stripping:
              if line.strip():
                  # Add 1 to the line_count value:
                  line_count += 1
                  # Store a phrase name that uses the current line_count:
                  phrase_name = f"Phrase{line_count}"
                  # Create the new phrase:
                  engine.create_phrase(folder, phrase_name, line)
      # Display a closing dialog:
      dialog.info_dialog("Info", "Done. Close and reopen AutoKey to see them.")
  # If the file doesn't exist:
  except FileNotFoundError:
      # Display an error dialog:
      dialog.info_dialog("Error", f"File not found: {file_path}")
      # Exit without continuing the script:
      exit()
  ```

## Type a string in a fixed pre-defined Keyboard Layout (locale, language):
- **Author**: [Alexey Korepov (MurzNN)](https://github.com/MurzNN/)
- **Purpose** Types a string in a fixed, pre-configured keyboard layout. Very useful for users with multiple keyboard layouts - you don't need to switch the layout to the correct one, the string will be typed in the required layout automatically.
- **Note** The example is for KDE 6, but you can get the idea and customize this script for your favorite desktop environment.
```python
###############################################################
# Script to type a string in a pre-defined keyboard layout.
###############################################################
# Save it with name: typeInLayout
# Usage in a Phrase:
# ```
# <script name=typeInLayout args="Hello world!">
# ```
###############################################################
import subprocess

# Getting the string to type from the macro argument.
string = engine.get_macro_arguments()[0]

# The layout ID to switch to.
# You can check the ID of the current layout with the command:
# qdbus6 org.kde.keyboard /Layouts getLayout
layout_id = 0

# Save current layout id.
orig_layout = subprocess.run(
	["qdbus6", "org.kde.keyboard", "/Layouts", "getLayout"],
	capture_output=True,
	text=True,
	check=True,
).stdout.strip()

# Switch only if different.
if orig_layout != str(layout_id):
	subprocess.run(["qdbus6", "org.kde.keyboard", "/Layouts", "setLayout", str(layout_id)])
	# Add a tiny pause to let the operating system register the layout change.
	time.sleep(0.1)

# Type the string.
keyboard.send_keys(string)

# Restore the original layout only if we changed it.
if orig_layout != str(layout_id):
	time.sleep(0.1)
	subprocess.run(["qdbus6", "org.kde.keyboard", "/Layouts", "setLayout", orig_layout])
```