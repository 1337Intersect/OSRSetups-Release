# OSR Setup Manager

**L'app del team Old Style Racing per Le Mans Ultimate.** Tiene in ordine i setup del team e li
installa nella cartella giusta, registra da sola la tua telemetria mentre guidi, ti fa rivedere
ogni giro contro il migliore, ti dice quanto imbarcare e quando fermarti, e mette sopra il gioco i
pannelli che servono in gara.

![La Home: il saluto sulla foto del team, l'ultima sessione, i setup e la classifica](images/01-home.png)

> **Versione attuale: 1.5.0-beta2.1** (versione di prova). La trovi in
> [Releases](../../releases), con le note di ogni versione.

---

## Indice

- [Cosa serve](#cosa-serve)
- [Installazione](#installazione)
- [Il primo avvio](#il-primo-avvio)
- [Com'è fatta l'app](#comè-fatta-lapp)
- [Home](#home)
- [Setup](#setup)
- [Sessioni](#sessioni)
- [Classifica](#classifica)
- [Strumenti gara](#strumenti-gara)
- [Ctrl+K, la ricerca](#ctrlk-la-ricerca)
- [Impostazioni](#impostazioni)
- [Admin](#admin)
- [Come si chiamano i file dei setup](#come-si-chiamano-i-file-dei-setup)
- [Cosa esce dal tuo PC](#cosa-esce-dal-tuo-pc)
- [Aggiornamenti](#aggiornamenti)
- [Se qualcosa non va](#se-qualcosa-non-va)
- [Dove l'app tiene i suoi file](#dove-lapp-tiene-i-suoi-file)

---

## Cosa serve

- **Windows 10 o 11 a 64 bit.**
- **Le Mans Ultimate** installato. Per ora l'app lavora solo con LMU.
- **Un account del team OSR.** Lo crea un admin del team; al primo accesso ti chiede di
  cambiare la password.
- Il componente **WebView2** di Microsoft, che è già presente su Windows 11 e su Windows 10
  aggiornato. Tutto il resto è dentro l'installer.

## Installazione

1. Vai in [Releases](../../releases) e scarica **`OSRSetupManager-win-Setup.exe`** dall'ultima
   versione.
2. Aprilo. L'app si installa per il tuo utente, senza chiedere i permessi di amministratore, e
   si avvia da sola.
3. Se Windows mostra «Windows ha protetto il PC», scegli **Ulteriori informazioni** e poi
   **Esegui comunque**: l'installer non è firmato con un certificato a pagamento.

Se preferisci non installare niente c'è anche **`OSRSetupManager-win-Portable.zip`**: lo
estrai dove vuoi e lanci l'app dalla cartella estratta.

## Il primo avvio

Dopo l'accesso l'app ti chiede tre cose, una volta sola. Tutto si cambia dopo, in Impostazioni.

1. **Dov'è Le Mans Ultimate.** Di solito la trova da sola. Se non ci riesce, scegli la cartella
   `UserData\player\Settings` dentro l'installazione del gioco.
2. **Le auto che guidi.** L'app le ricava dai tuoi giri degli ultimi 60 giorni; puoi anche
   sceglierle tu. Servono a mostrarti per prime i setup che ti interessano.
3. **L'overlay in gioco.** Puoi accenderlo subito o lasciarlo per dopo.

## Com'è fatta l'app

A sinistra c'è il menu, sempre uguale:

| Sezione | Cosa trovi |
|---|---|
| **Home** | come stai andando, in una pagina |
| **Setup** | Setup del team, Sul mio PC |
| **Sessioni** | Le mie sessioni, Replay e incidenti |
| **Classifica** | i tempi del team, pista per pista |
| **Strumenti gara** | Carburante e strategia, Overlay |
| **Admin** | Carica, Caricati, Utenti (solo per gli admin) |
| **Impostazioni** | cartelle, auto, aggiornamenti, preferenze |

In cima al menu c'è un riquadro che dice se LMU è aperto: quando entri in pista la telemetria
parte da sola, non devi premere niente.

---

## Home

La prima pagina racconta la tua ultima sessione. Il saluto e una frase sulla giornata («Ieri hai
corso a Barcellona: 8 giri in prova libera»), l'auto che hai guidato con il miglior giro scritto
in grande, i tre settori (in viola il tuo migliore) e la striscia dei giri: ogni barra è un giro,
più alta vuol dire più veloce.

Sotto trovi i **setup del team** per le auto che guidi, con lo stato nella tua cartella del
gioco (installato, da installare, versione nuova), e la **classifica** della pista dell'ultima
sessione, con quanto ti manca dal primo.

## Setup

### Setup del team

![Setup del team: l'auto, le piste e la matrice autore e versione](images/02-setup-del-team.png)

Scegli l'auto (con **Cambia**, dalle foto) e a sinistra vedi le piste dove il team ha caricato
setup, con il tuo miglior tempo e lo stato: *Installato*, *Da installare*, *Versione nuova*.
Aperta una pista, i setup sono in una matrice: una riga per autore e versione, una colonna per
**Qualifica**, **Gara** ed **Endurance**, e dentro lo stile (eSports, Safe, Comfort, Bagnato).

**Installa tutto** mette i file nella cartella che il gioco legge per quella pista; il dialogo
di installazione propone i più recenti di ogni autore. **Scarica ZIP** li salva dove vuoi.

### Sul mio PC

![Sul mio PC: due setup a confronto, con la frase che dice cosa cambia](images/03-sul-mio-pc.png)

I setup che hai nella cartella di LMU, raggruppati per pista e auto, con i valori che il gioco
stesso scrive nel file. Un clic su un file ne mostra i valori divisi per gruppo; un clic su un
secondo file li mette **a confronto**, A contro B, e una frase riassume la differenza («Otto
voci diverse. In B: più controllo di trazione e differenziale anteriore più chiuso»). In alto
vedi anche quale setup hai **in macchina** in questo momento.

## Sessioni

### Le mie sessioni

![Le mie sessioni, raggruppate per pista](images/04-le-mie-sessioni.png)

Tutto quello che hai guidato, registrato mentre guidavi. Le sessioni sono raggruppate per pista,
ognuna con la sua striscia di giri, e per ogni pista vedi quanto sei migliorato dal primo
all'ultimo giorno. Puoi filtrare per auto, pista e tipo di sessione.

### Una sessione

![Una gara: stint, gomme, freni, eventi sulla pista](images/05-una-sessione.png)

Aperta una sessione trovi i numeri che contano (miglior giro, consumo di carburante ed energia,
media con e senza soste), la striscia dei giri con le soste, e gli **stint** uno per uno: migliore,
media, consumi, usura gomme, e le curve di temperatura di gomme e freni. La mappa **Dove succede**
mette sulla pista ogni bloccaggio, pattinamento e uscita: dove i punti si addensano c'è la curva
da rivedere. **Calcola il carburante** porta i consumi di questa sessione in Carburante e strategia.

### Analisi del giro

![Analisi del giro: dove perdi, curva per curva](images/06-analisi-del-giro.png)

Clicca una barra della striscia e rivedi quel giro sulla pista, contro il riferimento che scegli
(il tuo migliore, o il giro di un compagno dalla Classifica). Il replay è al centro, con velocità,
marcia, gas e freno; **Colora per distacco** dipinge la pista di rosso dove perdi e di verde dove
guadagni.

- **Da vicino** segue l'auto e mostra le due traiettorie sulla larghezza vera della pista.
- **Pista intera** mostra tutto il giro.
- **3D** mette la telecamera dietro l'auto.

Dal basso salgono i pannelli: **Telemetria** (distacco, gas, freno, velocità, marcia), **Gomme**
e **Dove perdi**, che elenca le curve in cui il distacco cresce di più e dice il perché
(«Minima quasi uguale, ma perdi in uscita: riapri il gas più tardi»).

![La vista Da vicino, con le due traiettorie](images/07-analisi-da-vicino.png)

### Replay e incidenti

![Replay e incidenti: le gare salvate da LMU, con gli incidenti](images/08-replay-e-incidenti.png)

Le sessioni che LMU salva nei suoi file dei risultati, con gli incidenti di tutti i piloti: limiti
della pista, contatti, penalità, e una gravità complessiva. Puoi ordinarle per data, pista o
incidenti. **Analizza** apre la gara: la storia della corsa in cima, poi gli eventi in schede, i
tuoi per primi.

## Classifica

![La classifica del team a Silverstone](images/09-classifica.png)

Il miglior giro valido di ognuno, caricato a fine sessione, pista per pista e classe per classe.
A sinistra le piste con la tua posizione; in alto una frase su dove sei («sei quarto su quindici,
a 1,133 dal primo»). **Guarda il giro** apre il giro di un compagno nell'Analisi del giro, per
confrontarlo con il tuo.

Le varianti di pista con una strada diversa, come Fuji Classic senza la chicane, hanno una
classifica tutta loro.

## Strumenti gara

### Carburante e strategia

![Carburante e strategia: i piani di sosta](images/10-carburante-e-strategia.png)

Scrivi la durata della gara (o i giri) e l'app ti dice quanti giri saranno e come fermarti. Se
arrivi da una sessione, consumi, passo, corsia box e degrado sono già presi da lì. I piani
confrontano nessuna, una, due o tre soste, con il giro in cui fermarti, quanta energia imbarcare
e l'ora di arrivo; quello consigliato è evidenziato, quelli impossibili sono spiegati. **I conti**
mostra tutti i numeri usati.

**Leggi dal gioco** prende i valori dalla sessione di LMU aperta.

### Overlay

![Overlay: l'anteprima dello schermo e i pannelli](images/11-overlay.png)

I pannelli sopra il gioco mentre guidi: gomme (battistrada, carcassa, pressioni, vita), freni,
danni, bandiere, settori, classifica, mappa, marcia e velocità, pedali, carburante, energia
virtuale, sosta, storico giri, meteo. L'anteprima mostra dove stanno sul tuo schermo; per
ognuno scegli scala, ancoraggio e opacità.

- **Ctrl+Alt+O** accende e spegne l'overlay.
- **Ctrl+Alt+L** apre la disposizione, per spostare i pannelli anche mentre guidi.

L'overlay richiede LMU in **finestra senza bordi**: sopra lo schermo intero esclusivo Windows
non lascia disegnare nessuno.

## Ctrl+K, la ricerca

![Ctrl+K: piste, sessioni, setup e azioni](images/15-ctrl-k.png)

Da qualunque pagina, **Ctrl+K** apre la ricerca: piste, sessioni, setup del team e azioni
(«Carburante e strategia per Fuji Speedway Classic» apre la pagina con i consumi di quella
sessione). Frecce per muoverti, Invio per aprire, Esc per chiudere.

## Impostazioni

![Impostazioni](images/14-impostazioni.png)

In cima una frase dice se è tutto a posto. Poi:

- **Le Mans Ultimate**: la cartella dei setup e quella dei risultati delle gare.
- **Il tuo nome in LMU**: l'app lo impara da sola alla prima sessione, e serve a riconoscerti nei
  risultati delle gare online. Puoi anche scriverlo tu.
- **Versione**: quella che hai, **Ricevi le versioni di prova** e **Cerca aggiornamenti**.
- **Le auto che guidi**: scelte da sole dai tuoi giri, o scelte da te.
- **Da solo, quando entri in pista**: scaricare i setup del team per l'auto e la pista in cui
  entri (senza sovrascrivere i tuoi file), caricare i tuoi tempi in classifica, alleggerire l'app
  mentre guidi.
- **L'app su questo PC**: unità, scala dell'interfaccia, avvio con Windows, chiusura nella barra
  delle notifiche, modalità prestazioni, notifiche.

In fondo ci sono le **Novità** di ogni versione e **Rivedi il primo avvio**.

## Admin

Solo per gli admin del team.

### Carica

![Carica: auto e pista riconosciute dal nome dei file](images/12-carica.png)

Trascina i file `.svm` o uno ZIP, oppure sceglili dal disco. L'app legge l'auto dal file stesso
e dal nome ricava autore, versione, pista, tipo, stile e condizioni; li raggruppa per autore e
versione e ti fa correggere quello che serve. Se un file c'è già sul server lo dice, e lo
sostituisce solo se lo chiedi con **Sovrascrivi**. Prima di caricare vedi quanti sono pronti.

### Caricati

![Caricati: i setup del team, pista per pista](images/13-caricati.png)

I setup che hai caricato, per pista, per auto o dai più recenti, con **Installa**, **Scarica** ed
**Elimina** su ogni file e **Installa tutti** per una pista intera.

### Utenti

Aggiunge un pilota al team: nome, email facoltativa e ruolo. L'app propone una **password
provvisoria** da copiare e mandare al pilota, che la cambierà al primo accesso. Ruoli e revoche
si gestiscono dal sito del team.

---

## Come si chiamano i file dei setup

Carica ricava tutto dal nome del file, quindi conviene seguire lo schema dei setup del team:

```
AUTORE  VERSIONE  AUTO  PISTA  TIPO+STILE
HYMO    1.4.1     499P  POR    CQ
GO      V1.4.2    499P  HYP LB Q Safe
```

- **Autore**: `GO`, `GO4`, `HYMO`, `OSR`…
- **Versione**: quella di LMU per cui è fatto il setup (`1.4.1`, `V1.4.2`).
- **Pista**: una sigla, per esempio `LM` o `LMS` (Le Mans), `SPA`, `MON` (Monza), `IMO`
  (Imola), `FUJI`, `SEB` (Sebring), `COTA`, `BAH` (Bahrain), `QAT` (Lusail), `SIL`
  (Silverstone), `PR` e le sue varianti come `PR1A-V2` (Paul Ricard), `POR` o `PTM`
  (Portimão), `INT` (Interlagos), `BAR` (Barcellona), `DAY` o `DTN` (Daytona), `LAG`
  (Laguna Seca), `RATL` (Road Atlanta), `LB` (Long Beach).
- **Tipo e stile**, in due lettere: la prima è lo stile, la seconda il tipo.

  | Sigla | Significa |
  |---|---|
  | `EQ` / `ER` | eSports, Qualifica / Gara |
  | `SQ` / `SR` | Safe, Qualifica / Gara |
  | `CQ` / `CR` | Comfort, Qualifica / Gara |
  | `WQ` / `WR` | Bagnato, Qualifica / Gara |

  Vanno bene anche le forme estese: `Q Safe`, `R Esport`, `Endu`, `WET`.

Se l'app non riconosce qualcosa, la riga lo segnala e lo scegli tu dal menu.

## Cosa esce dal tuo PC

- La telemetria resta **sul tuo PC**. L'app la legge dalla memoria condivisa di LMU mentre guidi
  e la salva in un archivio locale.
- In **classifica** va solo il tuo **miglior giro valido** di ogni sessione, a fine sessione, e
  solo se l'opzione è accesa in Impostazioni. Con il giro va la sua telemetria, perché i compagni
  possano confrontarsi con te nell'Analisi del giro.
- Dal server del team arrivano i setup e la classifica. La password non viene salvata: l'app
  conserva solo il token di accesso, cifrato con la protezione dati di Windows.

## Aggiornamenti

L'app controlla da sola se c'è una versione nuova, la scarica e te la propone. In Impostazioni,
**Ricevi le versioni di prova** decide se vuoi anche le versioni di prova come questa beta: chi
ne usa già una continua a riceverle finché non passa a una versione stabile.

## Se qualcosa non va

- **«Cartella non trovata» o i setup non si installano.** In Impostazioni controlla la cartella di
  Le Mans Ultimate: deve essere `UserData\player\Settings` dentro l'installazione del gioco.
- **L'overlay non si vede.** LMU deve essere in finestra senza bordi, non a schermo intero
  esclusivo. Ctrl+Alt+O lo accende e lo spegne.
- **La telemetria non parte.** Il riquadro in cima al menu deve dire «Le Mans Ultimate aperto».
  La registrazione parte quando entri in pista, non nei menu del gioco.
- **L'app mostra «il renderer è andato in crash» e si riavvia.** È il componente di Windows che
  disegna l'interfaccia che si è chiuso: l'app riparte da sola. Se capita spesso e usi
  RivaTuner (RTSS), prova a escludere `msedgewebview2.exe` dal rilevamento di RTSS.
- **Per una segnalazione** manda il log del giorno (vedi sotto) a chi cura l'app.

## Dove l'app tiene i suoi file

| Cosa | Dove |
|---|---|
| L'app installata | `%LocalAppData%\OSRSetupManager` |
| Impostazioni e log | `%LocalAppData%\LmuSetupManager` (i log in `logs`, uno al giorno) |
| Archivio della telemetria, overlay | `%AppData%\OSR` |

Disinstallando l'app da **Impostazioni di Windows › App** le impostazioni e l'archivio restano:
se reinstalli ritrovi tutto.

---

Le immagini delle vetture vengono dalle spotter guide ufficiali di WEC, ELMS e Le Mans e
appartengono ai rispettivi titolari; sono usate solo all'interno del team.
