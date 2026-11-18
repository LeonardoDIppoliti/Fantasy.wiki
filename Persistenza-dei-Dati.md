Serializzazione in un file save.dat nella cartella di lavoro.
Ciò che viene salvato sono le statistiche e la posizione del giocatore e la posizione e vita dei mostri.

## Processo
* Salvataggio: la pozza di cura richiama SaveLoad.save() 
* Caricamento: SaveLoad.load() restituisce false in caso di mancanza del file di salvataggio e true in caso contrario
