# biome and subbiome

## decorations

For each block on the surface, evaluate **decoration.prob** to add a block.

Example : 

```
<decoration type="block" blockname="cntBirdnest" prob ="0.0007"/>
```

0.07 % to get a bird nest on each block on the surface.

Example : 

```
<decorations>
    <decoration type="block" blockname="cntBirdnest" prob ="0.5"/>
    <decoration type="block" blockname="cntBirdnest" prob ="0.5"/>
</decorations>
```

It seems to be : 50 % chance to get a bird nest, then 50 % again, then nothing otherwise.

# subbiome

- **prob** : ?

# Testing biomes.xml in game

1. Start 7d2d
2. Create new game
3. World : New random world
4. Advanced Generation
5. Select minimum size
6. Click button
7. Wait and click back
8. Start

You don't need to restart the game to apply file modifications.

## Test 1

```
	<biome name="snow" biomemapcolor="#FFFFFF">
		<subbiome prob="0.5"> <!-- Ore Sub Biome: potassiumNitrate -->
			<layers>
				<layer depth="3" blockname="terrSnow"/>
				<resource blockname="terrOreGravelPlusPotassium" prob="0.071" rwgGenerationType="all"/>
				<layer depth="2" blockname="terrDirt">
					<resource blockname="terrOreGravelPlusPotassium" prob="0.321" rwgGenerationType="all"/>
				</layer>
				<layer depth="1" blockname="terrStone">
					<resource blockname="terrOreGravelPlusPotassium" prob="0.4130" rwgGenerationType="all"/>
				</layer>
				<layer depth="*" blockname="terrStone">
					<resource blockname="terrOrePotassiumNitrate" prob="0.3100" rwgGenerationType="all"/> <resource blockname="terrOreGravelPlusPotassium" prob="0.4130" rwgGenerationType="all"/> </layer> <layer depth="1" blockname="terrStone"/>
				<layer depth="3" blockname="terrBedrock"/>
			</layers>
			<decorations>
				<decoration type="block" blockname="treeStump" prob ="1" rotatemax="7"/>
			</decorations>
		</subbiome>
```

Printscreen 09/06/2019 16:35