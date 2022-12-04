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

![gift box prefab](https://user-images.githubusercontent.com/77953414/205496299-505012e0-2213-4a76-b4c8-3c0a6f7316cc.PNG)


<img width="295" alt="Inspector" src="https://user-images.githubusercontent.com/77953414/205496561-e61c2943-bdb4-466b-b76f-a58617f3764e.PNG">


![gift box animation](https://user-images.githubusercontent.com/77953414/205496623-e3c1beba-7bc4-44f9-8fa4-16aa24129a18.PNG)


- Script.

  Assets/ArPostcard/Scripts/OpenGiftBox.cs

![Script](https://user-images.githubusercontent.com/77953414/205496425-54a644a8-1e30-41f5-a924-c942612ff2a8.PNG)

##### Sample Scene:
- PostCardMenu Scene.

  Assets/ArPostcard/Scenes/PostCardMenu.unity

![gift box scene](https://user-images.githubusercontent.com/77953414/205496512-ae2ac68b-f825-428b-be71-3cd092da97d8.PNG)


## 💻🎤 Case Use 2: Use your computer, voice recognition, and print postcard.
Also, we want to implement a more intuitive interaction that involves user voice input. With this interaction, you will trigger the augmented experience using voice recognition by an "action voice command."

Just say open and the present box will be animated!

### Use case 2 interaction elements.
##### Prefab and Components
- Present Box Prefab.

  Assets/ArPostcard/Prefabs/Christmas Gift Box.prefab

![christmas gift box prefab](https://user-images.githubusercontent.com/77953414/205496588-1b381daa-1a9a-4194-9e48-3124ca281591.PNG)


<img width="295" alt="Inspector 2" src="https://user-images.githubusercontent.com/77953414/205496591-2240f500-8f87-48cc-ac43-11f54d020147.PNG">

  
![christmas gift box animation](https://user-images.githubusercontent.com/77953414/205496585-e8d0c24d-1265-4ff5-8ef6-ff833cee8952.PNG)

- Script.

  Assets/ArPostcard/Scripts/VoiceRecognition.cs

![Script Voice](https://user-images.githubusercontent.com/77953414/205496673-e9daa80c-1df6-4715-a9e4-da5ac55e5a6c.PNG)

##### Sample Scene
- ChristmasPostCard Scene.

  Assets/ArPostcard/Scenes/ChristmasPostCard.unity

![christmas gift box scene](https://user-images.githubusercontent.com/77953414/205496721-cdbdbeda-b721-4fe4-8464-98eef01d22a3.PNG)


## Animation Clip and Animator Controller

![Animator](https://user-images.githubusercontent.com/77953414/205496752-3c503720-0f2f-437d-91c3-98a668d74f7d.PNG)

![Animation Frame](https://user-images.githubusercontent.com/77953414/205496750-60bcebe4-851a-4f66-a596-714a09de60d0.PNG)

![gift box animation - 2](https://user-images.githubusercontent.com/77953414/205496754-2dce415d-1fdd-45d4-8fa5-81790819f78c.PNG)

![christmas gift box animation - 2](https://user-images.githubusercontent.com/77953414/205496753-10d8373f-3e17-4919-9055-d1b66a4cf62c.PNG)

![gift box animator controller](https://user-images.githubusercontent.com/77953414/205496746-9143b951-d21b-4d04-81ae-939533389abd.PNG)

