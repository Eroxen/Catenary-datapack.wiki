<p align="center">
<img src="https://github.com/Eroxen/Catenary-datapack/blob/wiki_assets/img/trial_chambres.png?raw=true" alt="Trial Chambres" width="1000"/>
</p>

# Catenary
Welcome to the Catenary wiki! This wiki will hopefully explain everything you need to know about this datapack for Minecraft 1.21.6-1.21.8. For documentation about the older version of the datapack, you can look at [[📜 Docs for 1.21.4]] or [[📜 Docs for 1.20.4 and below]].

Catenary is a datapack that adds decorative [catenaries](https://en.wikipedia.org/wiki/Catenary) to Minecraft. You can place a catenary using custom Firework Rocket items, which lets you place the anchor points off the block grid for extra customisation. Once placed, you can also ride the catenary like a zipline.

# Crafting Catenaries
<p align="center">
<img src="https://github.com/Eroxen/Catenary-datapack/blob/wiki_assets/recipes/catenaring_table.png?raw=true" alt="Catenaring Table recipe" width="400"/>
</p>
Catenaries are created in a Catenaring Table, which can be crafted using 2 planks and 2 chains. Once placed, you can right-click the Catenaring Table to open its GUI. The GUI has 3 slots where you can input materials. The first slot accepts a material for the rope of the catenary, which is any of the items shown in the image below. The button to the left controls how much the catenary curves.

The other 2 slots are for decoration materials. These are optional, and you can also just use the first slot while leaving the second slot empty. Materials placed here will be placed hanging below the catenary's rope. They can also give off block light. You can mix different decorations in the two slots to have them alternating. The button to the left controls how much space there is between the decorations.

There is a special type of decoration called the "spelling", which can be crafted by placing any type of sign in the first decoration slot. If you do this, the second slot can no longer accept other decoration materials, but instead it will accept a material to set the "font". A spelling spells out whatever text you name the item in an Anvil using player heads. The "font" changes the textures of those player heads.

***

<p align="center">
<img src="https://github.com/Eroxen/Catenary-datapack/blob/wiki_assets/img/catenaring_table_normal.png?raw=true" alt="Catenaring Table GUI" width="800"/>
</p>

<p align="center">
<img src="https://github.com/Eroxen/Catenary-datapack/blob/wiki_assets/img/catenaring_table_spelling.png?raw=true" alt="Catenaring Table GUI" width="800"/>
</p>

<p align="center">
<img src="https://github.com/Eroxen/Catenary-datapack/blob/wiki_assets/recipes/paper_lanterns.png?raw=true" alt="Paper Lanterns recipe" width="400"/>
</p>

# Placing and breaking catenaries
To place a catenary, right-click the catenary item onto a block. This will select the clicked location as one of the end points of the catenary, and you will see colourful particles moving from your cursor to that location. If you place the catenary item again in a different spot, a catenary will be created between the two spots. There is a minimum and maximum distance between the two points which can be changed in the config.

Once you place a catenary, it will have two thick endpoints. These points can be clicked to interact with the catenary. If you right-click one of these endpoints with a new catenary item, you can select it as one of the endpoints for the new catenary. This means you can connect multiple catenaries to the same endpoint.

Left-clicking on either of the endpoints will break the catenary, giving you back the item you used to place it. If you want to prevent accidental breakage, you can wax a catenary by right-clicking with a honeycomb. Right-clicking with any axe undoes the waxing, allowing the catenary to be broken again.

# Ziplines
If you right-click an endpoint with a bow, you can ride the catenary like a zipline. The zipline mechanic uses realistic physics like acceleration and drag, so you can't just zip upwards against gravity. If you reach the end of one catenary and there is another catenary connected to the endpoint, you will continue ziplining on the new catenary. This will preserve your momentum.

There are two craftable items that make ziplines even more interesting:
### Zipline Mount Pad
<p align="center">
<img src="https://github.com/Eroxen/Catenary-datapack/blob/wiki_assets/recipes/zipline_mount_pad.png?raw=true" alt="Paper Lanterns recipe" width="400"/>
</p>
The Zipline Mount Pad is a placeable block that looks like a pressure plate. When an entity steps on it, it will try to begin riding a nearby zipline without needing to click with a bow ("nearby" here means the nearest endpoint within 3 blocks, centered 2 blocks above the pad). Even non-player mobs can now ride ziplines!

### Zipline Lift Upgrade
<p align="center">
<img src="https://github.com/Eroxen/Catenary-datapack/blob/wiki_assets/recipes/zipline_lift_upgrade.png?raw=true" alt="Paper Lanterns recipe" width="400"/>
</p>
The Zipline Lift Upgrade can be applied by right-clicking on both end points of a catenary. Doing so will turn the catenary into a one-way street: you can now only move from the point you clicked first to the point you clicked last. You will also move at a fixed speed of 6 blocks per second, even against gravity! This essentially allows you to use ziplines as a lift.