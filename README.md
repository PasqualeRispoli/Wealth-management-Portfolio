# Portafoglio pensionistico a tre asset

Il [notebook stable](retirement_portfolio_skfolio_vine_stable.ipynb) studia quanto si riesca a mantenere un portafoglio vicino ai pesi desiderati usando solo nuovi versamenti, senza vendere. Confronta 20 allocazioni sui dati storici e sugli stessi scenari simulati.

## Avvio in VS Code

Se hai già configurato `myvenv`, apri il notebook e usa **Seleziona kernel** in alto a destra. Scegli **Python 3.12 (retirement-skfolio)** oppure l'interprete `myvenv\Scripts\python.exe` della cartella del progetto. Il Python 3.12 globale può avere librerie diverse.

Per una nuova installazione su Windows servono Python 3.12 e le estensioni Python e Jupyter di VS Code. Esegui questi comandi in PowerShell dalla cartella del progetto.

```powershell
py -3.12 -m venv myvenv
.\myvenv\Scripts\python.exe -m pip install "skfolio==1.0.0" "yfinance==1.6.0" numpy pandas scipy matplotlib plotly ipykernel
.\myvenv\Scripts\python.exe -m ipykernel install --user --name retirement-skfolio --display-name "Python 3.12 (retirement-skfolio)"
```

Il file `requirements.txt` contiene solo parte delle dipendenze. Il comando sopra include anche le librerie per dati, grafici e ottimizzazione.

Seleziona il kernel, riavvialo e scegli **Esegui tutto**. Nella sezione 1 verifica che il percorso stampato dopo `Python:` punti a `myvenv`. Il download dei prezzi da Yahoo Finance richiede una connessione Internet. Una nuova esecuzione può sovrascrivere i risultati precedenti.

## Parametri iniziali

La sezione 2 del notebook definisce gli strumenti e i parametri del piano.

| Componente | Ticker Yahoo Finance | Peso iniziale |
|---|---|---:|
| Azioni globali | `IUSQ.DE` | 65% |
| Obbligazioni globali con copertura in euro | `EUNA.DE` | 25% |
| Oro fisico | `EGLN.L` | 10% |

Il piano parte da **30.000 €** e aggiunge **600 € ogni trimestre**. A ogni versamento l'algoritmo calcola gli acquisti che avvicinano il portafoglio ai pesi obiettivo. Il notebook confronta questa regola con acquisti in proporzione ai pesi iniziali e con altre frequenze di versamento, mantenendo fisso il totale annuo di 2.400 €.

## Dove trovare i risultati

Il notebook salva le tabelle e i grafici in `output_portfolio/`. Per una prima lettura, apri `primary_decision_table.csv` e confronta la ricchezza finale mediana, il quinto percentile e la perdita massima storica.

| File o cartella | Contenuto |
|---|---|
| `primary_65_25_10_*.csv` | Evoluzione del capitale, pesi e acquisti del portafoglio di riferimento |
| `historical_allocation_grid.csv` | Risultati storici delle allocazioni alternative |
| `vine_future_allocation_grid.csv` | Distribuzione del capitale finale su 2.000 percorsi simulati a 30 anni |
| `secondary_*.csv` | Pesi e stabilità delle strategie ottimizzate, con eventuali errori del risolutore |
| `robustness/` | Test su periodi successivi a quelli usati per stimare i modelli |
| `extended_backtest/` | Storico esteso con strumenti sostitutivi e indicazione della fonte |
| `crisis_simulation/` | Perdite e tempi di recupero su 5.000 scenari di crisi a cinque anni |
| `images/` | Grafici e diagnostica interattiva della Vine Copula in HTML |

## Come interpretare i risultati

Il **TWR** misura la performance della strategia depurata dai versamenti. Lo **XIRR** tiene conto degli importi e delle date dei flussi di cassa. Il **PAC gap** misura quanto i pesi si discostano dall'obiettivo dopo gli acquisti.

La Vine Copula modella la dipendenza tra gli asset. La simulazione a 30 anni tratta i rendimenti giornalieri successivi come indipendenti. Il test di crisi usa invece blocchi storici di 21 sedute e misura il recupero sul TWR, così i versamenti non anticipano artificialmente la data di recupero.

Le simulazioni dipendono dai dati disponibili e dalle ipotesi del modello. Se mancano risultati di una strategia secondaria, consulta i file `*failures.csv` prima di valutarne la stabilità.
