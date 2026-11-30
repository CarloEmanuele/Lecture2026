# Lecture 4 — Piano: analisi d'immagine I, dai pixel ai filtri

Notebook: [exercises_image_filters.ipynb](exercises_image_filters.ipynb) ·
[solutions_image_filters.ipynb](solutions_image_filters.ipynb)

## Il filo del discorso

Un'immagine di microscopia è una **misura**: una matrice di conteggi di fotoni. Valgono le stesse regole
delle Lecture 2 e 3:
- pochi fotoni danno pixel rumorosi, con SNR ≈ √λ come per gli UMI;
- filtrare aggrega i pixel vicini e scambia risoluzione con segnale;
- ciò che si **mostra** non è ciò che si **misura**.

Questa lezione resta al livello dei pixel; la Lecture 5 passa agli oggetti.

## Esercizi e risultati attesi (dalle soluzioni)

| # | Titolo | Messaggio |
|---|---|---|
| 1 | Un'immagine è una matrice di conteggi | Immagine a 12 bit salvata in 16: con il range pieno sembra nera. Valori 112–3885; i nuclei sono il 4,5% dei pixel; serve l'istogramma in scala log |
| 2 | Trasformazioni d'intensità | Stretch, gamma, log, equalizzazione (costruita dalla CDF, identica a skimage), CLAHE; istogrammi e curve T(r) |
| 3 | Anche i fotoni sono conteggi | SNR misurato ≈ √λ (23 con 1000 fotoni, 7 con 100); con 1 fotone domina il rumore della camera |
| 4a | Convoluzione a mano | Somma di immagini traslate pesate, identica a scipy; box, gaussiano, Sobel, laplaciano |
| 4b | Denoising | Mediano nettamente migliore sul sale e pepe (MSE 0,23 contro 1,5 di media e gaussiano); con rumore fotonico vince media/gaussiano. Curva MSE–σ a U con σ ottimo più grande a pochi fotoni, come la scelta del bin nella Lecture 2 |
| 5 | Dominio delle frequenze (accennato) | Spettri di sinusoidi; filtro gaussiano via FFT uguale a `gaussian_filter`; il notch filter toglie le righe periodiche (MSE 0,00001 contro 0,007 del blur) |
| 6a | Misurare dopo una trasformazione | Rapporto tra nucleo più e meno luminoso: 11,2 grezzo, 3,6 con gamma, 1,1 con equalizzazione. Il ranking resta con le trasformazioni globali, non con CLAHE (ρ = 0,82) |
| 6b | Saturazione | Esposizione ×4: 5 nuclei su 69 saturano; il rapporto misurato scende fino a 2,3 invece di 4 |
| 6c | Illuminazione non uniforme | Con il vignetting il 22% dei nuclei cambia classe a soglia fissa. Il flat field di calibrazione corregge tutto, la stima dall'immagine stessa solo in parte |

## Dati

- **BBBC039** (`bbbc039_nuclei.npz`): 8 immagini con ground truth, condivise con la Lecture 5.
- **`human_mitosis`** di scikit-image: incluso nei dati, quindi non serve scaricarlo.

## Collegamenti

- **Lecture 2:** √λ (es. 3) e bin size contro smoothing (es. 4b).
- **Lecture 5:** l'istogramma porta all'Otsu, lo smoothing alla segmentazione, l'illuminazione alle soglie
  locali, e la misura per nucleo (6a) alle feature.

## Se manca tempo

Tenere 1, 2, 4b, 5 (solo lo spettro e il notch) e 6a.
