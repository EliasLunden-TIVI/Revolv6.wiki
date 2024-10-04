# Actions


**Round based russian roulette... You and the dealer... At his mercy**



## ACT - SHOOT / FIRE

* `6` Revolving chambers... `5` empty. `1` live. Your calls to make.
* Fire the `revolver`, reset the `cylinder` via spinning it again or stand up and walk away with your life.
* Chance of death and life as more rounds pass without `RE-SPINNING` listed down bellow 

> [!NOTE]
> **These are rough estimates without exact decimals!** 

> _Propper, exact chances can be found via `1/5` chance calc._

| Round | Chance to live | Chance to die |
| --- | --- | --- |
| `1` | 83% | 17% |
| `2` | 80% | 20% |
| `3` | 75% | 25% |
| `4` | 66% | 33%|
| `5` | 50% | 50% |
| `6` | 0% | 100% |


* Chances are reset once player decides to `RE-ROLL` 
* Note that the sixth round without `RE-ROLL` has a `100%` chance of death


## ACT - RE-ROLL

* The player at any moment in a round can RE-ROLL the cylinder, reseting the chaneces and continiung the round.
* `RE-ROLL`I:ing cost is calculated by the following line:
``` Python 
Money >= 50 * Multiplier
```
* If the player lacks the needed `Money` dialogue will ensue and the round will continue as normal.

``` Python
else: print("- Hey dipshit... you dont have enough money to reroll. A man laughs behind you. Seemingly the big boss of this place...")
```
## ACT - STOP



## ACT - DRAW

