# Clojure
Clojure is een functionele progameer taal die gebaseerd is op Lisp. De taal draaid op de Java Virtual Machine (JVM) en heeft hierdoor ook de mogelijkheid om java classes/methodes te importen en te gebruiken. Echter is de syntax heel anders. Hieronder drie typerende aspecten van de taal Clojure.

## Zuiverheid

## First-class Functions
Bij clojure houd dit in dat functies voor zo goed als alles gebruikt kunnnen worden. Zo kan een functie in een variable worden opgeslagen, doorgegeven worden doormiddel van paramaters of als return value dienen. Dit is iets wat heel typerend is voor een functionele progameertaal. Een voorbeeld van een andere taal die dit kan is Javascript.

## High order Functions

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

## Pattern Matching