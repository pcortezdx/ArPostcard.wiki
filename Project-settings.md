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


### 3. Add the Device Database to the sample scene

Once your Marker database is ready (see step 2), you will need to download it as a package for Unity.
The process is very easy. Login to your Vuforia account in the [Developer portal](https://developer.vuforia.com/) and go to the **Target Manager tab**. Click on the Database you want to download.

[[images/VuforiaDeviceDB_01.jpg]]

In our example database, we have 5 image targets. If we would like to download all of them, we would click on the **Download Database(All)** button.

[[images/VuforiaDeviceDB_02_all.jpg]]

As you notice, there are some targets where the rating (image detection and tracking rate) is none or not so good (we want 5 stars!). As a [best practice](https://library.vuforia.com/objects/best-practices-designing-and-developing-image-based-targets), it is recommended to use images that rate from 4 to 5 stars.

In this project, we want to use our 5 stars markers 🤩✨! We can select the targets individually by marking the checkbox next to the icons. Notice that the Download button will change to indicate the number of markers that will be included.

Let’s click on **Download Database**.

[[images/VuforiaDeviceDB_02_custom.jpg]]

Select **Unity** as the developer platform and click **Download**.

[[images/VuforiaDeviceDB_03.jpg]]

[[images/VuforiaDeviceDB_04.jpg]]

You can now find the Unity package with your database ready in your downloads (or wherever you have selected to save the file).

[[images/VuforiaDeviceDB_05.jpg]]

Double-click the package or import it from the Unity editor selecting the menu sequence **Import > Import Package > Custom Package**.

[[images/VuforiaDeviceDB_06.jpg]]

Verify that all the checkboxes are marked (Otherwise, click the **All** button) and click **Import**.

[[images/VuforiaDeviceDB_07.jpg]]

Great! Now your marker database is available in the project! 🎉
Let’s head to the Hierarchy window to set up the database.

Select the **ImageTarget** game object and locate the **Image Target Behaviour (Script)**.
For Type, select **From Database**.
In Database select the name of your Vuforia Database, in this example we use **ArPostcard**.
You can have several Databases imported into your project.

[[images/VuforiaDeviceDB_08.jpg]]

All the markers included in your database will be available in the Image Target dropdown menu.
Let’s have a look!

Selecting an *Image Target** from the dropdown list, will load it in the Unity Scene view.

+ Example 1.

[[images/VuforiaDeviceDB_09.jpg]]

[[images/VuforiaDeviceDB_10.jpg]]


+ Example 2.

[[images/VuforiaDeviceDB_11.jpg]]

[[images/VuforiaDeviceDB_12.jpg]]

Great! We are almost done with the settings!

### 4. Setup your Vuforia License in the project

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

The same database configuration will apply to the AR PostCardMenu Scene.

### 🎉 Congratulations!! 🎉

You can now test the AR Sample Scene using your WebCam! 

