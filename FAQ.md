### Why can I only edit the controls?
This is a temporary solution to maintain the procedural logic of each asset and thus avoid many objects visible in your scene. In the future, some simple buttons will be displayed to convert your procedural objects into non-procedural ones, they will be bake geometry and bake materials


However, if you still want to see all the objects behind the asset, you can display it via the outliner. Hold shift and press the following buttons

![](https://user-images.githubusercontent.com/80597696/116269834-ea9a3c00-a754-11eb-8d6b-8e4527957f06.png)

### How do I edit the nodes and meshes of the instantiated assets? 
The objects behind each asset are still linked to the main file, an external file in the same folder where the addon was installed. Therefore, you have two ways to make specific modifications to meshes or materials
1. Editing the asset file and then return to your scene
1. Convert meshes and/or materials into local data-block, for this option, follow the steps below 
* [Display the meshes](https://github.com/stormteller3d/stormasset/wiki/_new#why-can-i-only-edit-the-controls)
* Unlink the meshes through Object Data Properties and Material Properties

![](https://user-images.githubusercontent.com/80597696/116273845-7d88a580-a758-11eb-8ac9-979d1d1b1723.png)