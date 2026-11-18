## S — Single Responsibility
* CombatHandler contiene le regole di combattimento, CombatFeedback si occupa dei messaggi.
* GameWorld gestisce lo stato del mondo, GameFlow le transizioni di sessione, GamePanel solo Swing e assemblaggio.
* TileMap (dati), TileManager (tile e disegno), SpriteLoader (risorse) sono separati.

## O — Open/Closed
* Nuova voce di menu : una riga nella lista di MenuEntry.
* Nuovo mostro : una classe e una riga in MonsterRegistry.
* Nuovo evento : una riga eventHandler.registerEvent(), EventHandler non cambia.

## L — Liskov Substitution
* Ogni Screen è sostituibile nel ScreenNavigator, ogni Monster in GameWorld e MonsterRegistry, ogni SpawnSource in AssetSetter.
* Le gerarchie sono costruite perché le sottoclassi non disattivino comportamenti ereditati: NPC non ha statistiche (non estende Character), e il tipo non si controlla con un intero ma con la classe stessa.

## I — Interface Segregation
* Interfacce da pochi metodi.
* MovementCollisionService e AttackAreaService separano ciò che serve a muoversi da ciò che serve ad attaccare

## D — Dependency Inversion
* Entity, NPC, Monster, Player e le schermate non conoscono GamePanel: dipendono da interfacce.
* AssetSetter riceve SpawnSource nel costruttore.
* CombatHandler notifica CombatListener, quindi non conosce la UI.
* EventHandler riceve gli effetti come Runnable, quindi non conosce SaveLoad né i dialoghi.
