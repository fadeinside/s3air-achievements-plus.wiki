# Synopsis:

1. [Preparation](#1-preparation)  
  1.1. [Definition of achievements](#11-definition-of-achievements)  
  1.2. [Achievements content](#12-achievements-content)
2. [Render achievements in the list](#2-render-achievements-in-the-list)
3. [Completion of the achievements](#3-completion-of-the-achievements)
4. [Conclusion](#4-conclusion)

# 1. Preparation

Add this dummy function to your mod. This function will be called every time you complete your achievements. And in order to avoid errors about a non-existent function when *Achievements Plus* is disabled, you need to add the same function that calls the base.

```js
// Sets the status to complete for the specified achievement.
function void AchievementsPlus.AchivementsManager.setAchievementComplete(u16 achievementID)
{
	// Call the base function
	if (Mods.isModActive("Achievements Plus"))
		base.AchievementsPlus.AchivementsManager.setAchievementComplete(achievementID)
}
```

# 1.1. Definition of achievements

*Achievements Plus* uses numerical IDs to identify achievements. At the moment, a range from `76` to `1024` achievement IDs is available, so use something from this range.  
The IDs of your achievements may also go out of order, but in this case you will need to change the approach to rendering such an achievement outside the ordinal number, I will explain later. In this tutorial, we will use `130` as the starting ID.

> As a name for `define`, the name of the achievement itself is often used.

```
define u16 AWESOME_ACHIEVEMENT_GET_10_RINGS	= 130
define u16 AWESOME_ACHIEVEMENT_AIZ_BIG_RING	= 131
define u16 AWESOME_ACHIEVEMENT_AIZ_MINI_BOSS	= 135
define u16 AWESOME_ACHIEVEMENT_HIDDEN_ACHIEVEMENT	= 142 
```

# 1.2. Achievements content

Let's define for our achievements such details as the name, description, and stars.  
The stars determine how difficult a given achievement is to complete. The number of stars also determines how many Coins you will receive upon completion of the achievement.

This method of determining the content of achievements is possible only for such achievements that are in numerical order (99, 100, 101, 102, 103, ect), for achievements that are outside the numerical order (105, 120, 122, ect), the content definition is performed directly in the achievement rendering function in the list.

> If your achievements use an ID out of numerical order, then you can skip this step.

```js
constant array<string> AWESOME_GET_ACHIEVEMENTS_TITLE =
{
	// The array specifies the names of the achievements.
	"Get 10 Rings",
	"Find a big ring"
}
```
```js
constant array<string> AWESOME_GET_ACHIEVEMENTS_DESCRIPTION =
{
	// The array defines a description of the achievements.
	"Get 10 Rings on Angel Island Zone Act 1.",
	"Find the big ring behind the stone in Angel Island Zone Act 1."
}
```
```js
constant array<string> AWESOME_GET_ACHIEVEMENTS_STARS =
{
	// The array determines the difficulty of reaching 5 stars.
	// - "00000" = 0 Stars
	// - "10000" = 1 Star
	// - "11111" = 5 Stars
	
	// It also depends on how many Coins you will receive upon completion of the achievement.
	// - (0 Stars = 2 Coins)
	// - (1 Stars = 4 Coins)
	// - (5 Stars = 20 Coins)
	
	// It is not necessary to use 0, the main thing is to use 1 to let script know that it is a star.
	// "" =  0 Stars
	// "1" = 1 Stars
	// "11111" = 5 Stars
	
	"00000",
	"10000"
} 
```

# 2. Render of achievements in the list

We have finished with the preparatory part of the work on creating achievements. Now let's move on to finally rendering our achievements in the list of achievements. 

Now let me explain how to render your achievements in the list of achievements. To begin with, I'll explain how to use the `array` method for achievements that go in numerical order.

```js
// Returns data to be used in the achievement list renderer.
function string AchievementsPlus.AchivementsManager.getAchievementDetail(u16 achievementID, u8 parse)
{
	// Parse:
	// - 0x00 - Achievement title
	// - 0x01 - Achievement stars
	// - 0x02 - Achievement sub-title
	// - 0x03 - Achievement description
	// - 0x04 - Achievement icon
	
	// Specify in the >= your start ID, and in the <= the end ID, which also goes in order. 
	// - Also, you can use the defines themselves, perhaps this can be convenient for someone.
	// - if (achievementID >= AWESOME_ACHIEVEMENT_GET_10_RINGS && achievementID <= AWESOME_ACHIEVEMENT_AIZ_BIG_RING)
	
	if (achievementID >= 130 && achievementID <= 131)
	{
		// We have to reset the input value here and in the rest of the arrays below the start ID, otherwise array will just get anything back.
		u16 tempValue0 = achievementID - 130
		
		if (parse == 0x00)
			return AWESOME_GET_ACHIEVEMENTS_TITLE[tempValue0]
		
		else if (parse == 0x01)
			return AWESOME_GET_ACHIEVEMENTS_STARS[tempValue0]
		
		// Array can also be used here if you want different sub-titles for your achievements.
		else if (parse == 0x02)
			return "Awesome sub-title"
		
		else if (parse == 0x03)
			return AWESOME_GET_ACHIEVEMENTS_DESCRIPTION[tempValue0]
		
		// Achievements Plus has a "menu_thumb_detailPanel_community" icon, you can use it, but you can also make your own. You can also use array here to have different icons for each of your achievements.
		else if (parse == 0x04)
			return "menu_thumb_detailPanel_community"
	}
	
	// Return the base function
	return base.AchievementsPlus.AchivementsManager.getAchievementDetail(achievementID, parse)
}
```

For achievements that use ID out of numerical order, this method is used for rendering. It differs from the previous one in that for each individual achievement you need to specify the content data separately.

```js
// Returns data to be used in the achievement list renderer.
function string AchievementsPlus.AchivementsManager.getAchievementDetail(u16 achievementID, u8 parse)
{
	if (achievementID == AWESOME_ACHIEVEMENT_AIZ_MINI_BOSS)
	{
		constant array<string> GET_DATA =
		{
			// Achievement title, Achievement stars
			"Mini-boss battle", "11000",
			// Achievement sub-title, Achievement description
			"Awesome sub-title", "Meet the first mini-boss at Angel Island Zone Act 1.",
			// Achievement icon
			"menu_thumb_detailPanel_community"
		}
		
		// Return tha data
		return GET_DATA[parse]
	}
	
	// Return the base function
	return base.AchievementsPlus.AchivementsManager.getAchievementDetail(achievementID, parse)
}
```

There is also another way that and allows you to make a secret achievement that will not be displayed in the list of achievements until you complete it. This can be useful for those who are going to do unlockable things through secret achievements.

```js
// Returns data to be used in the achievement list renderer.
function string AchievementsPlus.AchivementsManager.getAchievementDetail(u16 achievementID, u8 parse)
{
	if (achievementID == AWESOME_ACHIEVEMENT_HIDDEN_ACHIEVEMENT)
	{
		// Define the value of the Achievement 
		u32 tempValue1 = u32[0x851304 + (achievementID * 0x04)]
		// Define if the achievement is complete
		bool tempValue2 = tempValue1 == (tempValue1 | 0xa00000)
		
		if (parse == 0x00)
			return tempValue2 ? "Super Hidden Achievement" : "" // This works because the main condition for rendering achievements in the list is the presence of a title. So, if there's no title, then there's no achievement for the renderer in the list either (But you can still complete it)
		else if (parse == 0x01)
			return "111000"
		else if (parse == 0x02)
			return "Awesome sub-title"
		else if (parse == 0x03)
			return "Open Competition menu"
		else if (parse == 0x04)
			return "menu_thumb_detailPanel_community"
	}
	
	// Return the base function
	return base.AchievementsPlus.AchivementsManager.getAchievementDetail(achievementID, parse)
}
```

# 3. Completion of the achievement

We have rendered our remarkable achievements in the list. However, one more thing needs to be completed, how to let the game know when to complete your achievements.

I find the functions what I need in the *Sonic 3 A.I.R* repository script, which you can get it from [this link](https://github.com/Eukaryot/sonic3air/tree/main/Oxygen/soncthrickles/scripts).

> *Highly recommended* instead of completely copying the entire function, call the base function. This will make your mod compatible with other mods that make changes to these functions.

```js
// For ring-related achievements, I use the RenderHUD() function, although it is rather not safe, since any hud mod script above your mod can break the completing of your achievements, but, it's not a big problem just by putting your mod in priority higher.
//@ Function taken from sonic3air_dev/scripts/maingame/hud/hud.lemon
//# address-hook(0x00db44) end(0x00dbb2)
function void RenderHUD()
{
	if (ring_counter >= 10 && global.zone_act == 0x0000)
		AchievementsPlus.AchivementsManager.setAchievementComplete(AWESOME_ACHIEVEMENT_GET_10_RINGS)
	
	// Call the base function
	base.RenderHUD()
}
```
```js
//@ Function taken from sonic3air_dev/scripts/level/level_camera.lemon
//# address-hook(0x01c38a) end(0x01c3f4)
function void UpdateCameraBoundsInLevel()
{
	s16 playerX = s16[0xffffb000 + 0x10]
	s16 playerY = s16[0xffffb000 + 0x14]
	
	// Debuging character position
	// - To Debuging a player's position, undocument next line. 
	//debugLog(stringformat("X: %d, Y: %d", playerX, playerY)) 
	
	// Think of it as private on a Minecraft server.
	// With a wooden axe, you set the starting position from below, and the next position from the top.
	
	if (global.zone_act == 0x0000 && (playerY >= 1122 && playerY <= 1217) && (playerX >= 7459 && playerX <= 7509))
		AchievementsPlus.AchivementsManager.setAchievementComplete(AWESOME_ACHIEVEMENT_AIZ_BIG_RING)
	
	// Call the base function
	base.UpdateCameraBoundsInLevel()
}
```
```js
//@ Function taken from sonic3air_dev/scripts/level/01_aiz/aiz_transition_cutscene.lemon
//# address-hook(0x0684ec) end(0x0684fa)
function void AIZ1.Transition.Update()
{
	if (objA0.base_state == 0x04)
	{
		AchievementsPlus.AchivementsManager.setAchievementComplete(AWESOME_ACHIEVEMENT_AIZ_MINI_BOSS)
	}
	
	// Call the base function
	base.AIZ1.Transition.Update()
}
```
```js
//@ Function taken from sonic3air_dev/scripts/standalone/entryfunctions.lemon
function void EntryFunctions.competitionMode()
{
	AchievementsPlus.AchivementsManager.setAchievementComplete(AWESOME_ACHIEVEMENT_HIDDEN_ACHIEVEMENT)
	
	// Call the base function
	base.EntryFunctions.competitionMode()
} 
```

# 4. Conclusion

We have just finished the work on creating custom achievements. Now use your mod in priority relative to *Achievements Plus*.

As you can see, everything is quite simple, and everything works at the level of logical thinking, and does not require any special knowledge in scripting *Sonic 3 A.I.R*.

You can [download the mod](https://drive.google.com/drive/folders/1ssv-R26EURbaUX1C_xc53wkQEiCK_VBo) from this tutorial so that you can see how it works and looks in the script itself.

I hope this tutorial turned out to be useful for you! Of course, he does not sort out all possible variants of certain things, but this gives more opportunities for the implementation of your ideas. Good luck!

Download the mod: [Achievements Plus Template.zip](https://github.com/fadeinside/s3air-achievements-plus/files/8892587/Achievements.Plus.Template.zip)