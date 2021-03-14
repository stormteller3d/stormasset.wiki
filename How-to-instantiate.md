##  Where's located
**Instatiate button** is located in: View3D > Add > Instantiate StormAsset

![Instantiate StormAsset](https://user-images.githubusercontent.com/80597696/111052682-ca7c1b00-843b-11eb-80f2-926e56a3dae3.png)
## Settings
Instantiating an asset you will see the following panel. It will show selection options for all assets found in the defined directory

![Instantiate StormAsset panel](https://user-images.githubusercontent.com/80597696/111052976-bdacf680-843e-11eb-8c73-430bd0d33d8a.png)
* _Assets_: Here you can choose which asset to use
* _Random_: Activates and deactivates the randomization of each asset
* _Seed_: Seed used to randomize assets. This value change for each time the instantiator is executed
* _Mix_: Gradual controller between the standard asset and the randomized asset
* _Copies_: How many copies must be created. There is a limit of ten copies per run, however, this value can be increased if manually entered
* _Arrays_: These checkboxes define which arrays should be used for spreading. At least one array must be selected
* _Check collision_: Remove arrays from spread solution that are very close to each other, with radius search based on the _Bounds_ option
* _Bounds_: Limit used in the _Check collision_. This value cannot remove all arrays

## Replicate and Exclude
By default, two shortcuts are installed with the addon, Replicate and Exclude. It can be changed in the preferences of the addon

### Replicate
_Default (Ctrl + D)_

Copy selected assets

### Exclude
_Default (Ctrl + X)_

Remove selected asset and relative objects
