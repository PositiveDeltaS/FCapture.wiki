* Step 1: Click on the "Events" menu, and check the "Click" checkbox
* Step 2: Click on the "Code" menu at the top, then select the "Logic" tab on the left
* Step 3: Create your function within the "Logic" section, the following is an example of what one might look like `function Resize-Window { param($Window) $Window.ClientSize = '800,800' }`
* Step 4: Click on the "Designer" menu at the top
* Step 5: Click on the "Events" menu, then click on the "<>" symbol next to the "Click" checkbox
* Step 6: Type: "Resize-Window -Window $Form" into the textbox | (Resize-Window is our function, -Window is our argument name within the function, $Form is the argument we pass into the function)
* Step 7: Click on "Code" menu, then click on "Logic" tab and delete the procedurally generated line of text inserted at the top"function Resize-Window -Window $Form { }"
* Step 8: Click on the "Code" menu, then near the bottom left click the blue "PS1" build link