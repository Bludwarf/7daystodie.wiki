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