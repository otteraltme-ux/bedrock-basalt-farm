# Minecraft Bedrock - Simple AFK Auto Basalt Farm

A simple automatic basalt farm that works on Minecraft Bedrock Edition.

## How the farm works
Lava + Blue Ice + Soul Soil generates basalt.  
Pistons push the basalt and hoppers collect it into chests.

## Method 1: Run commands one by one (Most Reliable)

Stand where you want the farm and run these commands **one by one** in chat (Creative mode + cheats enabled):

```
/fill ~-3 ~-1 ~-2 ~4 ~-1 ~3 cobblestone
/fill ~-2 ~-1 ~-1 ~3 ~-1 ~2 hopper
/setblock ~ ~ ~ soul_soil
/setblock ~1 ~ ~ blue_ice
/setblock ~ ~1 ~ lava
/setblock ~-1 ~ ~ sticky_piston
/setblock ~-1 ~1 ~ sticky_piston
/setblock ~-2 ~ ~ observer
/setblock ~-2 ~1 ~ observer
/setblock ~-3 ~ ~ observer
/setblock ~-4 ~ ~ observer
/setblock ~-3 ~1 ~ redstone_block
/setblock ~-1 ~-1 ~-2 chest
/setblock ~0 ~-1 ~-2 chest
```

After running the commands, **manually rotate** the sticky pistons and observers so they face the soul soil (usually east).

## Method 2: Command Block Chain

1. Place one **Impulse** command block.
2. Place several **Chain** command blocks in a line after it.
3. Set all Chain blocks to **Always Active** + **Unconditional**.
4. Paste the commands from Method 1 into the blocks in order.
5. Put a button on the first block and press it.

## Tips
- Stand near the farm so the chunks stay loaded (AFKable while you are nearby).
- You can expand it by adding more generators next to each other for higher rates.
- Replace the simple clock with a better hopper clock for more consistent speed if needed.

## Notes
This is a basic starter farm. For very high rates (tens of thousands per hour) you will need more advanced multi-generator designs with better collection systems.
