## "Chain of responsibility"

* [PlayerChain.java](https://github.com/simaks/SkilinskasObjektinis/blob/master/src/wordguess/PlayerChain.java)
* [createHumanPlayer.java](https://github.com/simaks/SkilinskasObjektinis/blob/master/src/wordguess/createHumanPlayer.java)
* [createNullPlayer.java](https://github.com/simaks/SkilinskasObjektinis/blob/master/src/wordguess/createNullPlayer.java)
* [createRobotPlayer.java](https://github.com/simaks/SkilinskasObjektinis/blob/master/src/wordguess/createRobotPlayer.java)
* [createSmartRobotPlayer.java](https://github.com/simaks/SkilinskasObjektinis/blob/master/src/wordguess/createSmartRobotPlayer.java)

![](http://i58.tinypic.com/2ryge2e.png)

Chain of responsibility šablonas atskiria pranešėją nuo gavėjo duodamas kitiems objektams (gavėjams) priimti pranešimą. Gautas pranešimas siunčiamas objektų grandine tol, kol yra apdorojamas. Čia panaudotas vietoje if-else salygos. Suranda tinkamą žaidėjo konstruktorių pagal pateiktą tipą. 

## "Adapter" šablonas

* [SmartRobotPlayerAdapter.java](https://github.com/simaks/SkilinskasObjektinis/blob/master/src/wordguess/SmartRobotPlayerAdapter.java)
* [SmartRobot.java](https://github.com/simaks/SkilinskasObjektinis/blob/master/src/wordguess/SmartRobot.java)
* [Player.java](https://github.com/simaks/SkilinskasObjektinis/blob/master/src/wordguess/Player.java)

![](http://i60.tinypic.com/2ro2np0.png)

Adapter šablonas panaudotas naujam roboto tipui SmartRobot sukurti ir pritaikyti esamam Player interfeisui.

## "Null Object" šablonas

* [PlayerFactory.java](https://github.com/simaks/SkilinskasObjektinis/blob/master/src/wordguess/PlayerFactory.java)
* [NullPlayer.java](https://github.com/simaks/SkilinskasObjektinis/blob/master/src/wordguess/NullPlayer.java)

Panaudotas, kai blogai nurodomas tipas PlayerFactory.getPlayer() metodui.

## "Proxy" šablonas

* [DictionaryProxy.java](https://github.com/simaks/SkilinskasObjektinis/blob/master/src/wordguess/DictionaryProxy.java)
* [Dictionary.java](https://github.com/simaks/SkilinskasObjektinis/blob/master/src/wordguess/Dictionary.java)
* [GetDictionaryData.java](https://github.com/simaks/SkilinskasObjektinis/blob/master/src/wordguess/GetDictionaryData.java)
* [SmartRobot.java](https://github.com/simaks/SkilinskasObjektinis/blob/master/src/wordguess/SmartRobot.java)

![](http://i58.tinypic.com/v63g5z.png)

Šablonas panaudotas "Dictionary" pasiekimo srautą nukreipti per "DicionaryProxy" objektą. Taip pat apriboti metodų pasiekiamumą ir matomumą su GetDictionaryData interfeisu.

## Dependency injection

* [DictionaryProxy.java](https://github.com/simaks/SkilinskasObjektinis/blob/master/src/wordguess/DictionaryProxy.java)

"DicionaryProxy" pats nesukurs jokių objetų, o reikiamą Dictionary objektą gaus kaip konstruktoriaus parametrą.
Tokią klasę testuoti paprasčiau naudojant "mock'us".