# Editor Overview

After loading a project you will be presented with this view. 

![editor](https://raw.githubusercontent.com/EarringPranksStudios/Tangent/main/Media/Screenshots/fulleditorview.png?token=ACC5YMZYYDB5IGBZULWKMYK75DMCI)

Lets go over each of these controls

![editor overlay](https://raw.githubusercontent.com/EarringPranksStudios/Tangent/main/Media/Screenshots/fulleditorview_overlay.png?token=ACC5YM64LIJKZF4UZ2XV4HS75DMHU)

## 1. Editor

![editor](https://raw.githubusercontent.com/EarringPranksStudios/Tangent/main/Media/Screenshots/editorview.png?token=ACC5YMY6KRGJHOEO2PHCRUC75DOUG)

This is where you will create your animations, set keyframe position and draw new bones.

### Bones
Bones are the back***bone*** of Tangent's animation system. You cannot do anything without them. 
Bones have two parts to them.

The head and the tail

![Bone info](https://raw.githubusercontent.com/EarringPranksStudios/Tangent/main/Media/Screenshots/bone-detailed.png?token=ACC5YMYEVAA3TUPAA36AYKS75DPK2)

To select a bone left click either the head or the tail. 
If you want to translate the bone first select it then left click and hold the head. 
If you want to rotate a bone right click and hold the tail. 

For more information on bones [click here]

### Toolbox
The toolbox holds everything needed to create and edit bones. 

![Toolbox](https://raw.githubusercontent.com/EarringPranksStudios/Tangent/main/Media/Screenshots/toolbar_expanded.png?token=ACC5YM4YUYNHJYMX37XOMD275DQHK)

The icon cursor enables bone selection
The arrow buttons enables bone translation
The bone button enabled bone creation
The key frame button inserts a keyframe ***for all*** bones in the scene
The link button create enables bone linking
the link button with a slash enables bone unlinking

The checkbox with 3 axis toggles the visibility of the red and green axis

The checkbox with the bone icon toggles the visibility of all bones in the scene. This helps with viewing your animation

The checkbox with the lock and arrows toggles bone resizing. When enabled you can freely resize any bone. When disabled bones can not be resized. This makes it easier to just rotate bones while animating

The checkbox with the circle in the square allows you to define a region for rendering. 

## 2. Inspector

![Inspector](https://raw.githubusercontent.com/EarringPranksStudios/Tangent/main/Media/Screenshots/inspector.png?token=ACC5YM4XTIBAOA7L6NHWXCC75DM4S)

The inspector is where you can set the properties for a selected bone.
Starting from the top

### Name
This changes the name of the bone. 

### Texture
Here is where you can link any texture to the bone. 
The textures are loaded from the Asset Browser

### IK Bone
Checking this box will make this bone act as an inverse kinematic bone.

### Lock Position
This option is only enabled if the bone is marked as an inverse kinematic bone. 
This locks the bones position but not it's rotation.

### Opacity
Sets the opacity of the selected sprite.

### Scale
Sets the scale of the selected sprite.

### Offset X
Sets the x offset of the selected sprite relative to the bone. 

### Offset Y
Sets the y offset of the selected sprite relative to the bone

### Angle
Sets the angle of the selected sprite.

### Insert Key Frame
Inserts a key frame at the current frame in the timeline. 
The keyframe will save the bones current position and rotation. 

## 3. Asset Browser

![Asset Browser](https://raw.githubusercontent.com/EarringPranksStudios/Tangent/main/Media/Screenshots/AssetManagerView.png?token=ACC5YMYPVZYVQLZAYRP4SOC75DORW)

Sprites are loaded here. In order to load a sprite right click the control and select either
"Import" to import a selection of images
"Import Folder" to import a folder and it's contents

## 4 Timeline
The timeline 

## 5. Bone Hierarchy 

## 6. Sprite Order