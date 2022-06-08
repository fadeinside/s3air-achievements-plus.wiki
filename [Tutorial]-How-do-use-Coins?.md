## Synopsis

* What are Coins and how do I get it?
* How can I get the Coins value?
* How do I withdraw a certain Coins value?
* Conclusion

# What are Coins and how do I get it?

Coins is a reward currency inspired by the Sonic Origins game collection for completing achievements. You get them with a range of 5 Coins to 50 Coins depending on the achievement rating.

# Two Paths

Depending on whether your mod is made specifically for Achievements Plus, which is a necessary dependency, or whether your mod should work without it, there are 2 different ways to work with data.

1. If your mod is specifically maded for use with Achievements Plus, then you won't need to create new script function.
2. If your mod should work independently of Achievements Plus.

# Path 1:

## How can I get the Coins value?

Use `achievementsplus.sharedMemory.coinsSaved` or `u32[0x851300]`. This is the define/address where the stored Coins value from Persistent data is stored. Achievements Plus has already loaded this data to Shared Memory, so no action is required on your part in this direction.

Example of use:
```
u64 tempValue0 = stringformat("I'm have %d Coins.", achievementsplus.sharedMemory.coinsSaved)
debugLog(tempValue0)
```

## How do I withdraw a certain Coins value?

Use the ready-made in Achievements Plus function `AchievementsPlus.RewardsManager.paidCoins(u32 value)`.

Example of use: 
```
if (control.pad1.pressed & CONTROL_START)
{
	AchievementsPlus.RewardsManager.paidCoins(10)
}
```

This withdraw 10 Coins from the Shared Memory value, and store it in Persistent Data. Make sure you use this function correctly and in the right place, otherwise you risk yourself and the rest of your mod users losing their Coins forever.

# Path 2:

## How can I get the Coins value?

Since your mod should work without the need for constantly active Achievements Plus, you will need to load the saved data from Persistent Data into Shared Memory yourself.

You can create a `define` pair to use instead of addresses:
```
define u32 myAwesomeMod.sharedMemory.coinsAddress	= 0x851300	// This is the address where the stored Coins value from Persistent Data is stored. Don't change it!
define u32 myAwesomeMod.sharedMemory.coinsSaved	= u32[myAwesomeMod.sharedMemory.coinsAddress] 
```

Now let's load the saved Coins value from Persistent Data into Shared Memory:

```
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

## How do I withdraw a certain Coins value?

You will need to add one function to your mod, to simplify the work and avoid some errors. Use your new `defines` here.

```
// Pays the specified Coins value from Shared Memory and stores the new value in Persistent Data.
function void myAwesomeMod.RewardsManager.paidCoins(u32 value)
{
	u32 tempValue0 = myAwesomeMod.sharedMemory.coinsSaved
	bool tempValue1 = (tempValue0 - value) >= 65535
	bool tempValue2 = (tempValue0 - value) <= 0x00
	
	if (tempValue1 || tempValue2)
	{
		assert(false, "(201) An unexpected error has occurred. Read the documentation for using Coins.")
		return
	}
	
	achievementsplus.sharedMemory.coinsSaved -= value
	System.savePersistentData(myAwesomeMod.sharedMemory.coinsAddress, "AchievementsPlus_CoinsSaved", 0x04)
}
```

You can now use your new feature to withdraw the Coins value

Example of use: 
```
if (control.pad1.pressed & CONTROL_START)
{
	myAwesomeMod.RewardsManager.paidCoins(10)
}
```

This withdraw 10 Coins from the Shared Memory value, and store it in Persistent Data. Make sure you use this function correctly and in the right place, otherwise you risk yourself and the rest of your mod users losing their Coins forever.

# Conclusion

Coins is a simple currency system for completing achievements. You can use it anywhere and anytime. Add unlockable items unlocked with Coins, or create in-game stores with Coins. So many crazy ideas and possibilities. I think it's quite fun and can diversify your gameplay in the game.

I hope this tutorial turned out to be useful for you. Of course, this does not reveal all the possibilities in using Coins, but it definitely gives you the minimum base on which you can build for the development of your ideas. Good luck!