Per la struttura del progetto ho seguito il pattern MVC (Model-View-Controller). Il vincolo principale che mi sono imposto fin dall'inizio è stato quello di isolare del tutto il Model: nessuna classe della logica di gioco importa package di JavaFX (`javafx.*`) o classi multimediali. Il Model fa solo calcoli matematici e tiene traccia dello stato; la View disegna i componenti a schermo.

  

I package principali sono organizzati così:

  

- `it.unicam.cs.mpgc.rpg125935.model`: Contiene le regole pure del gioco.
    
      
    - `creatures`: Gestisce le statistiche dei mostri, i punti vita correnti e i tipi elementali.
        
          
        
    - `moves`: Gestisce le mosse e la logica di calcolo del danno.
        
          
        
    - `battle`: Il motore dello scontro che risolve i turni e determina la fine della battaglia.
        
          
        
    - `player`: La squadra (Party) limitata a 3 mostri e il giocatore con il suo inventario.
        
          
        
    - `core`: La classe `RunManager` che fa da macchina a stati per l'avanzamento dei round.
        
          
        
- `it.unicam.cs.mpgc.rpg125935.view`: Contiene l'interfaccia grafica. Invece di usare file FXML e SceneBuilder ho preferito costruire le schermate direttamente via codice Java (`MenuScreen`, `HubScreen`, `BattleScreen`, `PartyManagementScreen`). Questo mi ha permesso di personalizzare meglio i componenti senza dover sincronizzare fogli di stile esterni.
    
      
    
- `it.unicam.cs.mpgc.rpg125935.view.audio`: Contiene la classe `AudioManager` che gestisce i file MP3 tramite `MediaPlayer` senza sporcare le schermate grafiche.
    
      
    
- `it.unicam.cs.mpgc.rpg125935.save`: Gestisce l'Input/Output e la serializzazione dello stato del giocatore su file JSON.
    
      
    

### Flusso di comunicazione

Quando il giocatore clicca sul pulsante di un attacco in `BattleScreen`, la schermata non modifica direttamente la vita del mostro. Chiama invece il metodo `playTurn(...)` di `BattleManager`. Il `BattleManager` applica le formule del danno, aggiorna i PV interni e restituisce l'esito. A quel punto il controller della View legge i nuovi PV e aggiorna le barre della vita e il testo del log a schermo.