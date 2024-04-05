This game uses JavaScript to load script from local js files by using buttons. Each file contains a function to make a scene or other content. These functions are called content or scenes.

THE GAME

The game has three main components: the sidebar, the text, and the navigator. The sidebar is used by the player to access all of the long term game elements like the inventory, character menu, status, etc. It may also include images of their character and environment later. The text is used to describe the current scene, and the navigator has the options for how to interact with the scene.

Most scenes will add text content to the "t" variable and navigator content to the "n" variable. It looks something like this:
The variables will be run through eval before it is displayed as text. This allows for the data to be more compressed. There are functions for making html elements with less effort.
The string variables compressed vs uncompressed vs html version:
script t=`Hello, ${namevariable}, this color is called \${col('#B44',"red")}.`; n=`\${btn('next',"next('scene2')")}`
string compressed        `Hello, namevariable, this color is called ${col('#B44',"red")}.`, `${btn('next',"next('scene2')")}`
string uncompressed/html `Hello namevariable, this color is called <font color="#B44">red</font>.`, `<button onclick="next('scene2')"><big>next</big> 
                         </button>`