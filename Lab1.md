## "Singleton" šablonas

* [Logger.java](https://github.com/simaks/SkilinskasObjektinis/blob/master/src/wordguess/Logger.java)

![](http://i60.tinypic.com/2eaurkz.png)

Singleton šablono tikslas yra užtikrinti, kad klasė turėtų tik vieną klasės objektą (angl. instance) bei šio klasės objekto pasiekiamumą globaliu lygiu. Tokiu būdu galima tikėtis greitesnio vykdymo laiko kreipiantis į klasės objektą pakankamai dažnai. Realiuojant Singleton šabloną pati klasė rūpinasi savo klasės objekto sukūrimu ir gyvavimo laiku. 
Nors Singleton šablonas ganėtinai populiarus, yra tam tikrų trūkumų, pvz.: sudėtingas testavimas, priklausomybių slėpimas.