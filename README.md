# Librex

**Fatture elettroniche, incassi, uscite e una stima delle tasse, per chi lavora in proprio con la partita IVA.**
Pensato per i freelance in regime forfettario (va bene anche per l'ordinario). È un'app per il tuo computer: i dati restano lì, non su un servizio online.

![Il cruscotto di Librex, con dati di esempio](docs/cruscotto.jpg)

## Scarica

| Il tuo computer | Scarica |
| --- | --- |
| Mac con chip Apple (M1, M2, M3, M4…) | **[Librex per Mac Apple](https://github.com/peppelaria/librex-releases/releases/latest/download/Librex-Mac-Apple-Silicon.dmg)** |
| Mac con processore Intel | **[Librex per Mac Intel](https://github.com/peppelaria/librex-releases/releases/latest/download/Librex-Mac-Intel.dmg)** |
| Windows 10 e 11 | **[Librex per Windows](https://github.com/peppelaria/librex-releases/releases/latest/download/Librex-Windows.exe)** |

Non sai che Mac hai? Menu Apple → **Informazioni su questo Mac**: se alla voce «Chip» c'è *Apple M…* prendi il primo, se c'è «Processore» *Intel* il secondo.

Le novità di ogni versione sono nella pagina delle [versioni](https://github.com/peppelaria/librex-releases/releases).

## Primo avvio

Librex è firmato, ma non con il certificato a pagamento di Apple o Microsoft: per questo la prima volta il computer chiede conferma. Serve solo una volta, gli aggiornamenti poi si installano dall'app.

**Mac**

1. Apri il file `.dmg` e trascina **Librex** nella cartella **Applicazioni**.
2. Apri Librex dalla cartella Applicazioni. Il Mac avvisa che non può verificarlo: premi **Fine** (non «Sposta nel Cestino»).
3. Apri **Impostazioni di Sistema → Privacy e sicurezza**, scorri fino in fondo e premi **Apri comunque** accanto a Librex, poi conferma con la password del Mac.

**Windows**

1. Apri `Librex-Windows.exe`.
2. Se compare «Windows ha protetto il PC», premi **Ulteriori informazioni** e poi **Esegui comunque**.
3. Segui l'installazione, poi apri Librex.

Al primo avvio scegli **Inizia da zero**: Librex ti chiede i dati fiscali (nome, partita IVA, indirizzo, regime) e ti guida nei passi successivi.

## Cosa fa

- **Fatture elettroniche.** Le prepari in pochi campi (o duplichi quella del mese scorso), Librex calcola rivalsa INPS e bollo e crea il file XML. Puoi inviarle allo SdI con la tua PEC, oppure esportare l'XML e caricarlo tu sul portale dell'Agenzia delle Entrate.
- **Incassi e solleciti.** Vedi chi ti deve pagare e da quanto tempo; segni l'incasso con un clic e prepari il testo del sollecito.
- **Uscite e fatture ricevute.** Registri le spese; le fatture dei fornitori le legge dalla PEC o dallo zip scaricato dal portale.
- **Tasse.** Una stima di imposta e contributi INPS, quanto mettere da parte di ogni incasso e le scadenze (saldo, acconti, bollo).
- **Per il commercialista.** Uno zip con gli XML dell'anno, i registri in CSV e un riepilogo in PDF.
- **Backup.** Una copia al giorno, anche in una cartella sincronizzata (iCloud Drive, Google Drive, Dropbox…).

![Una fattura in Librex, con dati di esempio](docs/fattura.jpg)

Le stime delle tasse sono indicative: non sostituiscono il commercialista, formule e parametri vanno verificati con lui.

## I tuoi dati

- Fatture, uscite e archivio restano sul tuo computer. Librex non ha un server e non manda i tuoi dati a nessuno.
- Si collega a internet solo per leggere la tua casella PEC, per inviare allo SdI le fatture che decidi di inviare e per controllare se c'è una versione nuova (qui su GitHub).
- La password della PEC sta nel portachiavi del sistema, non nel database.

## Aggiornamenti

Librex controlla da solo se c'è una versione nuova e ti propone di installarla. Sul Mac puoi controllare anche dal menu **Librex → Controlla aggiornamenti…**.

---

Questa pagina contiene solo gli installer e gli aggiornamenti; il codice di Librex è in un repository privato. Le schermate usano dati di esempio.
