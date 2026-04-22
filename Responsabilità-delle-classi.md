# Descrizione delle classi principali
## Relative alle entità:
* **Entity**: È la classe astratta base di tutte le entità che sono presenti nel gioco. 
* **Player**: Deriva da Entity ed è la classe che gestisce i dati e i metodi riguardanti il personaggio all'interno del gioco. Fa muovere il giocatore e mantiene le sue statistiche.
* **Stats**: Mantiene i dati principali di ogni entità: salute massima, salute corrente e velocità.
* **Characteristics**: Mantiene i dati del giocatore riguardo le sue caratteristiche.
* **Enemy**: Deriva da Entity ed è la classe che identifica un nemico nel gioco. Fa muovere e attaccare il nemico. (Non sono state create 2 classi distinte per EnemyMelee e EnemyRanged per garantire una maggiore scalabilità: se si volessero implementare nuovi tipi di nemici sarebbe sufficiente creare un enum e distinguere il tipo di nemico nel metodo attack() piuttosto che creare una classe ad hoc per ogni nuovo tipo di nemico. Sono comunque sufficienti nemici ranged e melee. In questo caso sono distinti dalla variabile float range: range = 0 -> melee; range > 0 -> ranged)
* **Weapon**: È la classe che rappresenta le armi che il giocatore può possedere e implementa un metodo attack() che deve permettere all'arma di attaccare.

## Relative al gioco
* **GameData**: Contiene i dati deserializzati dai json e i dati non correlati al giocatore (come l'elenco di nemici).
* **GameController**: Si occupa del funzionamento generale del gioco.
* **JDeserializer**: Si occupa della deserializzazione dei dati dai file json Weapons e Enemy