# Content:

1. [Description](#description)  
2. [Add the bonus now](#add-the-bonus-now)

# Description:
The Coins bonus implies the summation of an additional amount of Coins to the main amount of reward. Thus, if you specify **10 Coins** as a bonus, and the main reward is **8 Coins** (2 Stars), then in total, when completing the achievement, you will receive **18 Coins**.
This can be useful for particularly difficult achievements, as well as for unusual achievements to further reward the player.

# Add the bonus now:
![](https://user-images.githubusercontent.com/77528433/188612050-4518d56d-cb5b-47e7-bbb6-cdacff322b23.png)

Add the function `u8 Achievements Plus.RewardsManager.getAdditionalCoins(u16 achievementID)` to your mod, return the desired value as a bonus for your achievement, and after return the base function for compatibility.

> NOTE: The bonus cannot be greater than the value of 20, even if you specify more.

Example:
```js
// The function adds a returns value to the reward of the specified achievement.
function u8 AchievementsPlus.RewardsManager.getAdditionalCoins(u16 achievementID)
{
	if (achievementID == TUTORIAL_BONUS_ACHIEVEMENTS_2)		// ID of your achievement
		return 2
	else if (achievementID == TUTORIAL_BONUS_ACHIEVEMENTS_8)	// ID of your achievement
		return 8
	else if (achievementID == TUTORIAL_BONUS_ACHIEVEMENTS_16)	// ID of your achievement
		return 16

	// Return the base function
	return base.AchievementsPlus.RewardsManager.getAdditionalCoins(achievementID)
}
```
