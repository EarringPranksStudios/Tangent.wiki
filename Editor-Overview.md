
After loading a project you will be presented with this view. 

![editor](https://github.com/EarringPranksStudios/Tangent/blob/main/Media/Screenshots/fulleditorview.png)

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

**For more information on bones [click here](https://github.com/EarringPranksStudios/Tangent/wiki/Bones)**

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

![Inspector](https://github.com/EarringPranksStudios/Tangent/blob/main/Media/Screenshots/inspector.png)

The inspector is where you can set the properties for a selected bone.

For more information [click here](https://github.com/EarringPranksStudios/Tangent/wiki/Inspector)
As a note, any button with the key icon next to it can be added as a key frame. 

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

### Position
Inserts a key frame for the bone's position

### Rotation
Inserts a key frame for the bone's rotation

### Position + Rotation
Inserts a key frame at the current frame in the timeline. 
The keyframe will save the bones current position and rotation. 

## 3. Asset Browser

![Asset Browser](https://raw.githubusercontent.com/EarringPranksStudios/Tangent/main/Media/Screenshots/AssetManagerView.png?token=ACC5YMYPVZYVQLZAYRP4SOC75DORW)

Sprites are loaded here. In order to load a sprite right click the control and select either
"Import" to import a selection of images
"Import Folder" to import a folder and it's contents

## 4 Timeline
![Timeline](https://raw.githubusercontent.com/EarringPranksStudios/Tangent/main/Media/Screenshots/Timeline.png?token=ACC5YM5AJHRAS7WJGAWMWXC75DRHS)
The timeline allows you to pause, play, step forward and step backwards animations. 
the timeline also shows you each bone's name and the key frames that are set to them 

To delete a key frame simply right click and click delete. 


### Timeline controls

![timeline controls](https://raw.githubusercontent.com/EarringPranksStudios/Tangent/main/Media/Screenshots/timeline%20controls.png?token=ACC5YM56ZNYAC6OQXEQSDYC75DSEY)

Going from left to right

**Go back by one frame**

**Pause animation**

**Play animation**

**Go forward by one frame**

Below the pause button there is an indicator that shows you the current frame out of the total frames. To change the number of total frames click and edit the total frames textbox. 


## 5. Bone Hierarchy 

![Bone Hierarchy](https://github.com/EarringPranksStudios/Tangent/blob/main/Media/Screenshots/Hierachy_detailed.png)

The Bone Hierarchy visualizes the parent/child relationship between bones. You can select a bone here and it will select it in the editor as well as the timeline. 

## 6. Sprite Order

![sprite order](https://github.com/EarringPranksStudios/Tangent/blob/main/Media/Gifs/sprite%20order%20gif.gif)

The sprite order controls what order each sprite is drawn. 
This is useful for when a sprite is being drawn under another. 
To change the order simply click and drag whatever sprite you want to change the order of. 

## 6. Animations 

![animation panel](https://github.com/EarringPranksStudios/Tangent/blob/main/Media/Screenshots/AnimationsPanel_2.png)

This is where you can create additional animations for your character's rig. 

This is useful for when you need something like a separate walk and run cycle. 
