# Esempi di concetti visti a lezione utilizzati nel progetto
### Annotazioni
    @SuppressWarnings("unchecked") 
nel metodo getViews di GameController per silenziare la warning riguardo il cast non sicuro tra List<GameObjectView<T>> e List<GameObjectView<? extends GameObject>> dato che T estende GameObject

### Persistenza
Utilizzati file json per la persistenza dei dati (spiegata nell'apposita pagina [[Dati e Persistenza]])

### Interfacce grafiche
JavaFx, classi e metodi utilizzati in tutto il progetto

### Lambda expression
        gamePane.setOnMouseMoved(event -> InputManager...);
Nel metodo setupInput di GameController utilizzate per assegnare un comportamento all'evento di movimento del mouse 

### Stream
        return playerCollisions.stream()
                .filter(...)...
Nel metodo getPlayerCollisions di CollisionSystem, per ottenere e operare su tutte le collisioni del giocatore

### Override equals e hashCode
    @Override
    public boolean equals(Object obj) {
        if(!(obj instanceof GameObject)) return false;
        return ((GameObject) obj).id == id;
    }
    @Override
    public int hashCode() {
        return id;
    }
In GameObject per identificare un GameObject da un altro attraverso un id univoco per ritrovare un GameObject all'interno delle views all'interno della logica di gioco quando è necessario per esempio eliminare un nemico con salute <= 0 e ottenere la sua view. Sono presenti override anche in Position o GameobjectView.

### Model View Control
Modello architetturale rispettato su tutto il progetto, il giocatore interagisce con l'InputSystem attraverso il tick e l'interfaccia del GameController, dopodiché tutta la logica viene processata dall'applicazione anche attraverso il model, per poi aggiornare le varie Views dei GameObjects.

# Esempi di principi SOLID e Clean Code rispettati
* Single Respnsability Principle: rispettato in tutto il progetto, per esempio in CollisionSystem, che opera sulle collisioni e mette i risultati a disposizione delle altre classi, o GameData, che mantiene i dati e i metodi getter per accedervi, o ancora InputSystem che è l'unica classe che interagisce con gli input dell'utente

* Open-Closed Principle: aggiunte di nuovi comportamenti o elementi al progetto sono molto semplici, come esplorato più approfonditamente nella sezione ([[Sviluppi futuri e facilità implementativa]])

* Liskov Sostitution Principle: La gerarchia delle classi e l'estensione di GameObject da tutte le sue sottoclassi non rompe il comportamento originale delle classi che usano quelle implementazioni

* Interface Segregation Principle: Anche se per questo progetto sono state utilizzate maggiormente classi astratte piuttosto che interfacce, per necessità di scrittura di codice comune alle classi piuttosto che contratti comuni, sono state implementate 2 interfacce (Interactable e Updatable) che rispettano appieno il principio di interface segregation (entrambe contengono solamente il metodo relativo alla loro responsabilità (interact e update))

* Dependency inversion: L'intero progetto dipende dalle astrazioni degli oggetti piuttosto che dagli oggetti stessi: in GameData è presente il metodo addGameObject piusttosto che i precedenti addEnemy e addBullet e l'intera classe utilizza GameObject piuttosto che le varie implementazioni utili (bullet, enemy, chest, player, ...), GameController dipende esclusivamente da GameObjectView che è una classe che possiede Generics per evitare di aggiungere una classe View per ogni GameObject logico e perciò aumentare il livello di astrazione e non dall'implementazione di GameObject, stessa cosa per CollisionSystem e tutti i sistemi di danno o combattimento (damage di CombatSystem prende in input Entity che è la classe astratta che è ereditata da tutte le classi che sono entità con salute (quindi danneggiabili) e non solo da Player o Enemy, rendendo così più semplice l'aggiunta di nuove implementazioni di entità che possono sfruttare gli stessi metodi delle classi già esistenti.

Inoltre, tutti i principi del clean code (nomi significativi, data clamping, dry, organizzazione verticale) sono stati seguiti il più possibile.
