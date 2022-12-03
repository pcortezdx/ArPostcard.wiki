# ☝️ User Interaction
With ARpostcard, you can create a greeting postcard that will allow you to gift your friends or your family members an AR greeting card with illustrated messages that express your affection, gratitude, and sympathy by showing your creativity. 

The following section describes the visual interactives functionalities available on this repository, which can help you to create interactive greeting postcards that combine print and digital elements, such as animations, 3D objects, etc.

* Remember you should design your greeting card in your design preference software or app and convert it into an AR marker. Please check the  [setting up the project section](https://github.com/pcortezdx/ArPostcard/wiki/Project-settings) of the repository for more information about AR markers and Vuforia.

## 💻⬆️ Use Case 1: Use your computer and print the postcard.
By scanning the greeting card set up as the AR marker, you can scan it from your computer using its camera feed. This will trigger an augmented experience of your 3D object (present box) with an animation. 

Then pressing the "upKeyArrow" form your keyword, an animation will start and show a surprise. 

### Use case 1 interaction elements.
##### Prefab and Components:
- Gift Box Prefab.

  Assets/ArPostcard/Prefabs/Gift Box.prefab

- Script.

  Assets/ArPostcard/Scripts/OpenGiftBox.cs

##### Sample Scene:
- PostCardMenu Scene.

  Assets/ArPostcard/Scenes/PostCardMenu.unity

## 💻🎤 Case Use 2: Use your computer, voice recognition, and print postcard.
Also, we want to implement a more intuitive interaction that involves user voice input. With this interaction, you will trigger the augmented experience using voice recognition by an "action voice command."

Just say open and the present box will be animated!

### Use case 2 interaction elements.
##### Prefab and Components
- Present Box Prefab.

  Assets/ArPostcard/Prefabs/Christmas Gift Box.prefab
  
- Script.

  Assets/ArPostcard/Scripts/VoiceAnimation.cs

##### Sample Scene
- ChristmasPostCard Scene.

  Assets/ArPostcard/Scenes/ChristmasPostCard.unity

## 🎁 Animation Clip and Animator Controller