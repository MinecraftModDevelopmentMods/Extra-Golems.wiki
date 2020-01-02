# Golem Stats
The config file included in this mod is very powerful! It is possible to customize each golem's spawn permissions, health, and attack strength. An example entry may look like this:
```
[golem_bookshelf]
	#Range: 1.0 ~ 999.0
	attack = 1.5
	#Range: 1.0 ~ 999.0
	health = 28.0
	#Disables in-world building of the golem.
	enabled = true

	[golem_bookshelf.specials]
		#Whether this golem can give itself potion effects
		"Allow Special: Potion Effects" = true
```
Or in older versions:
```
bookshelf_golem {
  # Whether the Bookshelf Golem can be built [default: true]
  B:"Allow Golem"=true

  # Whether this golem can give itself potion effects [default: true]
  B:"Allow Special: Potion Effects"=true

  # Base attack damage dealt by this golem [range: 0.0 ~ 300.0, default: 1.5]
  S:"Golem Attack"=1.5

  # Max health for this golem [range: 0.0 ~ 999.0, default: 28.0]
  S:"Golem Health"=28.0
}
```

# Special Abilities
Many of the golems have special abilities that can be turned on or off. Some examples include:

* Coral Golem: adjust how long it takes to "dry out"
* Ice Golem: adjust range of "freezing" effect
* Endstone Golem: turn on/off taking damage from water
* Redstone Golem: adjust redstone power level (0 ~ 15)
* Slimy Golem: adjust knockback power
* Straw Golem: adjust how frequently to boost crops
* Sponge Golem: adjust range and frequency of water-soaking

# General Options
Other config options include the following:

* Golems can attack players (_on by default_)
* Golems can be built using regular pumpkins (_off by default_)
* Giving golems their building block will heal them (_on by default_)
* Color/type of some golems is changed upon interaction (_off by default_)
* Use Ore-Dict to build golems (_on by default_)

Note that some of these options are only available for specific versions of Extra Golems.