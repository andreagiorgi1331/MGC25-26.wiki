# Funzionalità Implementate

Una partita tipica a MonsterRogue funziona come un loop continuo diviso in stanze sequenziali:

  

1. **Creazione partita e scelta dello Starter:** All'avvio inserisco il nome del giocatore e scelgo uno tra tre mostri base (Funghetto per il tipo Erba, Cerbero per il tipo Fuoco, Rimuru per il tipo Acqua). Ciascuno parte con statistiche base leggermente potenziate per reggere le prime stanze e un set di mosse dedicate (compresa una mossa di copertura per non restare bloccati contro il tipo avverso).
    
      
    
2. **L'Accampamento (Hub):** È la schermata intermedia tra una battaglia e l'altra. Da qui posso vedere lo stato del mostro attivo, accedere alla gestione della squadra, salvare la partita su disco oppure premere il pulsante per passare allo scontro successivo.
    
      
    
3. **Il Combattimento 1v1:** Il sistema mette a confronto il mostro attivo del giocatore e quello generato per la stanza corrente. Durante ogni turno scelgo una tra le 4 mosse a disposizione. Il sistema confronta la statistica di Velocità (`speed`) per stabilire chi sferra il primo colpo. Se il difensore sopravvive, contrattacca immediatamente durante lo stesso turno. Il danno tiene conto delle statistiche di attacco/difesa e della tabella delle debolezze elementali.
    
      
    
4. **Ricompense e Reclutamento:** Se batto il nemico, il mio mostro guadagna punti esperienza e sale di livello appena supera la soglia necessaria. Inoltre, se la squadra ha ancora posti liberi (massimo 3 creature), posso scegliere se reclutare il mostro appena sconfitto oppure prendere una Pozione Salute. Se la squadra è già piena (3/3), il gioco mi assegna in automatico la pozione.
    
      
    
5. **Boss Fight:** Ogni 5 round (quindi al round 5, 10, 15 e 20) incontro un Boss dedicato (Golem, Minotauro, Guardiano e infine il Re Demone). I boss hanno statistiche elevate, non possono essere reclutati e quando vengono sconfitti rilasciano ricompense speciali come la Mega-Cura e oggetti per salire subito di livello.
    
      
    
6. **Gestione Squadra:** In qualsiasi momento nell'Hub posso cambiare il mostro titolare, usare le pozioni dall'inventario per curare i compagni feriti o liberare un mostro. Ho impostato una regola di sicurezza rigida: non è possibile liberare l'ultimo mostro rimasto in squadra.
    
      
    
7. **Audio di sottofondo:** Il gioco riproduce in loop tre tracce audio distinte a volume moderato (menu/hub, battaglie ordinarie e boss fight), gestite in modo da non ripartire da capo ogni volta che si cambia schermata.