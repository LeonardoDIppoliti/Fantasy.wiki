## S — Single Responsibility
* CombatHandler contiene le regole di combattimento, CombatFeedback si occupa dei messaggi.
* GameWorld gestisce lo stato del mondo
* GameFlow gestisce le transizioni di sessione
* GamePanel è solo Swing e assemblaggio
* TileMap (dati), TileManager (tile e disegno), SpriteLoader (immagini) sono separati.

## O — Open/Closed
* Nuova voce di menu : aggiungi una riga nella lista di MenuEntry.
* Nuovo mostro : aggiungi una classe e una riga in MonsterRegistry.
* Nuovo evento : aggiungi una riga in eventHandler.registerEvent() e EventHandler non cambia.

## L — Liskov Substitution
* Ogni Screen è sostituibile nel ScreenNavigator, ogni Monster in GameWorld e MonsterRegistry, ogni SpawnSource in AssetSetter.
* Le gerarchie sono costruite perché le sottoclassi non disattivino comportamenti ereditati: NPC non ha statistiche (non estende Character)

## I — Interface Segregation
* Interfacce da pochi metodi.
* MovementCollisionService e AttackAreaService separano ciò che serve a muoversi da ciò che serve ad attaccare

## D — Dependency Inversion
* Entity, NPC, Monster, Player e le schermate non conoscono GamePanel
* AssetSetter riceve SpawnSource nel costruttore.
* CombatHandler notifica CombatListener, quindi non conosce la UI.
* EventHandler riceve gli effetti come Runnable, quindi non conosce SaveLoad né i dialoghi.
