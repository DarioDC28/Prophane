# Prophane

Atlante delle decorazioni profane del medioevo: cicli di affreschi a soggetto profano dell'Italia settentrionale, 1200–1499.

## File

- `index.html`: la pagina (interfaccia, mappa, redazione).
- `siti.json`: i siti e le schede degli ambienti.
- `testi.json`: i testi della pagina modificati dalla redazione.
- `base.json`: la base cartografica.

## Redazione

Il pulsante "Accedi" in basso a destra apre l'area di modifica. Si entra con l'utente GitHub e una chiave di accesso personale (fine-grained token) limitata a questo archivio, con permesso "Contents: Read and write". La chiave resta solo nel browser del dispositivo usato; "Esci" la cancella.

In modalità modifica i testi della pagina si correggono direttamente, le schede si modificano dal pulsante "Modifica la scheda" e i nuovi siti si aggiungono da "Nuovo sito". "Pubblica le modifiche" salva `siti.json` e `testi.json` nell'archivio; il sito pubblico si aggiorna dopo qualche minuto.

## Citazione e dati aperti

Il file `CITATION.cff` contiene la citazione dell'atlante; ogni scheda della pagina dà anche la citazione del singolo ambiente, con indirizzo stabile (`#id-del-sito/numero-ambiente`) e data di consultazione. Dalla sezione «Fonti, crediti e citazione» si scaricano i dati in CSV, GeoJSON e JSON. Licenza: vedi `LICENSE.md`.

Per avere un DOI: collegare questo archivio a Zenodo (zenodo.org, accesso con GitHub, sezione GitHub, attivare `DarioDC28/Prophane`) e pubblicare una «release» su GitHub; Zenodo ne archivia una copia con DOI usando i metadati di `.zenodo.json`.

## Crediti

Confini amministrativi ISTAT 2026 via openpolis/geojson-italy (CC-BY); laghi, fiumi e paesi confinanti da Natural Earth (pubblico dominio); carattere UnifrakturMaguntia (SIL Open Font License); mappa realizzata con MapLibre.
