# Mixamo Animations

Importing animations from [Mixamo](https://www.mixamo.com/#/) to unreal engine can be quite challenging. Thankfully, there is a quite easy way to import them to the default mannequin skeletal mesh.

First, head over to https://terribilisstudio.fr/?section=MC and download their converter.
Next, head over to [Mixamo](https://www.mixamo.com/#/), log in / sign up for free and select 'upload character'. Upload 'SK_Mannequin_For_Mixamo.FBX', located wherever you extracted the converter.
Now you may select any animation you would like to use and download it as an fbx binary with skin and without keyframe reduction.
Add the files to the 'Initial' folder of the converter, launch the converter and convert your files. You may now simply add the fbx file from the 'Complete' folder into unreal engine via drag and drop, select the skeletal mesh of the default mannequin and you have successfully imported your animation.
You may need to 'Enable root motion' in your animation blueprint (?)