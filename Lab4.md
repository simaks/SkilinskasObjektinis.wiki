## "Chain of responsibility"

![](http://i58.tinypic.com/2ryge2e.png)

Chain of responsibility šablonas atskiria pranešėją nuo gavėjo duodamas kitiems objektams (gavėjams) priimti pranešimą. Gautas pranešimas siunčiamas objektų grandine tol, kol yra apdorojamas. Čia panaudotas vietoje if-else salygos. Suranda tinkamą žaidėjo konstruktorių pagal pateiktą tipą. 

## Adapter šablonas

![](http://i60.tinypic.com/2ro2np0.png)

Adapter šablonas panaudotas naujam roboto tipui SmartRobot sukurti ir pritaikyti esamam Player interfeisui.

## "Null Object" šablonas

* [PlayerFactory.java](https://github.com/simaks/SkilinskasObjektinis/blob/master/src/wordguess/PlayerFactory.java)
* [NullPlayer.java](https://github.com/simaks/SkilinskasObjektinis/blob/master/src/wordguess/NullPlayer.java)

Panaudotas, kai blogai nurodomas tipas PlayerFactory.getPlayer() metodui.