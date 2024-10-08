This game uses JavaScript to load script from local js files by using buttons. Each file contains a function to make a scene or other content. These functions are called content or scenes.

THE GAME

The game has three main components: the sidebar, the text, and the navigator. The sidebar is used by the player to access all of the long term game elements like the inventory, character menu, status, etc. It may also include images of their character and environment later. The text is used to describe the current scene, and the navigator has the options for how to interact with the scene.

SCENES

Most scenes will add text content to the "t" variable and navigator content to the "n" variable. The variables will be run through eval before it is displayed as text. This allows for the data to be more compressed. There are functions for making some html elements with less effort. A scene looks something like this:

    function(){
        let button = btn("button name','button script")
        t=\`This is the text for the scene.\`
        n=\`Press this button to go to the next scene --> ${button}\`
        end()
    }

FORMAT

Currently, the formatting for the code looks something like this:

function($a,$b){let $1=value1; let $2=value2}

-local variables/function parameters use a '$' in front of the name
-function parameters use letters starting with a and function variables use a number (this is mostly because I am keeping it short)
-nested functions may use aa/1a then ab/1b (in the future)