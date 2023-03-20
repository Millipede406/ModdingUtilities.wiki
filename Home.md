Welcome to the ModdingUtilities wiki!

# Setting up ModdingUtilities with your project
In order to start using ModdingUtilities, you will need to download the latest version. You can put this in some location in your mod's files, or you can just leave it in your downloads folder or something, but you will be required to add it as a project reference, in a similar way you did to set up your project in the first place when you added all the assemblies. 
# Implementing ModdingUtilities into your mod
ModdingUtilities works very simply, all you need to do is to derive your main mod class from `ModdingUtilities.PatchQuestMod`instead of `MelonLoader.MelonMod`. PatchQuestMod itself derives from `MelonLoader.MelonMod`, so you won't need to change that much inside your project.

You will need to make sure of 2 things, and this is very important:
* Make sure that you replace your OnUpdate() method with either Update() or MainUpdate(). If you use OnUpdate() it can break many features.
* This is the most important: **do not use OnInitializeMelon() without calling base.OnInitializeMelon() at the very start of the method OR YOUR MOD WILL NOT LOAD**

***

Now that you've done that, you can begin using ModdingUtilities. To get started, I'd recommend learning about what features you have available in the [PatchQuestMod](https://github.com/Millipede406/ModdingUtilities/wiki/PatchQuestMod) class.