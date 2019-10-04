**How create main window:** 
* Step 1: Visit [PoshGUI Editor](https://poshgui.com/Editor)
* Step 2: By default it will create a blank main window
* Step 3: Resize the window to preferred size by clicking and dragging the squares on the dotted line along the window border

**How to add a button and map to a function:** 
* Step 1: Click on "Button" under tools
* Step 2: Place button in desired place by dragging the button while it is selected
* Step 3: Click on the "Appearance" drop-down menu on the right
* Step 4: Under the "text" field, change "button" to the desired name of the button
* Step 5: Click on the "Events" menu, and check the "Click" checkbox
* Step 6: Click on the "Code" menu at the top, then select the "Logic" tab on the left
* Step 7: Create your function within the "Logic" section, the following is an example of what one might look like
`function Resize-Window {             
              param($Window)                
              $Window.ClientSize = '800,800'
       }   `
* Step 8: Click on the "Designer" menu at the top
* Step 9: Click on the "Events" menu, then click on the "<>" symbol next to the "Click" checkbox
* Step 10: Type: "Resize-Window -Window $Form" into the textbox | (Resize-Window is our function, -Window is our argument name within the function, $Form is the argument we pass into the function)
* Step 11: Click on "Code" menu, then click on "Logic" tab and delete the procedurally generated line of text inserted at the top"function Resize-Window -Window $Form { }"
* Step 12: Click on the "Code" menu, then near the bottom left click the blue "PS1" build link

**How to add a checkbox and map to a function:** 
* Step 1: