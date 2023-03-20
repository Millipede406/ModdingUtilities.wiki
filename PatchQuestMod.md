# Important
 * Using OnInitializeMelon() without placing `base.OnInitializeMelon()` can cause your mod to not load properly
 * Using OnUpdate() can cause many features to not work properly. Use Update() instead.

# What Everything Does
the PatchQuestMod class gives you many extra methods that you can use to make your mod. Here's what they all do:

## public virtual void Update()
Called every frame, except during the loading screen at the start of the game, because doing a lot of things then can cause crashes. Also I don't see why you'd need to use OnUpdate(), but if you _really_ need to, just run base.OnUpdate() at the start\

## public virtual void MainUpdate()
Called every frame during the main game, while in your base camp or during a quest

## public virtual void BaseCampUpdate()
Called every frame while in your base camp

## public virtual void QuestUpdate()
Called every frame while on a quest