### Tutorial Requirements

1. Unity 5.3 or above
2. Image to be used as cross-hair or reticle

This is a quick guide on how to setup a new scene with basic features such as:

- User Input
- Event Messaging System
- Simple First Person UI Canvas

In order for the scene to work it will need the following game objects:

1. Canvas
2. EventSystem
3. LookInputModule script
4. EventManager script
5. Physics Raycaster


### Step 1 - Create a new Canvas

_TODO - add description_

Select menu item GameObject -> UI -> Canvas

This will create a **Canvas** game object and an **EventSystem** game object in your scene.

### Step 2 - Add LookInputModule Script to EventSystem

_TODO - add description_

Select the **EventSystem** game object.
Then add the **LookInputModule** script by clicking "Add Component".
Type in "LookInputModule" in the search field and select it.

The EventSystem will now have 2 input module scripts: StandaloneInputModule and LookInputModule.
Only 1 needs to be active so uncheck the StandaloneInputModule

### Step 3 - Add EventManager Script to EventSystem

_TODO - add description_

Select the **EventSystem** game object.
Then add the **EventManager** script by clicking "Add Component".
Type in "EventManger" in the search field and select it.

### Step 4 - Add Physics Raycaster To The Game Object With The Main Camera

_TODO - add description_

Find the Main Camera in the scene.

In most cases our main camera will be attached to the player character game object, FPSController -> FirstPersonCharacter and then click "Add Component".

Type in "Physics Raycaster" in the search field and select it.

### Step 5 - Add Image to Canvas for Reticle

_TODO - add description_

