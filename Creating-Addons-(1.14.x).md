# Setup
Add the maven to your `build.gradle`:
```
maven {
        name 'MMD'
        url 'https://maven.mcmoddev.com/'
    }
```
Locate the file you want to use, typically the most recently released build. Add it as a dependency using something like the following:
```
TO DO
```

# How to add a golem
1) **Make a class that inherits from one of the base classes.** _If the Golem will have no special abilities, skip this step and use `GenericGolem.class` for further steps_

	a) Inherit from one of these classes:

	  * `GolemBase` is used for all golems that do not need any of the other subclass features

	  * `GolemMultiTextured` is used for golems that have a variety of textures that (usually) do not affect behavior

	  * `GolemColorized` and `GolemMultiColorized` are used for golems that have grayscale textures that are re-colored in code

	  * `EndstoneGolem` and `TNTGolem` have extra-flexible constructors for easy reuse

	b) Add any special behavior

	  * To place plants (mushrooms, ferns, etc.), add the `PlaceBlocksGoal`

	  * To provide light or redstone power, add the `PlaceUtilityBlockGoal`. Note that you will need to override `#isProvidingLight` or `#isProvidingPower` for this to work

	  * Most other behavior can be added by making a custom Goal or by overriding methods that handle attack, living tick, death, etc.

2) **Make a texture for the golem and save it as `src/main/resources/assets/MODID/textures/entity/NAME.png`**

	a) `MODID` is the mod id

	b) `NAME` is the registered name of the golem, eg `golem_example`

3) **Register a `GolemContainer` to the `GolemRegistrar`**

	a) This is done by handling the `GolemRegistrarEvent` (fired after other golems have been registered)

	b) Create a `GolemContainer` using the `GolemContainer.Builder`

	  * The `Builder` requires a unique name for the golem, a base class (either the one created in Step 1 or `GenericGolem.class`), and an `IFactory` created by the syntax `ExampleGolem::new`

	  * **Specify the mod id as the FIRST call in the method chain.** Otherwise it will default to "golems"

	  * All other options have default values, but in almost every case, you will call methods to set attack power and health. Many golems also specify move speed and knockback resistance

	  * If the golem is not multi-textured, set the texture location using `#setTexture` (or call `#basicTexture` to automatically register a location based on mod id and golem name)

	  * Add all valid building blocks using a hard-coded `Block` array and/or a `Tag<Block>` reference

	  * Add any special config options using `GolemSpecialContainer` or one of the `#addSpecial` helper methods

	  * Add any descriptions that will show up in the Golem Book or Hwyla using `GolemDescription`. If the `GolemDescription` depends on a config value, it may be conveniently added at the same time as the config option in `#addSpecial`

	  * Call all other customization methods, such as setting immune to fire, setting a custom sound, specifying swimming ability, enabling fall damage, etc.

	  * After setting all desired values, call `#build` and pass the result to `GolemRegistrar#registerGolem`

4) Add the golem's name to as many `*.json` language files as possible in `src/main/resources/assets/[modid]/lang/`

5) Test, debug, and enjoy!
