## Mapping a button to a function
This will be illustrated using an example function that changes window size

* Step 1: Click on the "Events" menu, and check the "Click" checkbox  
![](https://user-images.githubusercontent.com/32377243/66618721-2085c880-eb8f-11e9-911d-18a01896d823.png)

* Step 2: Click on the "Code" menu at the top, then select the "Logic" tab on the left  
![](https://user-images.githubusercontent.com/32377243/66618818-7e1a1500-eb8f-11e9-9169-8312cc3f37d4.png
)
* Step 3: Create your function within the "Logic" section, the following is an example of what one might look like `function Resize-Window { param($Window) $Window.ClientSize = '800,800' }`  
![](https://user-images.githubusercontent.com/32377243/66618896-d4875380-eb8f-11e9-8864-70c8caffb128.png)

* Step 4: Click on the "Designer" menu at the top then go to the "Events" menu, and click on the "<>" symbol next to the "Click" checkbox  
![](https://user-images.githubusercontent.com/32377243/66619136-a8200700-eb90-11e9-972e-33b1b9fbbafe.png)

* Step 5: Type: "Resize-Window -Window $Form" into the textbox | (Resize-Window is our function, -Window is our argument name within the function, $Form is the argument we pass into the function)  
![](https://user-images.githubusercontent.com/32377243/66619225-0e0c8e80-eb91-11e9-8ea0-7efbf1b89276.png)

* Step 6: Click on "Code" menu, then click on "Logic" tab and delete the procedurally generated line of text inserted at the top"function Resize-Window -Window $Form { }"  
![](https://user-images.githubusercontent.com/32377243/66619326-65aafa00-eb91-11e9-95a6-08c033538015.png)