Tiers are stored in `DataModelTiers.json` in your `*/config/DeepMobEvolution` folder.

# Variables 
`tier`: The number of the tier in the order of tier progression. <br/>
`displayName`: The Name that appears ingame. <br/>
`displayColor`: The color that displayName is colored with. Refer to [this](https://www.digminecraft.com/lists/color_list_pc.php) for a full list of options. <br/>
`killMultiplier`: Optional, the amount of data gained when killing the mob. <br/>
`dataToNext`: Optional, the amount of data needed to upgrade to the next tier. <br/>
 `pristineChance`: Percent chance of gaining pristine matter when using a data model with this tier in a Simulation Chamber. <br/>
    
`trial` <br/>
`pristine`: Amount of pristine matter obtained when competing a trial of this tier. <br/>
`maxWave`: The number of waves a trial of this tier will have. <br/>
`affixes`: Number of affixes a trial of this tier will have. <br/>
`glitchChance`: Percent Chance of a glitch appearing in a wave. <br/>


# Example
```  
{
    "tier": 3,
    "displayName": "Hyper",
    "displayColor": "red",
    "killMultiplier": 18,
    "dataToNext": 1000,
    "pristineChance": 50,
    "trial": {
      "pristine": 26,
      "maxWave": 7,
      "affixes": 3,
      "glitchChance": 11
    }
  },
```
<p align="center">
  <img align="center" src="https://user-images.githubusercontent.com/70342772/207747829-280931a3-e7dc-45c8-8c3e-d15dda593341.png" alt="image of above's result">
<p align="center">
  <img align="center" src="https://user-images.githubusercontent.com/70342772/207747850-989a3e28-7e45-4f2b-9098-b0a19a998114.png" alt="image of above's result">