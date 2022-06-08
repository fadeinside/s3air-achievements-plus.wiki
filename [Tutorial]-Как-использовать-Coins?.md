# Краткое содержание

* Что такое Coins и как получить?
* Как загрузить данные Coins?
* Как снять какое-то количество Coins?
* Заключение

# Что такое Coins и как получить?

Coins - это валюта вознаграждения, вдохновленая игровой коллекцией Sonic Origins, за завершение достижений. Вы получаете их с диапазоном от 5 Coins до 50 Coins в зависимости от рейтинга достижения.

# Два способа

В зависимости от того, сделан ли ваш мод специально для Achievements Plus, который является необходимой зависимостью, или же ваш мод должен работать без него, есть 2 разных способа работы с данными.

1. Если ваш мод специально ориентирован для использования с Achievements Plus, в таком случае, вам не потребуются создавать новые функции.
2. Если ваш мод должен работать независимо от Achievements Plus.

# Способ 1:

## Как загрузить данные Coins?

Используйте `achievementsplus.sharedMemory.coinsSaved` или `u32[0x851300]`. Это define / адрес в котором хранится сохраненое значение Coins из Persistent data. Achievements Plus уже загрузил эти данные в Shared Memory, поэтому ни каких действий с вашей стороны в этом направлении не требуется.

Пример использования: 
```
u64 tempValue0 = stringformat("I'm have %d Coins.", achievementsplus.sharedMemory.coinsSaved)
debugLog(tempValue0)
```

## Как снять какое-то количество Coins?

Используйте уже готовую Achievements Plus функцию `AchievementsPlus.RewardsManager.paidCoins(u32 value)`.

Пример использования: 

```
if (control.pad1.pressed & CONTROL_START)
{
	AchievementsPlus.RewardsManager.paidCoins(10)
}
```

Это спишет 10 Coins с Shared Memory значения, и сохранит его в Persistent Data. Убедитесь что вы используете это функцию верно и в правильном месте, иначе вы рискуете себя и остальных пользователей вашего мода потерять их Coins навсегда.

# Способ 2:

## Как загрузить данные Coins?

Так как ваш мод должен работать без необходимости постоянного активного Achievements Plus, вам потребуется самостоятельно загрузить сохраненые данные из Persistent Data в Shared Memory.

Вы можете создать пару `define` чтобы использовать их вместо адресов:
```
define u32 myAwesomeMod.sharedMemory.coinsAddress	= 0x851300	// Это адрес, в котором хранится сохраненое значение Coins из Persistent Data. Не меняйте его!
define u32 myAwesomeMod.sharedMemory.coinsSaved	= u32[myAwesomeMod.sharedMemory.coinsAddress] 
```

Теперь давайте загрузим сохраненое значение Coins из Persistent data в Shared Memory:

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

Функция `Init()` запускается при запуске игры, и ещё в некоторых нечастых случаях.
Так как теперь данные загружены в Shared memory, мы можем посмотреть количество сохранённых Coins.

Пример использования:
```
u64 tempValue0 = stringformat("I'm have %d Coins.", myAwesomeMod.sharedMemory.coinsSaved)
debugLog(tempValue0)
```

## Как снять какое-то количество Coins?

Вам потребуется добавить одну функцию в ваш мод, для упрощения работы и во исбежании некоторых ошибок. Используйте ваши новые `defines` здесь.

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
	
	myAwesomeMod.sharedMemory.coinsSaved -= value
	System.savePersistentData(myAwesomeMod.sharedMemory.coinsAddress, "AchievementsPlus_CoinsSaved", 0x04)
}
```

Теперь вы можете использовать вашу новую функцию для снятия значения Coins
Пример использования: 

```
if (control.pad1.pressed & CONTROL_START)
{
	myAwesomeMod.RewardsManager.paidCoins(10)
}
```

Это спишет 10 Coins с Shared Memory значения, и сохранит его в Persistent Data. Убедитесь что вы используете это функцию верно и в правильном месте, иначе вы рискуете себя и остальных пользователей вашего мода потерять их Coins навсегда.

# Заключение

Coins это простая система валюты за завершение достижений. Вы можете использовать её где угодно и в любое время. Добавляйте разблокируемые предметы, открываемые за Coins, или создавать внутри игровые магазины с Coins. Так много безумных идей и возможностей. Я думаю что это довольно весело и может разнообразить ваш игровой процесс в игре.

Надеюсь этот туториал оказался для вас полезным. Разумеется, это не раскрывает все возможности в использовании Coins, но определённо даёт ту минимальную базу, на которой вы можете основываться для развития ваших идей. Желаю удачи!