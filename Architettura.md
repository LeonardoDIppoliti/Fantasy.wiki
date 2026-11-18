```
it.unicam.cs.mpgc.rpg106043
|
|--- main -> Main, GameWorld,GamePanel,GameFlow,AssetSetter,CollisionChecker,CombatHandler,KeyHandler,PlayerCamera,FixedSpawnSourde
|
|--- entity -> Entity,Character,Player,NPC,OldManNPC,Direction,RandomWalk,Stats,SpriteSet,MeleeAttack,Progression
|      |---monster -> Monster, MON_GreenSlime,MonsterRegistry
|
|---events -> EventHandler, GameEvent
|
|---tile -> Tile,TileDef,TileManager,TileMap
|
|---data -> SaveLoad, PlayerData,MonsterData, DataStorage
|
|---interfaces -> AttackAreaService,Camera,CombatListener,CombatService,DialogueService,
|                 EntityContext,EventService,GameSession,InputState,MonsterSpawner,MovementCollisionService,PlayerInput,PlayerProvider,
|                 SpawnSource,TileSizeProvider,UIContext,WorldView.
|
|---ui -> CombatFeedback,ScreenId,ScreenNavigator,UIHelper,UITheme
|    |--- component -> HealthBar,Message,MessageLog,SuperScreen,ChoiceScreen,MenuEntry,MenuCursor
|    |--- screen -> TitleScreen,PlayScreen,MenuScreen,ControlScreen,CharacterStatusScreen,DialogueScreen,GameOverScreen
|
_---resource -> SpriteLoader
```