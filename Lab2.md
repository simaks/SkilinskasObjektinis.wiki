## "Factory" šablonas

![](http://i58.tinypic.com/16a14xs.png)

* [Player.java](https://github.com/simaks/SkilinskasObjektinis/blob/master/src/wordguess/Player.java)
* [HumanPlayer.java](https://github.com/simaks/SkilinskasObjektinis/blob/master/src/wordguess/HumanPlayer.java)
* [RobotPlayer.java](https://github.com/simaks/SkilinskasObjektinis/blob/master/src/wordguess/RobotPlayer.java)
* [PlayerFactory.java](https://github.com/simaks/SkilinskasObjektinis/blob/master/src/wordguess/PlayerFactory.java)

Factory šablonas panaudotas skirtingiems žaidėjų tipams realizuoti.
Šiuo metu realizuoti du žaidėjų tipai. Vienas žaidėjo tipas yra žmogus kurio eilei atėjus konsolė paprašo įvesti spėjamą raidę. Kitas tipas robotas kuris automatiškai spėja atsitiktinę raidę.
Abu tipai turi tuos pačius "Player" interfeiso metodus kurie realizuoti skirtingai.


## "Iterator" šablonas

![](http://i60.tinypic.com/35aipw1.png)

* [PlayerIterator.java](https://github.com/simaks/SkilinskasObjektinis/blob/master/src/wordguess/PlayerIterator.java)
* [RobotPlayers.java](https://github.com/simaks/SkilinskasObjektinis/blob/master/src/wordguess/RobotPlayers.java)
* [HumanPlayers.java](https://github.com/simaks/SkilinskasObjektinis/blob/master/src/wordguess/HumanPlayers.java)
* [PlayerContainer.java](https://github.com/simaks/SkilinskasObjektinis/blob/master/src/wordguess/PlayerContainer.java)

Žaidėjų grupės formavimui panaudotas "iterator" šablonas. Jis priima skirtingai pateiktus žaidėjų sąrašus ir naudodamas iteratorių juos visus gali pateikti sujungtus į vieną sąrašą ArrayList pavidalu.