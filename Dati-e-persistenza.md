## Struttura utilizzata
I dati sono memorizzati all'interno di file JSON all'interno di una directory .json all'interno della cartella resources.

Per la lettura e scrittura all'interno dei file è stata sviluppata una classe JsonManager.
## Dati da memorizzare
I dati che sono stati scelti per la persistenza sono i seguenti:
- Statistiche dei nemici (salute, velocità, danno, ecc...)
- Statistiche delle armi (cooldown, danno, ecc...)
- Inventario di armi avuto nell'ultima partita 
- Livello delle armi raggiunto nell'ultima partita
## Dati runtime
Per quanto riguarda tutti gli altri dati riguardanti il gioco, come lista di entità in gioco, riferimento al giocatore, ecc... è stato scelto di utilizzare una classe GameData che racchiude i dati riguardanti il gioco (e mantiene i dati deserializzati dai json attraverso JsonManager).
## Ulteriori dati nella directory resources
Altri dati memorizzati nella directory resources sono gli sprites degli oggetti (a cui si può accedere solamente sapendo il nome dell'oggetto da cui si ricava il relativo sprite attraverso la classe di utilità GetSpriteByName) e i file fxml per la creazione delle scene di javafx.