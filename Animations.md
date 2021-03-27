# Mixamo animations

Importing animations from [Mixamo](https://www.mixamo.com/#/) into the Unreal Engine can be quite a challenge. Fortunately, there is a fairly simple way to import them into the default mannequin skeletal mesh.

1. go to https://terribilisstudio.fr/?section=MC and download the converter.
2. go to [Mixamo](https://www.mixamo.com/#/), log in / sign up for free and select "Upload character". Upload "SK_Mannequin_For_Mixamo.FBX" which is located where you extracted the converter.
3. now you can select any animation and download it as fbx binary with skin and without keyframe reduction.
4. add the files to the "Initial" folder of the converter, start the converter and convert your files. 
5. Now simply drag and drop the fbx file from the "Complete" folder into the Unreal Engine, select the skeleton mesh of the default mannequin and you have successfully imported your animation.

You may need to enable "Enable root motion" (?) in your animation blueprint.