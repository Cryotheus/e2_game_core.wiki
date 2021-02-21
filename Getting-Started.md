# Foreword
This short "guide" assumes you are proficient in using Expression 2. At the bottom you can find a link to Cryotheum's version of the script.
# Opening a Game
First off, create an `if (first()) {}` block in your script. You'll need this to run some initial set up functions, mainly being `gameClose`, `gameOpen`, and `gameTitle`.
```
@name One In The Crossbow

if (first())
{
    gameClose()
    gameOpen()
    gameTitle("One In The Crossbow")
}
```
* `gameClose`: Closes any open game.
* `gameOpen`: Opens a game using this chip. You can only have one game open at a time.
* `gameTitle`: Set the game's title. The game's title will be seen in the browser and the game bar.

This already makes your game visible in the game browser, but players will not be able to join it yet. For that, you will need to either invite them with `gameRequest` or make the game joinable from the browser with `gameSetJoinable`.
Put any settings, tags, and toggles you want after `gameOpen`.

Here's some addition settings you can try out:
* `gameSetDefaultHealth`: Sets the amount of health players who join or respawn will have.
* `gameDescription`: Set the description of the game, this is shown in the game browser and can contain a LOT of text, but has a long cool down before the next usage.
* `gameTagAdd`: Add a tag based off the available enumerations. The enumerations start with `_GAMETAG`; an example would be `_GAMETAG_FAST`

Here's what I'll be using for the initial setup for my game:
```
@name One In The Crossbow

if (first())
{
    MaxFrags = 10
    
    gameOpen()
    gameEnableFallDamage(0)
    gameEnableSuicide(0)
    gameSetDefaultArmor(0)
    gameSetDefaultHealth(20)
    gameSetDefaultMaxHealth(20)
    gameSetDefaultRunSpeed(300)
    gameSetDefaultRespawnMode(_GAMERESPAWNMODE_INSTANT)
    gameSetDescription("A remake of \"One in the Chamber\" using crossbows. Killing an enemy gives you an additional shot, first one to " + MaxFrags + " kills wins.")
    gameSetJoinable(1)
    gameSetTitle("One In The Crossbow")
}
```
Now players can join your game through the game browser. Players won't be able to do much, other than spectate on what's happening outside the game.
# Making it Playable
Lets give them weapons using `gamePlayerGiveWeapon` to let them kill each other. It is best if you give them weapons after they respawn and after they join, so you'll need to know when a player joins or respawns. To do that, you can use the provided `runOn` and `Clk` functions. To keep things simple, I'll create a `playerLoadout` UDF.
```
@name One In The Crossbow

if (first())
{
    MaxFrags = 10
    
    runOnGameJoin(1)
    runOnGameRespawn(1)
	
	#give them their loadout both on join and respawn
    function void entity:playerLoadout()
    {
        This:gamePlayerGiveWeapon("weapon_crowbar")
        This:gamePlayerGiveWeapon("weapon_crossbow")
        
        This:gamePlayerGiveAmmo("XBowBolt", 1, 0)
    }
	
    gameOpen()
    gameEnableFallDamage(0)
    gameEnableSuicide(0)
    gameSetDefaultArmor(0)
    gameSetDefaultHealth(20)
    gameSetDefaultMaxHealth(20)
    gameSetDefaultRunSpeed(300)
    gameSetDefaultRespawnMode(_GAMERESPAWNMODE_INSTANT)
    gameSetDescription("A remake of \"One in the Chamber\" using crossbows. Killing an enemy gives you an additional shot, first one to " + MaxFrags + " kills wins.")
    gameSetJoinable(1)
    gameSetTitle("One In The Crossbow")
}

if (gameRespawnClk())
{
    gameRespawnClk():playerLoadout()
}
elseif (gameJoinClk())
{
    gameJoinClk():playerLoadout()
}
```
Now players can join our game, get weapons, and kill each other. Although, they only have one shot and can't suicide to get more ammo.  
To follow the theme of "One in the Chamber", when a player kills someone we need to give them an additional shot.
```
@name One In The Crossbow

if (first())
{
    MaxFrags = 10
    
    runOnGameDeath(1)
    runOnGameJoin(1)
    runOnGameRespawn(1)
	
	#give them their loadout both on join and respawn
    function void entity:playerLoadout()
    {
        This:gamePlayerGiveWeapon("weapon_crowbar")
        This:gamePlayerGiveWeapon("weapon_crossbow")
        
        This:gamePlayerGiveAmmo("XBowBolt", 1, 0)
    }
	
    gameOpen()
    gameEnableFallDamage(0)
    gameEnableSuicide(0)
    gameSetDefaultArmor(0)
    gameSetDefaultHealth(20)
    gameSetDefaultMaxHealth(20)
    gameSetDefaultRunSpeed(300)
    gameSetDefaultRespawnMode(_GAMERESPAWNMODE_INSTANT)
    gameSetDescription("A remake of \"One in the Chamber\" using crossbows. Killing an enemy gives you an additional shot, first one to " + MaxFrags + " kills wins.")
    gameSetJoinable(1)
    gameSetTitle("One In The Crossbow")
}

if (gameDeathClk())
{
    local Weapon = gameDeathAttacker():weapon("weapon_crossbow")
    
    Weapon:gamePlayerSetClip1(Weapon:clip1() + 1)
}
elseif (gameRespawnClk())
{
    gameRespawnClk():playerLoadout()
}
elseif (gameJoinClk())
{
    gameJoinClk():playerLoadout()
}
```
And just like that, we have a functional game. However, it could use some improvement. You can find the full version [here](https://github.com/Cryotheus/e2_game_core/blob/master/wiki/one_in_the_crossbow.txt).