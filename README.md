# Analisi e Previsione dell'Andamento del COVID-19 in Italia mediante Regressione Lineare

## Obiettivo

Il progetto mira ad analizzare i dati storici dei casi di COVID-19 in Italia per comprendere le tendenze e i modelli di diffusione del virus. Successivamente, si prefigge di utilizzare questi dati per costruire un modello di regressione lineare per prevedere l'andamento futuro dei casi.

### Raccolta e Preparazione dei Dati
Verranno raccolti dati affidabili e aggiornati sui casi di COVID-19 in Italia, inclusi il numero di casi confermati, guariti e decessi. I dati verranno puliti e preparati per l'analisi, gestendo eventuali valori mancanti o incoerenti.

### Analisi Esplorativa dei Dati
Attraverso metodi statistici e di visualizzazione, verranno esaminati i dati per identificare modelli, anomalie e correlazioni. Si esploreranno vari fattori come la distribuzione geografica dei casi, l'andamento nel tempo, e l'impatto di eventuali interventi pubblici.

### Sviluppo del Modello di Regressione Lineare
Utilizzando tecniche di regressione lineare, verrà sviluppato un modello per prevedere il numero futuro dei casi di COVID-19. Questo modello considererà vari fattori, come le tendenze recenti, le misure di lockdown, e la stagionalità.

### Validazione e Testing del Modello
Il modello sarà validato e testato per garantire la sua affidabilità e accuratezza. Ciò include l'utilizzo di tecniche come la convalida incrociata e l'analisi dei residui.

### Risultati e Discussione
I risultati della previsione verranno presentati insieme a una discussione critica sulla loro affidabilità e sulle potenziali implicazioni. Si esamineranno anche i limiti del modello e le aree di possibile miglioramento.

### Impatto e Applicazioni
Il progetto mira a fornire previsioni utili per pianificatori e responsabili delle politiche sanitarie, contribuendo a una migliore preparazione e risposta alle future ondate di COVID-19.

### Considerazioni Etiche e di Privacy
Si presterà particolare attenzione alla gestione etica dei dati e al rispetto della privacy degli individui, in conformità con le normative vigenti.

Il progetto combina l'analisi statistica con modelli predittivi avanzati per offrire una visione dettagliata dell'andamento del COVID-19 in Italia, fornendo strumenti preziosi per affrontare efficacemente la pandemia.

## Dati

I dati vengono scaricati direttamente dal repository ufficiale della Protezione Civile: [pcm-dpc/COVID-19](https://github.com/pcm-dpc/COVID-19) (andamento nazionale, regionale e provinciale).

## Come eseguire

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook CovidStudy-rappresentation.ipynb
```

Eseguendo il notebook viene anche generata la mappa interattiva delle province in `output-image.html`.
