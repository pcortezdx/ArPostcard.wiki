# ⚙️ Setting up the project

## Unity installation

The first thing to do is install the Unity software, create a Unity ID, and set up Visual Studio to complete your development environment. Unity Learn has a great tutorial on how to do it step by step. 

* [Install Unity Software](https://learn.unity.com/tutorial/install-unity-software?uv=2021.3&pathwayId=5f7e17e1edbc2a5ec21a20af&missionId=5f71fe63edbc2a00200e9de0&projectId=5d0921d5edbc2a001fca4661)

Unity version: **2020.3.6f1 (LTS)**
* Download this version at: [https://unity3d.com/get-unity/download/archive](https://unity3d.com/get-unity/download/archive) 

Installation instructions 
* [Install the Unity Hub](https://learn.unity.com/tutorial/install-the-unity-hub-and-editor-2?uv=2020.3#)

You can get a Free personal license to activate Unity. 
* [https://support.unity.com/hc/en-us/articles/211438683-How-do-I-activate-my-license-](https://support.unity.com/hc/en-us/articles/211438683-How-do-I-activate-my-license-) 
 

## Setup the Vuforia Engine

Adding Image recognition functionality to the project requires the following steps:
### 1. Installation of the Vuforia SDK for Unity.

* First, [download the vuforia package](https://developer.vuforia.com/downloads/sdk)

* The following document shows how to add [Vuforia Engine to a Unity project](https://library.vuforia.com/getting-started/getting-started-vuforia-engine-unity)

### 2. Creating a Vuforia Database

We use a Device Database in the project. However, we do not include the license in the repo. You need to create your DB. 


We include a couple of sample markers in the project to create a database.
You can find them in **Assets > ArSample > ImageMarkerSamples**

[[images/MarkerSamples.png]]

The process is explained in the Vuforia reference [Working with Device Databases](https://library.vuforia.com/objects/device-databases#new).


### 3. Setup your Vuforia License in the project

Once the Database is ready, you need to [create a license](https://library.vuforia.com/getting-started/vuforia-license-manager).

Finally, let’s add the license to the project using the Inspector window. We will use the Sample AR Scene in the project to test the configuration.

In the Project window navigate to Scenes and open the **ArSampleScene**.

[[images/ArSampleScene.png]]

In the Hierarchy window, select **ARCamera**.

[[images/ArSampleScene_setup_license_01.png]]

This will load all the ARCamera properties including the Vuforia Engine configuration.
Scroll down until you find the Vuforia Behaviour and display the properties. 

Select **Open Vuforia Engine configuration**.

[[images/ArSampleScene_setup_license_02.png]]

In the App License Key text box, paste the license generated in Vuforia.

[[images/ArSampleScene_setup_license_03a.png]]

Alternative: Clicking on the Add License button will open the Vuforia License Manager webpage at the Developer portal, you can copy your license and paste it into the Text box.

[[images/ArSampleScene_setup_license_03b.png]]

There are other ways to access the Engine configuration. The following document explains the general procedure:
* [https://library.vuforia.com/getting-started/add-license-key-your-vuforia-engine-app](https://library.vuforia.com/getting-started/add-license-key-your-vuforia-engine-app)

You can test the ARSampleScene in Play Mode using your web camera. Make sure that the option is enabled in the Vuforia Configuration.

[[images/Enable_webcam_in_PlayMode.png]]

