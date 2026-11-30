# Lecture 5 — Piano: analisi d'immagine II, dai pixel agli oggetti

Notebook: [exercises_segmentation.ipynb](exercises_segmentation.ipynb) ·
[solutions_segmentation.ipynb](solutions_segmentation.ipynb)

## Il filo del discorso

Dai pixel agli **oggetti** in due passi:
1. **segmentazione**: quali pixel appartengono a quale oggetto;
2. **riconoscimento**: che cosa è ogni oggetto, a partire da feature e un classificatore.

Entrambi vanno **valutati contro una ground truth** e con le repliche giuste: gli oggetti della stessa immagine
non sono indipendenti, come le cellule e i bin delle Lecture 2–3.

## Esercizi e risultati attesi (dalle soluzioni)

| # | Titolo | Messaggio |
|---|---|---|
| 1 | Otsu a mano | Varianza tra classi dalle somme cumulative, identico a skimage; Dice 0,92 (Li 0,93, triangle 0,84) |
| 2 | Dalla maschera agli oggetti | Le componenti connesse sottostimano quasi sempre (nuclei che si toccano). L'immagine 1 trova 17 nuclei su 69: Otsu perde i nuclei deboli quando la luminosità varia 10 volte |
| 3 | Watershed | Trasformata distanza → picchi → watershed. Con `min_distance` 2 si hanno 292 oggetti, con 7 si arriva a 158 (GT 156): sovra- contro sotto-segmentazione |
| 4 | Valutazione | Matching IoU > 0,5 con una sola `bincount`. F1 medio 0,71 (componenti) contro 0,79 (watershed) |
| 5 | Cellpose (opzionale) | F1 0,91 con diametro automatico, 0,88 con il diametro "vero": meglio della pipeline classica, soprattutto in recall |
| 6 | Un nucleo o un ammasso? | `regionprops`; classi dalla GT: 657 singoli, 75 ammassi, 18 altro. La regola "solidity < 0,9" ha accuratezza 0,90 |
| 7 | Cellule del sangue | Random forest: 79% sui pixel grezzi, 85% su 10 feature (caso 12,5%). Contano frazione di nucleo, area e colore; si confondono soprattutto i granulociti immaturi |
| 8a | La metrica decide il vincitore | F1 in funzione della soglia IoU, da 0,5 a 0,95 |
| 8b | 90% che non vuol dire niente | "Mai ammasso" ha accuratezza 0,90 ma bilanciata 0,50. La regola arriva a 0,87 bilanciata; il random forest (CV per immagine) ha precisione più alta e recall più bassa |

## Dati

- **BBBC039** (stesse 8 immagini della Lecture 4).
- **BloodMNIST** 64 × 64, sottoinsieme bilanciato: 100 immagini per classe per il training e 40 per il test.

## Cellpose

Cellpose 3.1 con il modello `nuclei`: 25 MB, circa 12 secondi a immagine su CPU. Si installa con
`micromamba install -n lectures2026 -c conda-forge "cellpose=3.1" pytorch-cpu`. Se manca, l'esercizio 5 viene
saltato senza errori. Ho scelto la 3.1 e non la 4 (Cellpose-SAM) perché la 4 scarica un modello di circa
1 GB ed è lenta su CPU.

## Spunti di discussione

- **Confronto equo:** la pipeline classica ha un `min_distance` scelto a mano, Cellpose il diametro. In più
  Cellpose è stato addestrato su immagini pubbliche, che potrebbero somigliare a BBBC039.
- **Feature contro rete:** una CNN su tutto BloodMNIST arriva a ~95%. Le feature però sono interpretabili.

## Se manca tempo

Tenere 1, 3, 4, 5 (se installato) e 7.
