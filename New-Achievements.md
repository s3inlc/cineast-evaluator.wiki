To add a new achievement to the game, you only need to extend one class and add it to the list of existing achievements.

## Create Achievement

You need to extend the class [GameAchievement](https://github.com/s3inlc/cineast-evaluator/blob/master/inc/gamification/achievements/GameAchievement.class.php) where you have to implement some functions:

* **getAchievementName():** Returns the name of the achievement which will be displayed on the page.
* **getIdentifier():** Should return a _unique_ identifier for this achievement. Is only used internally.
* **getDescription():** Gives some additional information about the achievement. This will be displayed below the title on the page.
* **isReachedByPlayer($player):** This function should test if a given player has reached this achievement. Make sure that you test if the player already reached it by using `alreadyReached($player)` so the function only returns true if the achievement was not already received.
* **getProgress($player):** Returns the progress of the achievement (if there can be a progress) in percents.
* **getAchievementImage():** Gives an image path (relatively to the `static` folder) which is used when it's achieved.
* **getMultiplicatorGain():** Gives the multiplicator which is applied to the score when the achievement is reached. The number must be higher than 1.0. Example: 1.05 for a 5% gain.
* **getIsHidden() (Optional):** Can return true to hide the description of the achievement if this information should be hidden and only be viewable if the user achieved it.

## Add Achievement

To add an achievement to the game you need to the [Achievement Tester](https://github.com/s3inlc/cineast-evaluator/blob/master/inc/gamification/AchievementTester.class.php) which is responsible for testing if players have reached achievements. This is done by just extending the `ACHIEVEMENTS` variable in the constructor:

```
$this->ACHIEVEMENTS[] = new NewExampleAchievement();
```
