Nel progetto ho gestito due livelli di dati: i dati statici di configurazione e il file di salvataggio della partita.

### File di configurazione (`resources/data/`)

Per evitare di scrivere centinaia di statistiche o nomi di mosse dentro al codice Java, ho creato due file JSON:

  

- `moves.json`: Elenca tutte le mosse disponibili con il rispettivo tipo e la potenza base.
    
      
    
- `monsters.json`: Contiene le schede base di tutte le creature (starter, orda e boss), con le 5 statistiche base, il tipo primario, il movepool associato e un flag per indicare se si tratta di un boss.
    
      
    

All'avvio, una classe repository legge questi file una volta sola tramite `InputStreamReader` e popola le strutture dati in memoria.

  

### Salvataggio partita (`savegame.json`)

La persistenza vera e propria viene gestita da `SaveManager` tramite la libreria Gson di Google. Lo stato del giocatore (`Player`), che include il suo nome, il party completo con i PV attuali e l'inventario delle pozioni, viene scritto in un file chiamato `savegame.json`.

  

Durante lo sviluppo di questa parte ho affrontato un problema tipico di Gson: il `Party` contiene una lista definita come `List<Monster>`, ma `Monster` è un'interfaccia astratta e Gson non sapeva quale classe istanziare durante la rilettura. Ho risolto registrando un deserializzatore personalizzato sul `GsonBuilder` che dice esplicitamente alla libreria di convertire i dati nell'implementazione concreta `BasicMonster`:

  

Java

```
Gson gson = new GsonBuilder()
    .registerTypeAdapter(Monster.class, (JsonDeserializer<Monster>) (json, typeOfT, context) -> 
        context.deserialize(json, BasicMonster.class))
    .setPrettyPrinting()
    .create();
```

Un'altra decisione importante ha riguardato il pulsante di salvataggio nell'Hub: all'inizio avevo inserito una cura totale automatica della squadra quando si salvava, ma poi l'ho rimossa perché rendeva del tutto inutili le pozioni accumulate. Ora il salvataggio registra fedelmente lo stato esatto dei punti vita senza alterarlo.