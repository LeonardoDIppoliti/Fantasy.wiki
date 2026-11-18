## Interfacce
* TileSizeProvider - dimensione del tile
* PlayerProvider - accesso al giocatore
* EntityContext - ciò che serve a un'entità (tile, camera, collisioni)
* UIContext  - ciò che serve a una schermata (dimensioni, giocatore)
* WorldView - giocatore, NPC e mostri
* Camera - conversione coordinate e area visibile 
* MovementCollisionService - controlli di collisione per muoversi 
* AttackAreaService - ricerca dei bersagli di un attacco 
* CombatService - contatto mostro-giocatore e colpo del giocatore 
* CombatListener - eventi di combattimento (metodi `default`)
* DialogueService - mostrare un testo di dialogo 
* EventService - controllo degli eventi del mondo 
* PlayerInput - input di movimento e azione
* InputState - eventi dei menu 
* GameSession - azioni di sessione
* SpawnSource - origine delle posizioni di spawn
* MonsterSpawner - ricreare i mostri da dati

## Estensioni
* EntityContext estende TileSizeProvider
* UIContext estende PlayerProvider e TileSizeProvider
* WorldView estende PlayerProvider
