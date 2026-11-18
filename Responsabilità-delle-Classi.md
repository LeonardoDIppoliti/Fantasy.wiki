## main
* Main - avvia di swing sul thread grafico e crea la finestra
* GamePanel - timer di gioco, disegno e assemblaggio di tutti i componenti
* GameWorld - stato del mondo (giocatore, NPC, mostri): aggiornamento e disegno
* GameFlow - transizione di sessione : nuova partita, carica, riprova, titolo, uscita
* CollisionChecker - collisioni con tile, entità e attacco
* CombatHandler - Regole combattimento e notifica UI tramite listener
* AssetSetter - all'avvio o dopo un caricamento del salvataggio posiziona NPC e mostri
* FixedSpawnSource - sorgente di spawn con posizioni fisse
* Keyhandler - traduce i tasti in input, il flag *tenere premuto* per movimento e il flag *premuto una volta* per menu ed interazioni
* PlayerCamera - converte coordinate del mondo in coordinate dello schermo 

## entity
* Entity - classe base : posizione, animazione, movimento , collisioni e disegno
* Character - statistiche, danno , invincibilità temporanea
* Player - input, attacco, interazioni e progressione
* NPC , OldManNPC - camminata casuale e dialoghi 
* Progression - livello, esperienza e soglia successiva
* MeleeAttack - piccola macchina a stati dell'attaco (carica,colpo,fine)
* RandomWalk - cambio direzione casuale ad intervalli implementato da NPC e monstri
* Direction - direzione con spostamento
* Stats - statistiche base
* SpriteSet - sprite per direzione
* Monster - classe base dei mostri: morte animata, barra della vita ed esperienza data al giocatore 
* MON_GreenSlime - statistiche, sprite e reazione al colpo subito
* MonsterRegistry - crea un mostro dal nome e ricava il nome da un mostro (per il salvataggio)
## events
* EventHandler - tile del mondo con un effetto
* GameEvent - registra tali eventi come dati
## tile
* Tile - immagine e collisione di un tile
* TileDef - definizione di un tile
* TileManger - associa un indice ad un tile, risponde se un tile è solido e disegna soli i tile visibili
* TileMap - dati della mappa letti da file
## data
* SaveLoad - salva e carica la partita
* DataStorage, PlayerData, MonsterData - contenuto serializzabile del salavataggio 
## resource
* SpriteLoader - carica e scala le immagini
## ui
* ScreenNavigator - Registra le Schermate e gestisce i passaggi tra loro
* SuperScreen , ChoiceScreen - base delle schermate e base delle schermate a voci con cursore
* MenuCursor - cursore che cicla manualmente tra la prima e l'ultima voce di una schermata
* TitleScree, PlayScreen, DialogueScreen, GameOverScreen, MenuScreen, CharacterStatusScreen, ControlsScreen - una classe per schermata
* Message , MessageLog - messaggi a schermo temporanei
* CombatFeedback - traduce eventi di combattimento in messaggi e dialoghi
* HelathBar, UIHelper , UITheme - disegno condiviso (barre, finestre e testo) e costanti per colori e dimensione font e finestre