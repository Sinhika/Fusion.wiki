## Crafting the Fusion Furnace

<img src="https://raw.githubusercontent.com/Sinhika/Fusion/1.17/images/fusion_furnace_recipe.png" alt="Fusion Furnace Recipe" width="300">

1 furnace + 2 coal + 2 iron + 4 brick blocks -> 1 fusion furnace.

Fusion furnaces take the same fuel that vanilla furnaces do, but cook slower (600 ticks per operation, rather than 200), so they consume more fuel. 

## Fusion Furnace Recipes

Fusion furnace recipes have the general form of:
```
              [catalyst]
                  V  
    [input1]->[output]<-[input2]

               [fuel]
```
For example, the steel nugget & chunk recipes:
<table>  
<tr><td>coal/charcoal + iron + coal/charcoal(C) => steel nugget</td>
<td rowspan="3"><img src="https://raw.githubusercontent.com/Sinhika/Fusion/1.17/images/steel_alloy_recipes.png" height="600"></td></tr>
<tr><td>coal/charcoal + iron + gunpowder(C) => medium steel chunk</td></tr>
<tr><td>coal/charcoal + iron + redstone(C) => large steel chunk</td></tr>
</table>

Shorthand representation for the above recipes would be:

 coals + iron ingot + coals/gunpowder/redstone (S/M/L) => steel nugget/medium chunk/large chunk.  
or just:  
 coals + iron ingot + coals/gunpowder/redstone (C) => steel (S/M/L).  

### Concise Fusion Alloy Recipe List

 * Steel: coals + iron ingot + coals/gunpowder/redstone (C) => steel (S/M/L)
 * Bronze: copper ingot + tin ingot + bone meal/gunpowder/redstone dust(C) => bronze (S/M/L)
 * Thyrium: mythril ingot + adamantium ingot + redstone dust/lapis lazuli/glowstone dust(C) => thyrium (S/M/L)
 * Sinisite: mythril ingot + onyx gem + glowstone dust/blaze powder/ghast tear(C) => sinisite (S/M/L)
 * [Fusion Recycling](https://github.com/Sinhika/Fusion/wiki/Simple-Fusion-Recycling)


## Crafting Chunks

Large chunks can be smelted like raw metal to form metal ingots. (Unlike raw metal, you cannot make storage blocks out of them, yet.)
Nuggets and medium chunks have to be crafted together into large chunks; they cannot be smelted.

<table>
<tr><td>
<ul>
 <li>2 medium chunks + 1 nugget -> 1 large chunk<br>
 <li>5 nuggets + 1 medium chunk -> 1 large chunk<br>
 <li>1 large chunk -> 2 medium chunks  (yes, this is a lossy conversion; intentionally so)<br>
 <li>4 nuggets -> 1 medium chunk
 <li>9 nuggets -> 1 ingot (as per vanilla).
</ul>
</td>
<td> <img src="https://raw.githubusercontent.com/Sinhika/Fusion/1.17/images/chunk_crafting.png" alt="Crafting Chunks" height=600> </td></tr>
</table>

## Fusion Furnace Automation Notes

 * Top: inserts into catalyst slot
 * Bottom: extracts from output slot
 * Back, Front: inserts into fuel slot.
 * Left: inserts into left input slot
 * Right: inserts into right input slot

