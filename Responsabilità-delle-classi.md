# Descrizione delle classi principali
## Classi relative al comportamento delle entità nel gioco
* **GameObject**: Classe astratta base per ogni elemento presente nel gioco. Ogni elemento deve avere un nome e una posizione.
* **Entity**: È la classe astratta base di tutte le entità che sono presenti nel gioco. Contiene le statistiche di salute e velocità.
* **EntityStats**: Mantiene i dati principali di ogni entità: salute massima, salute corrente e velocità.
* **Player**: Deriva da Entity ed è la classe che gestisce i dati e i metodi riguardanti il personaggio all'interno del gioco. Fa muovere il giocatore e mantiene le sue statistiche.
* **Inventory**: è la classe che contiene l'insieme della armi del giocatore. Presenta i metodi per prendere singole armi, tutte le armi, e inserire armi nell'inventario.
* **Characteristics**: Mantiene i dati del giocatore riguardo le sue caratteristiche.
* **Enemy**: Deriva da Entity ed è la classe che identifica un nemico nel gioco. Si occupa della gestione dei dati e del movimento. (Non sono state create 2 classi distinte per EnemyMelee e EnemyRanged per garantire una maggiore scalabilità: se si volessero implementare nuovi tipi di nemici sarebbe sufficiente creare un enum e distinguere il tipo di nemico nel metodo attack() piuttosto che creare una classe ad hoc per ogni nuovo tipo di nemico. Sono comunque sufficienti nemici ranged e melee. In questo caso sono distinti dalla variabile float range: range = 0 -> melee; range > 0 -> ranged)
* **Weapon**: È la classe che rappresenta le armi che il giocatore può possedere e implementa un metodo attack() che deve permettere all'arma di attaccare.
* **Bullet**: Implementa tutti i proiettili nel gioco. Molte delle sue statistiche sono date dal suo creatore. Fa muovere il proiettile e controlla se è in vita da troppo tempo; in tal caso lo elimina.
* **Chest**: Eredita da gameobject, come possibile sviluppo futuro è possibile finire la classe e creare una chest con delle ricompense ad eliminazione di tot nemici.

## Classi relative alla gestione e elaborazione dei dati di gioco generali
* **GameData**: Contiene i dati deserializzati dai json e i dati non correlati al giocatore (come l'elenco di nemici).
* **CollisionSystem**: Gestisce e memorizza le collisioni nella scena, in particolare tra giocatore e nemici, tra proiettili e giocatore e tra proiettili e nemici.
* **CombatSystem**: Aggiorna nemici e proiettili per quanto riguarda il combattimento, e ogni danno inflitto deve passare attraverso questa classe.
* **EnemySpawnSystem**: Gestisce la generazione dei nemici e il loro spostamento: nel caso in cui il giocatore si allontani troppo da un nemico, lo fa ricomparire più vicino
* **ModelManager**: Chiama l'update su tutti i modelli in cui è necessario farlo presi da GameData
* **GameManager**: Classe che contiene le istruzioni per il funzionamento generale del gioco. update viene chiamato direttamente da GameController e lo propaga a tutta la logica rimanente che necessita di essere aggiornata. (GameController si occupa solo di views e timer)
* **InputManager**: Questa classe è responsabile della gestione degli input provenienti dal giocatore, come ad esempio gli input da tastiera.
* **JsonManager**: Si occupa della deserializzazione dei dati dai file json Weapons e Enemy
* varie classi di utilità.

## Classi relative alla gestione delle view
* **GameObjectView**: è la classe che eredita da ImageView e contiene un tipo Generics che eredita da GameObject per garantire buona scalabilità del codice; ci sono tanti tipi di GameObject e fare una view per ogni GameObject sarebbe stato impossibile; così è garantita anche un'ottima scalabilità. (I generics sono stati già affrontati ad Algoritmi e Strutture dati e a Programmazione)

## Classi controller
* **GameController**: Controller della scena di gioco. Contiene il timer e tutte le chiamate principali per gli aggiornamenti e la sincronizzazione delle viste con i modelli.
* **MenuController**: Controller della scena menu.

## Interfacce
* **Interactable**: Implementata dagli oggetti che devono interagire direttamente con il giocatore (es. chest)