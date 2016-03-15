Interactive behaviors are solely defined with the names of objects.  
Objects do not need to be named if they are not interactive. 

### Use the Rename GUI

With an object selected, click on the *Name* button on the Monograph panel.

![Rename GUI](images/name_gui.png)

+ **Object id**
    - An object does not have to have an id. Id is only required if this object needs animation, or is referenced by an [action](../../Monograph/wiki/Actions).   
    - Ids can NOT include these characters: at(@), space( ), period(.) forward slash(/), or double quote(").
+ **Button**
    - Only buttons can receive focus and other user input. 
    - The *default focus* button gets focus without user input when the scene is first loaded. 
    - A *pivot* button steals focus from other buttons in the same row/column in directional navigation. See [Focus Management](../../Monograph/wiki/Focus-Management) for explanation. 
+ **State**
    - When multiple objects share the same id, state is used to determine which one is rendered. 
    - For example, an object with *hover* state checked is not visible until its containing button is being hovered by mouse. See [States](../../Monograph/wiki/States) for a full list of states you can target.
+ **Triggers**
    - A *trigger* is an event from user input, e.g. key press, mouse click. 
    - One or more *actions* can be associated with a trigger. When the event happens, associated actions will be executed. 
    - See [Triggers](../../Monograph/wiki/Triggers) and [Actions](../../Monograph/wiki/Actions) for what you can do.  

### Object Names In The Layers Panel

You may use Illustrator's Layers panel to view and alter object names:

![Naming Convention Explained](images/naming_convention.png)

1. From the beginning up to the first **:** is the object's *id*.  
    In the screenshot, some defined ids include label, state, toggle and fill.
2. The part in the form of **:word** is a *state*.  
    In the screenshot, *fill* has two states: a focus state (fill:focus) and a non-focus state (fill). In the prototype, the focus state is only visible when the button gets focus.   
3. The part in the form of **:word(do some action)** is a *trigger*.  
    In the screenshot, when the A button is pressed on the button, its on state gets toggled on and off.
4. Visibility - if an object is not visible, it will be ignored during export. 
5. Search button will locate the current selection in the object tree.  