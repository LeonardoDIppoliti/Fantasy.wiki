## Formato
Serializzazione Java in un file `save.dat` nella cartella di lavoro Non è nelle risorse perché il classpath è in sola lettura.

## Cosa si salva
Non si serializzano gli oggetti di gioco (contengono immagini e riferimenti a Swing, non serializzabili), ma solo dati semplici:

## Flusso
* Salvataggio: la pozza di cura chiama SaveLoad.save(). I mostri in fase di morte sono esclusi, perché al caricamento risulterebbero vivi.
* Caricamento: SaveLoad.load() restituisce true o false. Se il file manca o è danneggiato, il titolo resta attivo e il gioco non si interrompe. In caso di successo GameFlow passa alla schermata di gioco.
* Ricostruzione dei mostri: AssetSetter.spawnMonsters(...) usa il MonsterRegistry, lo stesso percorso dello spawn iniziale.
