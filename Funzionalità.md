## Esplorazione
* Mappa da 50x50 tile caricata da un file di testo da ('/Maps/world01.txt')
* Cameera centrata sul giocatore vengono disegnati solo i tile visibili su schermo
*Collisioni con muri, acqua, NPC e mostri

## Combattimento
* Combattimento corpo a corpo davanti al giocatore con Enter con una breve animazione di attacco
* Invincibilità temporanea sia al giocatore sia per i mostri, cosi un singolo attacco non toglie vita più volte
* I mostri colpiti si voltano nella direzione del colpo, quando muoiono lampeggiano per poi sparire
* Messaggi a schermo per uccisioni, danni inflitti ed esperienza ottenuta

## Progressione
*Ogni mostro ucciso da esperienza, raggiunta la soglia il giocatore sale di livello (più vita, attacco e difesa) e la soglia successiva aumenta

## Mondo
* **Slime verdi**: camminano a caso ed infliggono danno al contatto
* **Vecchio**: NPC che cammina e racconta frasi diverse ad ogni interazione
* **Pozza di cura**: interagengo cura il giocatore e salva la partita

## Flusso di gioco
* Schermata del titolo
* Menu opzioni con Esc
* **Vittoria** quando tutti gli slime sono stati sconfitti o **Game Over** quando la vita del giocatore va a 0, da Game over si può riprovare o tornare alla schermata del titolo

## Persistenza
*Salvataggio statistiche e posizione del giocatore, mostri ancora vivi. Il caricamento del salvataggio viene effettuato dal menu iniziale