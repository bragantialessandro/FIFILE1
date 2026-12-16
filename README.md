# FIFILE1 - Simulatore di campionato

Programma in Java che simula un campionato di calcio a 16 squadre.
Scegli una squadra, gioca le 30 giornate e arriva fino aalla fine.

## Funzionalità

- carica le squadre da un file JSON (il calendario viene caricato in automatico)
- simula una giornata alla volta con il pulsante **prossima partita**
- classifica sempre aggiornata, con colori per le zone:
  - blu: 1° posto (promozione diretta)
  - verde: 2°–5° (playoff)
  - arancione: 13°–15° (playout)
  - rosso: 16° (retrocessione diretta)
  - la tua squadra è in grassetto, con ➤ davanti al nome
- riquadro con l'ultima partita giocata dalla tua squadra
- playoff e playout a eliminazione diretta, giocati a turni se la tua squadra è coinvolta
- avviso finale: campionato vinto, promozione, retrocessione o salvezza
- salvataggio dello stato della stagione in un file JSON

## Requisiti

- JDK 8 o superiore
- NetBeans (progetto creato con NetBeans)
- Libreria [Gson](https://github.com/google/gson) aggiunta al progetto

## Come si usa

1. apri il progetto in NetBeans e controlla che Gson sia tra le librerie.
2. avvia la classe `FIFILE1`.
3. premi **carica file** e scegli il file JSON delle squadre.
4. scegli la tua squadra dal menu a tendina e premi **inizia**.
5. premi **prossima partita** per giocare una giornata alla volta.
6. a fine campionato, se sei nei playoff o nei playout, continua con **prossima partita** per giocare gli spareggi.
7. con **salva percorso** salvi la stagione in un file JSON.

## File necessari

| File / cartella           | Contenuto                                                                         |
| ------------------------- | --------------------------------------------------------------------------------- |
| file delle squadre (JSON) | `id`, `nome`, `stemma`, `forza` di ogni squadra                                   |
| `Calendario.json`         | nella cartella del progetto o in quella sopra: giornata, squadre di casa e ospite |
| cartella `Promozione/`    | gli stemmi, un file `NomeSquadra.png` per ogni squadra                            |

## Regole

- vittoria 3 punti, pareggio 1, sconfitta 0.
- a parità di punti conta la differenza reti.
- i gol dipendono dalla forza delle squadre e dal fattore campo (se la forza,defaut=75).
- **Playoff**: semifinali 2ª-5ª e 3ª-4ª, poi finale. La vincente sale di categoria.
- **Playout**: la 16ª retrocede. La 14ª e la 15ª si sfidano, la perdente affronta la 13ª e chi perde retrocede.
- Se una sfida finisce in pareggio, decidono i rigori.

## Struttura del progetto

| Classe           | Compito                                                 |
| ---------------- | ------------------------------------------------------- |
| `FIFILE1`        | avvia il programma                                      |
| `FormCampionato` | finestra e logica del campionato                        |
| `Squadra`        | dati e statistiche di una squadra                       |
| `Partita`        | dati di una partita                                     |
| `StatoStagione`  | stato della stagione (classifica, calendario, giornata) |

## Progettazione

Tutti i documenti di progettazione sono nella cartella [Progettazione](Progettazione/).
