## Styling
Basic App component with a logo in the corner, inside the animated components: **startPage**, **textPage**, **finishPage**. 
## Redux
The store contains: _numberOfWords_, _startingDistance_, _lettersInWords_, _increasingDistance_, _speed_ - linked to controlled inputs on **startPage**. The store also contains the _words_ array imported from the file "words.js". 
## Application work
Based on the data received from **startPage**, **textPage** renders the words. When finished, the **finishPage** component is rendered.

Control components are children of the **startPage** component. The **startPage** is subscribed through controls to change the value attribute in the **slider** component, which is a child component of controls.
When the **startButton** component is clicked, it forms an object from the **startPage** state and transfers it up to the **App**.
In the state of the **app** component there is an _options_ - an object from the **startPage** component, on the basis of which the **textPage** will be displayed, as well as the number of the active page - it changes first **StartBtn**, and then after the end of the action on the **textPage**.
