**Purpose:**

Port AOE Loot and Mail Excess from TC Custom Changes 335 to TCPP

**Issues addressed:** Fixes # : QOL Area Looting Request

**Tests performed:** (Does it build, tested in-game, etc)

Builds (VS 2022)
Runs (Win 11 Pro)

**View the Code:**


[Branch Comparison](https://github.com/MDic-s-Preservation-Archives/The-Cataclysm-Preservation-Project-Custom/compare/master...AOE-Loot-and-Mail)

[Patch Comparison](https://github.com/MDic-s-Preservation-Archives/The-Cataclysm-Preservation-Project-Custom/compare/master...AOE-Loot-and-Mail.patch)

[Diff Comparison](https://github.com/MDic-s-Preservation-Archives/The-Cataclysm-Preservation-Project-Custom/compare/master...AOE-Loot-and-Mail.diff)

# Description

This will loot all deal creatures in a radius of 30.0f. 

If the player's inventory is full, it will mail the excess item to them. 

This will only work if the player is not in a group.

# Configuration

```
###################################################################################################
#AOE Looting and Mail Excess to Player#
#######################################
#
#    AOE Looting and Mail Excess
#        Enable this if you want to enable Area of effect with looting (MOP Feature)
#        Excess items that is looted in will be mailed to the player
#
#    AOE.LOOT.enable
#         Description: Enables Module
#         Default:    0 - (Disabled)
#                     1 - (Enabled)

AOE.Loot.Enable = 0

#
################################################################################################### 
```