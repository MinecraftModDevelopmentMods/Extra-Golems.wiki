# Setup
Add the maven to your `build.gradle`:
```
maven {
        name 'MMD'
        url 'https://maven.mcmoddev.com/'
    }
```
Locate the file you want to use, typically, the most recent released build. Add it as a dependency using something like the following:
```
deobfCompile ("com.mcmoddev:ExtraGolems:1.12-7.1.7+") {
        exclude group: 'mezz.jei'
    }
```
Add any other dependencies and run the command `gradlew setupDecompWorkspace` along with any other necessary arguments (`idea`, `eclipse`, `--refresh-dependencies`, etc.)

# Adding a golem
To create a custom golem with specialized behavior, follow the steps below:

1) **Make a class that inherits from one of the base classes**

	a) Inherit from one of these classes:

	  * `GolemBase` is used for all golems that do not need any of the other subclass features

	  * `GolemMultiTextured` is used to change texture upon entity interaction.

	  * `GolemColorized` and `GolemColorizedMultiTextured` are used for grayscale->colored textures

	  * `EntityEndstoneGolem`, `EntityRedstoneGolem`, and `EntityTNTGolem` have extra-flexible constructors for easy reuse
	
	b) Inside the constructor, add a call to `#setLootTableLoc` . Alternatively you can override `#getLootTable` to return a loot table based on any conditions, but remember that these loot tables must be registered before they can be used

	c) Implement all required methods

	d) To query the `GolemConfigSet` for user-defined values, call `GolemBase.getConfig` with the golem instance. The `GolemConfigSet` will be set up in the next step

	e) Add any special behavior

	  * To place plants (mushrooms, ferns, etc.), add the `EntityAIPlaceRandomBlocksStrictly`

	  * To provide light or redstone power, add the `EntityAIUtilityBlock`. Note that you will need to override `#isProvidingLight` or `#isProvidingPower` for this to work

	  * Most other behavior can be added by making a custom AI or by overriding methods that handle attack, living tick, death, etc.

2) **Add a static `GolemConfigSet` to your config class**

	a) Initialize it with default values for health and attack strength

	b) Load any other golem-specific information from the config by adding a key to your golem class and using that key in the config

3) **Register the golem during the `RegistryEvent.Register<EntityEntry>` event**

	a) This is also a convenient time to associate the golem class and the required building blocks by making a call to `GolemLookup#addGolem`. This will ensure that the golem can actually be built when a golem head is placed

	b) Register a loot table for the golem

4) **Draw a texture for the golem, saving it as `src/main/resources/assets/[modid]/textures/entity/golem_example.png`**

	a) Replace `example` with the name that was used to register the golem

	b) If the texture is saved in another location, or if there are multiple textures that change based on some condition, the golem entity will need to override `GolemBase#getTextureType`

5) Register the render class by adding a call to one of the render registers in `com.golems.proxies.ClientProxy`. You can call `ClientProxy.registerTextured` or `ClientProxy.registerColorized`, or simply call `ClientProxy.registerEntityRender` which will register the appropriate rendering handler automatically

6) Add the golem's name to as many `*.lang` files as possible at `src/main/resources/assets/golems/lang/`

7) Test, debug, and enjoy!
