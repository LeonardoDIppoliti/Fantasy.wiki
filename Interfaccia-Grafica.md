## Tecnologia
Swing: un `JPanel` (`GamePanel`) disegna con `Graphics2D` e viene aggiornato da un `javax.swing.Timer` a 60 FPS.

## Schermate
| Schermata | Contenuto |
|---|---|
| `TitleScreen` | Titolo, sprite del giocatore, voci START GAME / LOAD GAME / QUIT |
| `PlayScreen` | Nome e barra della vita del giocatore, messaggi di combattimento |
| `MenuScreen` | Opzioni (ESC): statistiche, comandi, fine gioco |
| `CharacterStatusScreen` | Una riga per statistica |
| `ControlsScreen` | Elenco dei tasti |
| `DialogueScreen` | Finestra di dialogo, chiusa da ENTER |
| `GameOverScreen` | Vittoria (solo Quit) o sconfitta (Retry / Main Menu) |

## Come funziona
* **`ScreenNavigator`** tiene la schermata corrente. A ogni cambio scarta gli eventi di input in attesa, perché l'ENTER che ha aperto un dialogo non lo chiuda subito.
* **Ogni schermata separa logica e disegno**: `update(InputState)` per l'input, `draw(Graphics2D)` per il solo disegno.
* **`ChoiceScreen`** (Template Method) implementa cursore, ENTER ed ESC per titolo, menu e game over.
* **`UiTheme`** raccoglie colori, font e raggi, creati una volta sola invece che a ogni frame.

## Input
`KeyHandler` distingue due tipi di input dallo stesso tasto:
* **tenuto premuto** (movimento);
* **premuto una volta** (menu, dialoghi, azione): nasce solo al passaggio da rilasciato a premuto, quindi l'auto-ripetizione della tastiera non lo riattiva.
Gli eventi sono "consumati" alla lettura, così ogni pressione è vista da una sola parte del programma. Quando la finestra perde il focus tutti i tasti vengono rilasciati.

## Mondo di gioco
* `TileManager` disegna solo i tile visibili (circa 17×13 invece di 2500).
* `GameWorld` disegna le entità in ordine di Y crescente, così chi sta più in basso appare davanti.
* I mostri mostrano la barra della vita dopo un colpo, e lampeggiano mentre muoiono.