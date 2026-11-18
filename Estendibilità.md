## Aggiungere un nuovo mostro
1. Creare una classe che estende Monster (statistiche, sprite, comportamento).
2. Registrarla in MonsterRegistry: register("bat", MON_Bat.class, MON_Bat::new);
3. Usare il nome "bat" nelle posizioni di spawn.

## Cambiare dove nascono i mostri
Implementare SpawnSource (per esempio zone casuali o lettura da file) e passarla ad AssetSetter in GamePanel.setUpGame().

## Aggiungere un NPC
Estendere NPC con nome, velocità, frasi e sprite, come NPC_OldMan, e posizionarlo in SssetSetter.

## Aggiungere una schermata
1. Estendere SuperScreen (o ChoiceScreen per un menu).
2. Aggiungere il suo identificatore nell'enum delle schermate.
3. Registrarla con registerScreen.

## Aggiungere una voce di menu
Una riga nella lista delle voci della schermata.

## Aggiungere un tipo di tile
Una riga in TileDef dentro TileManager (indice, immagine, collisione).
