### Model

- `Monster` (Interfaccia): È la classe che definisce cosa sa fare un mostro: farsi colpire, curarsi, guadagnare punti esperienza e restituire le proprie statistiche.
    
      
    
- `BasicMonster`: Implementa `Monster`. Qui dentro ho racchiuso l'incapsulamento dei Punti Vita: se il mostro subisce 100 danni ma ha solo 30 PV, la vita si ferma a 0 e il mostro va K.O. senza andare in negativo. Stessa cosa per le cure, che non possono superare i PV massimi.
    
      
    
- `MonsterStats` (Record): Raggruppa i cinque valori numerici base (`maxPv`, `attack`, `defense`, `magic`, `speed`). Essendo un record è immutabile; quando il mostro sale di livello, invece di modificare le variabili esistenti viene generato un nuovo record con i valori scalati verso l'alto.
    
      
    
- `MonsterType` (Enum): Rappresenta i 6 tipi (`FUOCO`, `ACQUA`, `ERBA`, `TERRA`, `BUIO`, `NORMALE`). Al suo interno implementa la matrice dei moltiplicatori (`getEffectiveness`), restituendo 2.0 per il danno efficace, 0.5 per quello non efficace e 1.0 per il danno neutro.
    
      
    
- `Move` e `MoveEffect`: Una mossa è composta da un nome e da una strategia di effetto. L'interfaccia `MoveEffect` definisce il metodo di esecuzione, mentre `DamageEffect` calcola matematicamente il danno effettivo combinando attacco, difesa avversaria e bonus elementale.
    
      
    
- `BattleManager`: Riceve i due mostri che combattono. Il suo compito principale è ordinare le azioni in base alla velocità (`speed`) e fermare il flusso non appena uno dei due contendenti esaurisce i punti vita.
    
      
    
- `Party`: Contiene i mostri del giocatore. Impedisce che vengano inseriti più di 3 mostri e blocca l'operazione di rimozione se l'utente tenta di liberare l'unico membro rimasto.
    
      
    
- `RunManager`: Tiene il conto dello stage attuale, decide se la stanza corrente è un'orda o una boss fight e genera i nemici richiamando la factory.
    
      
    

### View e Controller

- `App`: Estende `Application` di JavaFX e funge da finestra principale (`Stage`), gestendo il passaggio da una scena all'altra.
    
      
    
- `RetroButton`: Una classe che estende il normale `Button` di JavaFX applicando uno stile scuro uniforme con bordi evidenziati ed effetti visivi al passaggio del mouse, evitando di dover ripetere le stesse righe di stile per ogni singolo tasto.
    
      
    
- `BattleSpriteView`: Si occupa di mostrare a video lo spritesheet del mostro, ritagliando le coordinate dei frame per le animazioni (idle, attacco, danno, morte) e gestendo il ribaltamento orizzontale (`scaleX`) per orientare correttamente i mostri alleati e i boss.
    
      
    
- `AudioManager`: Carica i brani musicali come risorse interne e ne controlla la riproduzione in loop continuo impostando il volume.