In case you would like to output characters (esp. in Wayland) wich are 
* either non-ASCII or are 
* on a different layout then at the US-Keyboard 
you have to make use of the clipboard.
> `clipboard.fill_clipboard('äöüèéµ')`<br>
> `keyboard.send_keys('<ctrl>+v')`

