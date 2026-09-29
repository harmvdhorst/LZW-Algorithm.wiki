# Clojure
Clojure is een functionele progameer taal die gebaseerd is op Lisp. De taal draaid op de Java Virtual Machine (JVM) en heeft hierdoor ook de mogelijkheid om java classes/methodes te importen en te gebruiken. Echter is de syntax heel anders. Hieronder drie typerende aspecten van de taal Clojure.

## Zuiverheid
Clojure is een taal waarin zuiverheid centraal staat, Jacob Goodson screef hierover: "Since Clojure emphasizes functional purity, functions operate solely on input data to produce output, allowing isolated testing without risking unintended system alterations". Dit houd in dat de functie de input data niet aanpast en dat de output altijd voorspelvbaar is. Een pure functie mag geen gebruik maken van een variabele buiten de methode scope omdat deze te veranderen zijn. Ook kan er met pure functies, zoals beschreven door Goodson, makkelijker getest worden. Dit is heel anders dan bij oop talen zoals Java waar het heel normaal is om meerdere variabelen uit de huidige class te gebruiken.

## First-class Functions
Bij clojure houd dit in dat functies voor zo goed als alles gebruikt kunnnen worden. Zo kan een functie in een variable worden opgeslagen, doorgegeven worden doormiddel van paramaters of als return value dienen. Dit is iets wat heel typerend is voor een functionele progameertaal. Een voorbeeld van een andere taal die dit kan is Javascript.

## High order Functions
Clojure ondersteund high order functions volledig. Dit houd in dat een functie een andere functie als argument kan hebben maar zelf ook een functie kan returnen. Clojure heeft zelf ook een aantal high order functions die handig zijn tijdens het coderen. Een voorbeeld hiervan is de filter functie waarmee een map gefiltert kan worden.

## Immutability
In clojure zijn variablen standaard immutable. Als er een variabele wordt aangemaakt met `def` of `let` is het de bedoeling dat de waarde hiervan niet meer aangepast wordt. Hierdoor is de code safe maar moet er wel anders gecodeerd worden dan bijvoorbeeld java.
Clojure heeft een aantal ingebouwde immutable datastructuren zoals `vectors`,`lists`,`maps` en nog wat andere.

## Recursion

Clojure maakt gebruik van iets dat heet recursive looping. Dit is een oplissing om een loop te kunnen maken waarbij de state aanpast. Doordat de variabelen in clojure immutable zijn moet er gebruikt gemaakt worden van de `recur` keyword. Hiermee kan de loop opnieuw gestart worden met de nieuwe waarde van de variable. 
```clojure
(loop [i 0]
  (when (< i 5)
    (println i)
    (recur (inc i))))
```
Wat dit doet is 5 keer loopen en de huidige waarde van `i` printen.
De result wordt:
```
1
2
3
4
5
```

`i` is in dit geval de waarde die aangepast wordt. De recur functie past `i` aan.
Echter kunnen er ook meerdere variabelen opgeslagen worden en in de loop die allemaal aangepast kunnen worden door het gebruik van recur.

Het speciale aan deze oplossing is, is dat deze methode tail optimisation heeft waardoor er dus minder kans is op een `stackoverflow` error.

## Lazy Evaluation
Lazy programmeren is iets wat niet heel uitgebreid kan in clojure. Zoals beschreven in het artikel "Clojure's deadly sin", heeft clojure niet veel afwisselende aanpakken voor lazy programeren. De enige echte oplossing die er is, is de lazy sequence. Echter is deze redleijk beperkt waardoor lazy evaluation wel mogelijk is, maar niet tijd de makkelijkste/beste oplossing is.

## Pattern Matching
Voor pattern matching kan het beste de match functie gebruikt worden. Deze ingebouwde functie laat het toe een of meerdere arguments mee te geven aan de match om hier vervolgens iets mee te doen. Ook is er een else die aangeroepen wordt waneer geen van de matches slaagt.