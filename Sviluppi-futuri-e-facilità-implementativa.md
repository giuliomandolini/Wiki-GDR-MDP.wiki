# Possibili idee di sviluppo
Grazie alla buona estendibilità del progetto, gli sviluppi futuri sono semplici.

* sono facilmente aggiungibili nuovi nemici direttamente nei file json, come nuove armi per le caratteristiche esistenti o crearne direttamente di nuove; 

* implementare un sistema di punteggio, per esempio in base alla quantità di nemici eliminati;

* aggiungere un sistema di ricompense casuali dopo l'eliminazione di un nemico, come chest (già parzialmente implementate) contenenti
  * nuove armi
  * potenziamenti per le armi esistenti, aumentando il loro livello
  * pozioni di salute, velocità o danno

* aggiungere la meccanica di salto di livello; potendo incrementare una o più caratteristiche (forza, destrezza, intelligenza) in base alla propria; preferenza

* migliorare sprites e sfondo, lavori di bilanciamento generale.

* aggiungere una terza dimensione al gioco non sarebbe difficile: sarebbe sufficiente aggiungere una terza componente z alla classe dimensione, aggiustare poche righe di codice e modificare la grafica per renderla 3d

# Cosa rende facile l'aggiunta
Sono state attuate varie scelte progettuali che rendono l'aggiunta di nuovi elementi e funzionalità molto semplice.
Per esempio, è sufficiente per:
* Aggiunta di un nuovo tipo di nemico:
  * aggiungere lo sprite del nemico con il nome che gli si vuole assegnare nella cartella sprites
  * aggiungere le sue statistiche all'interno del file json Enemies.json

* Aggiunta di un nuovo tipo di arma di caratteristica esistente: 
  * aggiungere le sue statistiche all'interno del file json WeaponStats
  * aggiungere, se presente, lo sprite del proiettile che l'arma utilizza

* Aggiunta di un nuovo tipo di caratteristica non esistente:
  * aggiungere la caratteristica all'enum di Characteristics
  * aggiungere la logica e le condizioni di attacco all'interno di un metodo di Weapon
  * (opzionale: aggiungere una nuova arma con quella caratterisitica)

* Aggiunta di un nuovo tipo di input (come la pressione di un tasto)
  * controllare nell'InputSystem se il tasto è presente all'interno del set dei tasti premuti
  * utilizzare il risultato del controllo nella nuova meccanica implementata

* Aggiunta di un nuovo tipo di oggetto interagibile
  * creare una nuova classe con il comportamento dell'oggetto interessato
  * implementare l'interfaccia interactable per interagire direttamente con il giocatore a collisione avvenuta o updatable per fare in modo che l'oggetto abbia un suo comportamento ad ogni tick
  * definire una sua condizione per la generazione dell'oggetto all'interno di SpawnSystem o della classe che deve generarlo, poi chiamare SpawnSystem.spawn(oggetto)

(nota: tutte le differenze nelle classi tra oggetti o entità sono gestite attraverso l'uso dei generics (visti a programmazione e Algoritmi e Strutture Dati) nel GameController, che rende molto semplice e scalabile l'aggiunta di nuovi oggetti di classi già presenti o non ancora presenti all'interno della scena)

