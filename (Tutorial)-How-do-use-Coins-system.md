# Content:

* [What are Coins and how do I get it?](#what-are-coins-and-how-do-i-get-it?)  
* [Two options](#two-options)
* [Option 1:](#option-1)
	* [Load Coins data to Shared Memory:](#load-coins-data-to-shared-memory)
	* [Coins withdrawal function:](#coins-withdrawal-function)
* [Option 2:](#option-2)
	* [Load Coins data to Shared Memory:](#load-coins-data-to-shared-memory-1)
	* [Coins withdrawal function:](#coins-withdrawal-function-1)
* [Conclusion](#conclusion)

# What are Coins and how do I get it?

Coins is a reward currency inspired by the *Sonic Origins* game collection for completing achievements. You get them with a range of 2 Coins to 20 Coins depending on the achievement rating.

# Two options

This tutorial considers the possibility of using the Coins system without the need for Achievements Plus activity. Therefore, there are 2 options here for how you can use the Coins functions in your mods.

Follow one of the options offered here.

Option 1: Your mod was specifically developed for Achievements Plus, and is dependent on it. In this case, you will not need to create new functions in your mod to use Coins system.

Option 2: Your mod is considering using Coins without active Achievements Plus. In this case, you will need to personally load the Coins data to Shared Memory and add interaction functions with Coins.

# Option 1:

## Load Coins data to Shared Memory:

Use `achievementsplus.sharedMemory.coinsSaved` or `u32[0x851300]`. This is the define/address where the stored Coins value from Persistent data is stored. Achievements Plus has already loaded this data to Shared Memory, so no action is required from your side.

Example of using:

```js
#if ACHIEVEMENTS_PLUS_ACTIVE
u64 tempValue0 = stringformat("I'm have %d Coins.", achievementsplus.sharedMemory.coinsSaved)
debugLog(tempValue0)
#endif
```

## Coins withdrawal function:

Use the ready-made in Achievements Plus function `AchievementsPlus.RewardsManager.paidCoins(u32 value)`.

Example of use:

```js
if (control.pad1.pressed & CONTROL_START)
{
#if ACHIEVEMENTS_PLUS_ACTIVE
	// This will withdraw 10 Coins from your account
	AchievementsPlus.RewardsManager.paidCoins(10)
#endif
}
```

This withdraw 10 Coins from the Shared Memory value, and store it in Persistent Data. Make sure you use this function correctly and in the right place, otherwise you risk yourself and the rest of your mod users losing their Coins forever.

# Option 2:

## Load Coins data to Shared Memory:

Since your mod should work without the need for constantly active Achievements Plus, you will need to load the saved data from Persistent Data into Shared Memory yourself.

You can create a `define` pair to use instead of addresses:

```js
define u32 myAwesomeMod.sharedMemory.coinsAddress	= 0x851300	// This is the address where the stored Coins value from Persistent Data is stored. Don't change it!
define u32 myAwesomeMod.sharedMemory.coinsSaved	= u32[myAwesomeMod.sharedMemory.coinsAddress] 
```

Now let's load the saved Coins value from Persistent Data into Shared Memory:

```js
//@ Function taken from sonic3air_dev/scripts/standalone/enginecallbacks.lemon
function void Init()
{
	// Loads data stored in Persistent Data into Shared Memory
	System.loadPersistentData(myAwesomeMod.sharedMemory.coinsAddress, "AchievementsPlus_CoinsSaved", 0x04)
	
	// Call the base function
	base.Init()
}
```

The `Init()` function is triggered when the game starts, and in some other infrequent cases.
Since the data is now loaded into Shared memory, we can see the Coins saved value.

Example of use:

```
u64 tempValue0 = stringformat("I'm have %d Coins.", myAwesomeMod.sharedMemory.coinsSaved)
debugLog(tempValue0)
```

## Coins withdrawal function:

You will need to add one function to your mod, to simplify the work and avoid some errors. Use your new `defines` here.

```js

// Pays the specified Coins value from Shared Memory and stores the new value in Persistent Data.
function bool myAwesomeMod.RewardsManager.paidCoins(u16 value)
{
	// Prefer to use the Achievements Plus function when it is active
#if ACHIEVEMENTS_PLUS_ACTIVE
	AchievementsPlus.RewardsManager.paidCoins(value)
	return AchievementsPlus.RewardsManager.paidCoins(value)
#endif
	
	u32 tempValue0 = myAwesomeMod.sharedMemory.coinsSaved
	u16 tempValue1 = abs(value)
	
	bool tempValue2 = (tempValue0 - tempValue1) >= 65535
	bool tempValue3 = (tempValue0 - tempValue1) <= 0x00
	
	if (tempValue2 || tempValue3)
	{
		assert(false, "(201) An unexpected error has occurred. Read the documentation for using Coins.")
		return false
	}
	
	myAwesomeMod.sharedMemory.coinsSaved -= tempValue1
	System.savePersistentData(myAwesomeMod.sharedMemory.coinsAddress, "AchievementsPlus_CoinsSaved", 0x04)
	return true
}
```

You can now use your new feature to withdraw the Coins value

Example of use: 

```js
if (control.pad1.pressed & CONTROL_START)
{
	// This will withdraw 10 Coins from your account
	myAwesomeMod.RewardsManager.paidCoins(10)
}
```

This withdraw 10 Coins from the Shared Memory value, and store it in Persistent Data. Make sure you use this function correctly and in the right place, otherwise you risk yourself and the rest of your mod users losing their Coins forever.

# Conclusion

Coins is a simple currency system for completing achievements. You can use it anywhere and anytime. Add unlockable items unlocked with Coins, or create in-game stores with Coins. So many crazy ideas and possibilities. I think it's quite fun and can diversify your gameplay in the game.

I hope this tutorial turned out to be useful for you. Of course, this does not reveal all the possibilities in using Coins, but it definitely gives you the minimum base on which you can build for the development of your ideas. Good luck! 