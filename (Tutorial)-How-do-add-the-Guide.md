# Content:

* [Description](#description)
1. [Preparation](#1-preparation)
	* [Documentation by the function](#documentation-by-the-function)
	* [Types of page templates/layouts:](#types-of-page-templateslayouts)
2. [Add the guide now](#2-add-the-guide-now)

# Description:
Achievements that involve performing several precise actions to complete, the Guides system was created. Guides provide you to use an additional menu that opens via [Y] by selecting your achievement to open an extended description with support for multiple pages and insert images.

# 1. Preparation:
Add the function `string AchievementsPlus.GuidesManager.getGuideDetail(u16 achievementID, u8 page, u8 parse)` to your mod and return the base function for compatibility.

Example:
```js
// Returns data to be used in the achievement Guide page.
function string AchievementsPlus.GuidesManager.getGuideDetail(u16 achievementID, u8 page, u8 parse)
{
	// Pages:
	// - 0x01 ~ 0x11
	
	// Parse:
	// - 0x00 - Text on page
	// - 0x01 - Image on page
	// - 0x02 - Page template
	
	// Templates:
	// - "TitleImageAndText"
	// - "ImageOnLeftAndText"
	// - "FullImageOnly"
	// - "ImageOnRightAndText"
	// - "FullTextOnly"
	// - "TitleAndText"
	
	// Return the base function
	return base.AchievementsPlus.GuidesManager.getGuideDetail(achievementID, page, parse)
}
```

#### Documentation by the function:
```
string AchievementsPlus.GuidesManager.getGuideDetail(u16 achievementID, u8 page, u8 parse)
 ● The function returns the specified data for the specified Achievement ID. This will return "" if there is no data for the specified parse.
 ● Parameters:
	○ achievementID is the achievement ID for which you want to retrieve data.
	○ page is the page number for which the following content is defined.
	○ parse is the type of data you want to receive from the specified page:
	○ 0x00 = Returns the text of the Achievement Guide page.
	○ 0x01 = Returns the image of the Achievement Guide.
	○ 0x02 = Returns the template/layout of the Achievement Guide page.

```

#### Types of page templates/layouts:
| Template name:        | Description:                                                                                                                  | Thumbnail size: | Image:  |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------------- | :-------------: | :-----: |
| `TitleImageAndText`   | The title of the achievement will be displayed on the page, with a small rectangular image below it and text at the bottom.   | `224 x 44`  | ![](https://user-images.githubusercontent.com/77528433/188841294-3e31b055-539a-4e1d-b341-95e72c676da7.png) |
| `ImageOnLeftAndText`  | A square image will be displayed on the left of the page and text will be displayed on the right.                             | `90 x 90`   | ![](https://user-images.githubusercontent.com/77528433/188859059-79874441-0991-4d83-b457-5588b9263107.png) |
| `FullImageOnly`       | The page will consist entirely of one large image.                                                                            | `224 x 90`  | ![](https://user-images.githubusercontent.com/77528433/188842189-40f611c6-e5b6-470d-a465-560606660183.png) |
| `ImageOnRightAndText` | So is `ImageOnLeftAndText`, but the image will be on the right and the text on the left respectively.                         | `90 x 90`   | ![](https://user-images.githubusercontent.com/77528433/188842051-5e7dbb08-a83f-48aa-9911-4a5f0e12f08b.png) |
| `FullTextOnly`        | The page will consist entirely of solid text.                                                                                 | -           | ![](https://user-images.githubusercontent.com/77528433/188859314-5fc98ee2-7b91-4afd-9ad3-b27d085329aa.png) |
| `TitleAndText`        | The page will display the title of the achievement and solid text.                                                            | -           | ![](https://user-images.githubusercontent.com/77528433/188859580-0b48cd56-11f0-4565-9f19-de05156dbf27.png) |

# 2. Add the guide now:
Inside the newly added function, before the return base, add a check of your achievement. Now, inside this check, add the definition of pages and parse parameters to create content for the achievement guide.

Example:
```js
// Returns data to be used in the achievement Guide page.
function string AchievementsPlus.GuidesManager.getGuideDetail(u16 achievementID, u8 page, u8 parse)
{
	if (achievementID == TUTORIAL_GUIDE_ACHIEVEMENT)
	{
		if (page == 0x01)
		{
			// Returns the text of the Achievement Guide page.
			if (parse == 0x00)
				return "Text on first page"
			// Returns the image of the Achievement Guide.
			else if (parse == 0x01)
				return "menu_mycoolthumb_224x44"
			// Returns the template/layout of the Achievement Guide page.
			else if (parse == 0x02)
				return "TitleImageAndText"
		}
		// ...Page 2 ~ 17
	}

	// Return the base function
	return base.AchievementsPlus.GuidesManager.getGuideDetail(achievementID, page, parse)
}
```





