```
it.unicam.cs.mpgc.rpg126043
├── main        Main, GamePanel, GameWorld, GameFlow, CollisionChecker,
│               CombatHandler, AssetSetter, FixedSpawnSource, KeyHandler, PlayerCamera
├── entity       Entity, Character, Player, NPC, NPC_OldMan, Direction, Stats, SpriteSet, RandomWalk, Progression, MeleeAttack  
|    └─monster   Monster, MON_GreenSlime, MonsterRegistry
├── events       EventHandler, GameEvent
├── tile         Tile, TileDef, TileMap, TileManager
├── data         SaveLoad, DataStorage, PlayerData, MonsterData
├── interfaces   contratti tra i package (Camera, CombatService, WorldView, ...)
├── ui           ScreenNavigator, UIHelper, UITheme, CombatFeedback, ScreenId
|   ├─ component  ChoiceScreen, HealthBar, MenuCursor, Message, MessageLog, MenuEntry, SuperScreen
|   └─ screen    TitleScreen, PlayScreen, MenuScreen, ControlScreen, CharacterStatusScreen, GameOverScreen, DialogueScreen
└── resource     SpriteLoader
```