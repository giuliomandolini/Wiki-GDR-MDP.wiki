## Comunicazioni tra classi
La comunicazione e la gestione della logica di gioco (a livelli superiori, cioè non relativa al comportamento delle singole classi come player e enemy) è gestita dalle classi all'interno del pacchetto "gamelogic".

Le classi che gestiscono la logica presentano dati e metodi statici; in quanto esiste una istanza del gioco e i dati devono poter facilmente essere messi a disposizione dalle classi per garantire la loro corretta comunicazione. 
Piuttosto che un grande controller generale, l'approccio è stato orientato verso lo sviluppo di più classi indipendenti che, attraverso i dati (e la logica) messi a disposizione, soddisfano il loro ruolo, garantendo il corretto funzionamento dell'intero software. 
In questo modo, l'aggiunta di nuove meccaniche resta molto semplice, in quanto tutte le classi sono separate e indipendenti. (è possibile interrogare il sistema di collisioni dovunque, o reperire dati di gioco da GameData da qualunque punto del codice).

## Iterazioni
Le iterazioni di gioco partono dal GameController: contiene il timer di funzionamento dell'applicazione. Si trova nel pacchetto Controller in quanto è il controller associato alla scena game.fxml, e gestisce di conseguenza le interazioni con la scena e le views. 

Il tick del timer è legato all'update del GameController che:
* Chiama l'update del GameManager, che:
  * chiama l'update di SpawnSystem
  * Invoca l'aggiornamento di collisioni del CollisionSystem
  * Invoca l'aggiormanento di tutti i modelli updatable e interactable (player, enemy, chest, bullet, ...) da ModelManager
  * Invoca l'update del CombatSystem
* Aggiorna views
* Aggiorna UI

Questo segue la logica del modello MVC: il controller della scena è legato alla parte grafica, quindi si deve occupare di views e UI,
mentre il resto è a carico della parte logica del programma, che trova la logica principale all'interno del GameManager, che a sua volta invoca gli update nei sistemi indipendenti presenti nel software.

La logica del flusso del codice è molto intuitiva e il codice è molto pulito: seguendo il principio code as prose, aprendo GameManager è possibile capire bene l'ordine di esecuzione del programma. 
Buona parte del codice è commentata normalmente e con javadoc e segue una struttura coerente.