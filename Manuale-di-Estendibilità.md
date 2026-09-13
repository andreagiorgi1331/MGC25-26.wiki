L'architettura è stata pensata rispettando i principi SOLID, in modo da poter aggiungere contenuti senza dover stravolgere o rompere le classi esistenti:

  

- **Aggiungere un nuovo Mostro o Boss:** Non serve toccare il codice Java. Basta inserire un nuovo blocco nel file `monsters.json` specificando ID, statistiche, tipo e mosse (e impostare `isBoss: true` se si tratta di un boss per i round avanzati). Se ha uno sprite personalizzato, basta inserire il file PNG nella cartella delle risorse e censire i nomi dei frame in `BattleSpriteView`.
    
      
    
- **Aggiungere nuove Mosse ed Effetti (Strategy Pattern):** Se voglio creare una mossa che ruba vita o che applica uno status alterato (es. veleno o paralisi), non devo mettere `if` dentro `BattleManager`. Mi basta creare una nuova classe che implementa `MoveEffect` (es. `DrainLifeEffect`), calcolare l'effetto nel suo metodo dedicato e assegnarla all'oggetto `Move`.
    
      
    
- **Aggiungere nuovi Consumabili:** Anche gli oggetti usano lo stesso principio. L'interfaccia `ItemEffect` permette di creare nuovi oggetti (es. una pietra per cambiare tipo o un incremento permanente di statistica) scrivendo una classe separata senza toccare `Player` o `Inventory`.
    
      
    
- **Porting su interfaccia alternativa (CLI, Web o Mobile):** Poiché l'intero Model e il package di salvataggio non importano nulla di JavaFX, tutta la logica del gioco compila ed esegue anche senza interfaccia grafica. Se volessi creare una versione testuale a riga di comando o un'app Android, potrei riutilizzare `BattleManager`, `Party` e `RunManager` pari pari, limitandomi a riscrivere la sola View.