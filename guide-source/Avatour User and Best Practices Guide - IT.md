# Avatour User and Best Practices Guide

## 1. Per tutti gli utenti di Avatour {#for-all-avatour-users}

Se non conosci ancora Avatour, le seguenti risorse offrono un'utile introduzione alla piattaforma e alle sue funzionalità:

1. [Video "Come funziona Avatour"](https://avatour.com/how-it-works)  
Una breve panoramica delle principali funzionalità di Avatour e di come la piattaforma consenta una collaborazione remota immersiva.
2. [Domande frequenti](https://avatour.com/faqs)  
Risposte alle domande più ricorrenti.
3. [Glossario](https://avatour.com/glossary)  
Definizioni dei termini e dei concetti chiave di Avatour utilizzati più di frequente.
4. Sito web  
Date un’occhiata in particolare alle [Funzionalità di Avatour](https://avatour.com/features) insieme alle sezioni dedicate ai Casi d’uso e ai Settori, per scoprire come Avatour possa soddisfare le vostre esigenze specifiche.

> **Video a 360° e 2D:** Avatour è progettato per i video a 360°, ma supporta pienamente anche i video 2D, sia in diretta che registrati. È possibile tenere riunioni utilizzando una fotocamera standard, come quella di uno smartphone, caricare video 2D da qualsiasi fotocamera e utilizzare le funzionalità di collaborazione e di intelligenza artificiale con essi. Solo alcune funzionalità specifiche dei video a 360°, come gli indicatori del punto di vista (POV), non sono disponibili per i video 2D.

## 2. Tipi di utenti di Avatour  {#avatour-user-types}

### 2.1 Partecipanti alla riunione (non è richiesto alcun account)
Gli utenti possono partecipare alla riunione senza registrarsi per creare un account Avatour. Eccezione: se l’organizzatore ha selezionato l’impostazione della riunione “Autenticazione richiesta” (vedi anche 4.2.1 Impostazioni per spazi di lavoro e riunioni) — ad esempio, per consentire solo ai dipendenti interni di partecipare tramite Single Sign-On (SSO) — l’invito del calendario indicherà che i partecipanti devono effettuare l’accesso per autenticarsi.

Gli utenti accedono alla riunione come segue:

- Ricevono un link alla riunione dall’organizzatore.
- Inseriscono una password della riunione se l’organizzatore ne ha abilitata una.
- I partecipanti possono partecipare senza un account Avatour, a meno che la riunione non sia soggetta a restrizioni e richieda l’accesso per l’autenticazione.

#### 2.1.1 Partecipante 

- Può partecipare e interagire pienamente (webcam, microfono, chat e funzionalità di presentazione).
- Massimo di 20 partecipanti interattivi per riunione.

#### 2.1.2 Spettatore

- Può visualizzare la riunione e partecipare solo tramite chat.
- Non può condividere video, utilizzare il microfono, effettuare presentazioni, riprodurre/mettere in pausa risorse o acquisire istantanee.
- Massimo 10 spettatori per riunione.
- Insieme ai partecipanti, una riunione può ospitare fino a 30 partecipanti.
- Gli spettatori necessitano di un link di accesso alla riunione riservato agli spettatori (vedi anche 4.2.1 Impostazioni per spazi di lavoro e riunioni)

### 2.2 Utenti registrati

Gli utenti registrati dispongono di un account Avatour. Gli account vengono creati in uno dei seguenti modi:

- **Invitati dall’amministratore:** durante la procedura di onboarding, Avatour configura un **tenant dedicato** per l’organizzazione e crea uno o più **account amministratore**. Gli amministratori possono quindi **invitare utenti** all’interno dell’organizzazione e assegnarli a **gruppi**, che definiscono il loro ruolo sulla piattaforma (Ospite, Host o Amministratore). Gli utenti invitati ricevono un **link di registrazione** per completare la configurazione dell’account e impostare una password.  
- **Invitati dall’host:** Gli Host possono aggiungere utenti come **collaboratori con ruolo di Editor** a uno Spazio di lavoro. Ciò comporta l’utilizzo di una **licenza Host** e garantisce all’utente un accesso a livello di Host.  
- **Provisioning automatico SSO (solo livelli Enterprise/Business):** Gli account possono essere creati automaticamente dall’IdP. Per impostazione predefinita, gli account forniti tramite SSO vengono aggiunti al **gruppo Ospite**, a meno che non venga sovrascritto tramite **mappature dei gruppi SAML**. Gli amministratori possono comunque invitare utenti e assegnare l’appartenenza a un gruppo direttamente anche quando l’SSO è abilitato.

**Riepilogo:**  

Gli utenti registrati e la loro appartenenza ai gruppi possono essere gestiti in diversi modi:

- **Gestione da parte degli amministratori:** un amministratore nella console di Avatour può creare utenti e assegnarli a gruppi, che definiscono il loro ruolo sulla piattaforma (Ospite, Host o Amministratore).  
- **Provisioning SSO:** per i clienti dei livelli Enterprise o Business con SSO abilitato, l’IdP può effettuare automaticamente il provisioning degli account e assegnare l’appartenenza ai gruppi, che definisce il ruolo dell’utente sulla piattaforma.  
- **Utenti invitati dall’Host:** gli Host possono invitare altri utenti come collaboratori con ruolo di Editor in specifici spazi di lavoro. L’assegnazione del ruolo di collaboratore Editor comporta l’utilizzo di una licenza Host.

**Best practice consigliata (clienti Enterprise):**  
Per le organizzazioni che prevedono un numero elevato di utenti che necessitano di accesso ad Avatour, si raccomanda di **integrare il Single Sign-On (SSO)** e gestire gli utenti e le appartenenze ai gruppi dall’**IdP**. Questo approccio semplifica il provisioning degli account, l’assegnazione ai gruppi e la gestione delle licenze, riducendo il carico amministrativo e garantendo un controllo degli accessi coerente.

#### 2.2.1 Utenti ospiti

- Aggiunti al **gruppo Ospiti**.  
- Possono **visualizzare le risorse** all’interno degli spazi di lavoro in cui sono stati aggiunti come **collaboratori con ruolo di Visualizzatore**.  
- Non possono creare spazi di lavoro, ospitare riunioni o caricare contenuti.  
- Gli account ospite forniti tramite SSO **effettuano l’autenticazione tramite l’IdP**; non è richiesta alcuna password gestita da Avatour.

---

#### 2.2.2 Utenti con licenza (accesso alla console web)

##### Utenti host (Gruppo: Host)

- Possono creare/gestire spazi di lavoro, invitare collaboratori in uno spazio di lavoro, **ospitare riunioni in diretta**, caricare **Quick Captures**.  
- Hanno accesso alla **dashboard dell’ospitante** e all’**app dell’operatore** sulle telecamere a 360° supportate.  

##### Utenti amministratori (Gruppo: Admin)

- Dispongono di tutte le funzionalità degli Host, oltre alla gestione completa degli account.

**Ulteriori privilegi di amministratore includono:**

**Gestione degli account**  

- Creare nuovi utenti e assegnarli a gruppi.
- Reimpostare le password quando gestite da Avatour (non applicabile quando è abilitato l’SSO). 
- Promuovere gli utenti ospiti a Host.  
- Disattivare gli utenti (gli account amministratore devono prima essere convertiti in Host prima della cancellazione).  
- Trasferire le risorse da un utente Host a un altro durante la cancellazione.

**Impostazioni**  

- Configurare **le impostazioni di sicurezza a livello di organizzazione** per le risorse, gli spazi di lavoro e le riunioni ospitate sulla piattaforma (ad esempio, se un Host deve essere presente per avviare una riunione, se i volti devono essere sfocati in tutti i video caricati sulla piattaforma).  
- Abilitare o disabilitare le **funzionalità di intelligenza artificiale** o la **registrazione**.  
- Applicare il branding aziendale in modo coerente su tutta la piattaforma se è configurato un **dominio personalizzato**.
  

**Risorse e analisi** 
 
- Visualizzare tutte le risorse caricate da qualsiasi utente dell’organizzazione.  
- Esaminare l’utilizzo della piattaforma all’interno dell’organizzazione.

---

#### 2.2.3 Autorizzazioni dei collaboratori dello spazio di lavoro

Le autorizzazioni dello spazio di lavoro definiscono ciò che un utente può fare **all’interno di uno specifico spazio di lavoro**. Queste sono distinte dall’appartenenza a gruppi a livello di piattaforma (Ospite, Host, Amministratore).

- **Collaboratore con ruolo di editore:** gli utenti con questa autorizzazione possono:
    - Gestire le risorse (caricare, rimuovere, sfocare i volti, generare riepiloghi)  
    - Gestire le impostazioni delle riunioni (abilitare/disabilitare la registrazione, ammettere o rimuovere partecipanti) 
 - Pianificare e ospitare riunioni in diretta 
 - Generare report basati su modelli predefiniti 
 - Aggiungere o rimuovere collaboratori dallo spazio di lavoro  

- **Collaboratore con ruolo di visualizzatore:** gli utenti con questa autorizzazione hanno accesso in sola lettura alle risorse dello spazio di lavoro. **Non possono modificare le risorse, gestire le riunioni né gestire i collaboratori**, ma **possono creare note sulle risorse**. 
  
## 3. Per i partecipanti alle riunioni da remoto e i visitatori dell'area di lavoro {#for-remote-meeting-participants-and-workspace-visitors}

Avatour consente agli utenti di collaborare in due modi principali:

- **Partecipare a una riunione Avatour (collaborazione sincrona):**  
  Potresti ricevere un **invito tramite calendario** per partecipare a una riunione Avatour. Durante la riunione, i partecipanti possono effettuare una **visita in remoto in tempo reale** o esaminare insieme le risorse in modo sincrono.

- **Visitare uno spazio di lavoro (collaborazione asincrona):**  
  Potresti anche essere invitato come **collaboratore di uno spazio di lavoro** per esaminare le risorse **in modo asincrono** (secondo i tuoi tempi).

### 3.1 Come partecipare a una riunione Avatour e visitare uno spazio di lavoro Avatour {#how-to-join-an-avatour-meeting-and-visit-an-avatour-workspace}
#### 3.1.1 Qualsiasi dispositivo con "schermo piatto" dotato di browser web {#any-flat-screen}
Puoi partecipare a una riunione Avatour da **qualsiasi computer desktop o portatile, smartphone o tablet** utilizzando un browser web.  

##### Partecipare a una riunione Avatour

> **Nota:** per partecipare a una riunione Avatour è necessario **concedere le autorizzazioni per l’uso del microfono**. Si prega di accettare eventuali richieste di autorizzazione da parte del browser.

1. **Tramite invito del calendario (consigliato):** 
 - In genere riceverai un **invito del calendario** con un **link per partecipare direttamente** (ad esempio: `https://avatour.live/join?s=xxxxx`).  
    - Cliccando sul link, il **codice della riunione di 5 caratteri** verrà inserito automaticamente e verrai reindirizzato alla riunione.
    - **Autenticazione richiesta:** alcune riunioni sono riservate agli utenti registrati. In questo caso, l’invito indicherà che è necessario **effettuare l’accesso per partecipare alla riunione**.  
    - **Riunioni protette da password:** alcune riunioni potrebbero richiedere una password. In tal caso, l’invito includerà la password che dovrai inserire per partecipare.

2. **Tramite codice della riunione:**  
    - Se l’organizzatore condivide separatamente un **codice riunione di 5 caratteri**, vai su [https://avatour.live/join](https://avatour.live/join), inserisci il tuo **nome** e il **codice riunione**, quindi partecipa alla riunione.  
    - Se la riunione è **protetta da password**, inserisci la password fornita dall’organizzatore. 
 - Se la riunione richiede l’**autenticazione**, dovrai **accedere con il tuo account Avatour** prima di partecipare.

> **Suggerimento 1:** Se la tua videocamera o il microfono non funzionano, potrebbero essere in uso da un’altra applicazione (ad esempio Microsoft Teams o Zoom). Chiudi tutte le app che potrebbero utilizzare la videocamera o il microfono, quindi esci dalla riunione Avatour e rientraci.  

> **Suggerimento 2:** Se non riesci ancora a partecipare alla riunione, esegui questo test: [https://avatour.live/test](https://avatour.live/test).  
> Il test permette di verificare se il **firewall aziendale o la rete** stanno bloccando l’accesso e fornirà informazioni utili per discutere con il team IT.  

> **Suggerimento 3:** **Non** utilizzare le app Avatour per iOS o Android per partecipare alle riunioni. Queste app sono necessarie solo quando **si trasmette in streaming una riunione in diretta da una videocamera Insta360**, poiché tali videocamere non possono eseguire direttamente il software Avatour 360° e richiedono l’ausilio di uno smartphone.

##### Visitare uno spazio di lavoro Avatour (senza partecipare a una riunione Avatour)

È possibile accedere a uno spazio di lavoro nei seguenti modi:

- **Spazio di lavoro pubblico:**  
  Se lo spazio di lavoro è pubblico, è possibile accedere direttamente al link, senza bisogno di effettuare il login.

- **Spazio di lavoro con restrizioni:**  
  Se lo spazio di lavoro è a accesso limitato, è necessario essere aggiunti come **collaboratori** con autorizzazioni di **Editore** o **Visualizzatore**.

 1. Una volta aggiunti come collaboratori, riceverete una **notifica via e-mail** con un link allo spazio di lavoro.
    2. Clicca sul link contenuto nell’e-mail per aprire l’area di lavoro. Se non hai ancora effettuato l’accesso, ti verrà richiesto di **effettuare l’accesso o completare la registrazione**.
    3. Una volta effettuato l’accesso, l’area di lavoro si aprirà automaticamente.

  In alternativa, puoi effettuare l’accesso all’indirizzo [https://avatour.live/login](https://avatour.live/login) e accedere all’area di lavoro dal tuo **elenco delle aree di lavoro**.

#### 3.1.2 Visore VR {#vr-headset}
Puoi partecipare a una riunione e visitare uno spazio di lavoro utilizzando una vasta gamma di visori Meta e Pico compatibili. Per farlo: 

1. Installa la nostra app Avatour dal tuo store VR di riferimento: [Come installare l’app Avatour VR](https://avatour.com/support/which-vr-headsets-can-i-use-with-avatour)
2. Avvia la nostra app e inserisci il codice della riunione oppure seleziona uno spazio di lavoro per partecipare a una riunione. Per ulteriori informazioni su come utilizzare la nostra app VR, consulta il nostro articolo della Knowledge Base [qui](https://avatour.com/support/what-features-are-available-to-vr-guests).

### 3.2 Strumenti di collaborazione per riunioni e spazi di lavoro {#meeting-tools}

Avatour consente la collaborazione in due contesti principali:

1. **Riunioni (sincrone):** collabora in tempo reale con altri partecipanti, ad esempio per effettuare sopralluoghi dal vivo o esaminare insieme contenuti registrati.  
2. **Spazi di lavoro (asincroni):** esamina e interagisci con i contenuti secondo i tuoi tempi, 24 ore su 24, 7 giorni su 7.

Gli **strumenti di collaborazione sono per lo più simili** tra riunioni e spazi di lavoro, con alcune differenze dovute al contesto sincrono rispetto a quello asincrono.

#### 3.2.1 Layout dell’interfaccia

L’interfaccia di Avatour è organizzata attorno a tre aree principali:

- **Pannello di sinistra** – Risorse dell’area di lavoro e strumenti di supporto  
- **Area centrale** – Area di visualizzazione principale per video in diretta, risorse e dashboard dell’area di lavoro  
- **Pannello di destra** – Informazioni contestuali, quali partecipanti, riunioni o chat  

La maggior parte delle interazioni viene avviata dal **menu in basso**.  
Facendo clic su un’opzione del menu si apre un **pannello laterale** sul lato sinistro o destro dello schermo, mentre l’**area centrale** rimane l’area di visualizzazione principale.

---
#### 3.2.2 Esempio di visualizzazione di una riunione

Ecco un esempio di visualizzazione in una riunione Avatour:

![Interfaccia utente di Avatour Meeting con pannello Risorse, area di lavoro vuota e pannello Partecipanti](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-meeting-assets-blank-participants.png)  
*Riunione Avatour con pannello delle risorse (a sinistra), area di lavoro (al centro) e pannello dei partecipanti (a destra)*

---

#### 3.2.3 Esempio di vista “Area di lavoro”

Ecco un esempio di vista “Area di lavoro”:

![Area di lavoro di Avatour con pannello delle risorse, area di lavoro vuota e pannello delle riunioni](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-workspace-assets-blank-meetings.png)  
*Area di lavoro di Avatour con pannello Risorse (a sinistra), area di lavoro (al centro) e pannello Riunioni (a destra)*

---

#### 3.2.4 Panoramica del menu inferiore

Il menu inferiore consente di accedere ai controlli e ai pannelli principali dell’interfaccia:

**Menu inferiore della riunione**  

![Menu inferiore della riunione di Avatour](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-meeting-bottom-menu.png)  
*Menu inferiore della riunione di Avatour*

- **Risorse** – Visualizza i file dell’area di lavoro, inclusi video registrati, immagini, istantanee e PDF. 
- **Chat** – Invia messaggi a tutti i partecipanti alla riunione.  
- **Videocamera** – Attiva o disattiva la webcam.  
- **Microfono** – Disattiva o riattiva l’audio.  
- **Presenta** – Presenta una risorsa, il desktop o il feed della webcam (vedi la sezione “Presenta” qui sotto).  
- **Strumenti dell’organizzatore** (solo per gli organizzatori):  
    - **Blocca la visuale** – Blocca la visuale per tutti i partecipanti. 
 - **Disattiva audio di tutti** – Disattiva l’audio di tutti i partecipanti.  
- **Attiva schermo intero** – Visualizza la scheda della riunione a schermo intero.  
- **Esci dalla riunione** – Esci dalla riunione.  
- **Avvia registrazione** – Utilizza questo pulsante per avviare e interrompere manualmente la registrazione durante una riunione. In alternativa, le riunioni possono essere registrate automaticamente se l’opzione **avvio automatico della registrazione** è abilitata nelle impostazioni dell’area di lavoro. In entrambi i casi, le registrazioni vengono salvate tra le risorse dell’area di lavoro.
- **Mappa** – Apri o chiudi il pannello della mappa per visualizzare il movimento della telecamera per le risorse dotate di tracciamento GPS. Cliccando su una posizione si passa direttamente al punto esatto nel video. La mappa si aggiorna in tempo reale durante la riproduzione del video. Sulla mappa vengono visualizzate anche le note.
- **Partecipanti** – Apri o chiudi il pannello dei partecipanti.  
- **Informazioni sulla riunione** – Visualizza il codice della riunione, il link alla riunione e accedi ai tutorial correlati.  

![Informazioni sulla riunione Avatour](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-meeting-info-side-pane.png)  
*Pannello laterale "Informazioni sulla riunione" di Avatour*

- **Impostazioni** – Regola le impostazioni relative a lingua, audio e video. Per le riunioni video live a 360°, utilizza **Mostra bitrate** per monitorare le statistiche di connettività.

> Suggerimento: invia il link della riunione o aggiungilo a un evento del calendario per invitare i partecipanti.

---

##### Menu “Presenta”

L’opzione **Presenta** nel menu in basso della riunione ti consente di condividere contenuti con tutti i partecipanti.

- **Fotocamera** – Condividi la fotocamera del tuo dispositivo (portatile, smartphone ecc.). Questa funzione può essere utilizzata anche durante una riunione video live a 360° per sovrapporre una vista secondaria per primi piani o dettagli specifici. Quando si condivide la fotocamera di uno smartphone (anteriore o posteriore), i partecipanti alla riunione da remoto possono utilizzare lo zoom dello smartphone e anche accendere e spegnere la torcia.
- **Desktop** – Condividi lo schermo del tuo desktop con tutti i partecipanti.  
- **Risorsa** – Presenta una risorsa dall’area di lavoro. Selezionando una risorsa si apre la **barra degli strumenti Risorsa**, che fornisce controlli di riproduzione e strumenti di collaborazione specifici per la risorsa che si sta presentando.

##### Barre degli strumenti “Risorsa” e “Live 360°” nelle riunioni

Quando si presenta una risorsa in una riunione, la **barra degli strumenti “Risorsa”** appare sopra l’area di lavoro. Ecco gli strumenti e le voci di menu disponibili quando <u>si presenta una risorsa in una riunione</u> – spiegati da sinistra a destra.

![Menu Avatour durante la presentazione di un asset in una riunione](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-present-asset-menu-meeting.png) *Menu Avatour durante la presentazione di un asset in una riunione*

Quando un video live a 360° viene trasmesso in streaming durante una riunione, questo menu viene visualizzato nella parte inferiore dell’area di lavoro.

<img src="https://res.cloudinary.com/avatour/image/upload/c_fill,g_auto,w_600,h_120/avatour-screenshot-live360video-menu-meeting_cguwzb.png" alt="Menu Avatour con video live a 360° in una riunione" style="width:50%; display:block; border:1px solid #DDE5EA; border-radius:6px; margin:20px 0 4px;"> *Menu di Avatour con video live a 360° durante una riunione*

Di seguito è riportata una descrizione di tutti gli elementi visualizzati nei menu sopra riportati.

- **Timeline del video / Barra di avanzamento** – Mostra l’avanzamento del video con note e argomenti chiave estratti dall’audio. Clicca su una nota o su un argomento per passare a quel momento e aprire la nota. Include i controlli **Riproduci / Pausa**.   
- **Istantanea** – Cattura un’immagine a 360° o 2D dal contenuto o da uno streaming live. Durante una riunione video live a 360° è possibile scattare un’istantanea a 360° “SuperFreeze”. Si tratta di un’istantanea ad alta risoluzione (6k) per la quale lo streaming live viene messo in pausa per utilizzare la telecamera per alcuni secondi e scattare l’istantanea. Anche l’operatore di ripresa deve autorizzare l’acquisizione di uno snapshot SuperFreeze.  
- **Spotlight** – Evidenzia un’area specifica per tutti i partecipanti durante le sessioni in diretta.  
- **Mostra/Nascondi Punto di Vista (POV)** – Visualizza dove sta guardando ciascun partecipante nel video a 360°.  
- **Note** – Crea note ancorate a momenti e posizioni specifici in una risorsa o durante uno streaming video in diretta. (N.B.: durante uno streaming in diretta, verrà automaticamente creata una risorsa = istantanea per catturare la nota) 

>**Le note** sono essenzialmente conversazioni che consentono la collaborazione direttamente all’interno di un asset, fornendo il contesto visivo completo. Ogni nota ha un autore e può essere classificata (Osservazione, Problema, Azione, Raccomandazione), monitorata in base allo stato (Aperta → In corso → Risolta), assegnata a un responsabile e condivisa tramite link diretti. Se l’asset dispone di una traccia GPS, le note mostrano anche le coordinate GPS. Le note possono inoltre essere spostate in un’altra posizione (trascinare l’icona della nota per modificarne la posizione) e spostate nella timeline (spostarsi in avanti o indietro nella timeline). È inoltre possibile allegare un file a una risposta all’interno di una nota. Le note possono essere create (1) cliccando sull’icona della nota nel menu nella parte inferiore dello schermo (il cursore cambierà e sarà possibile creare la nota nell’elemento o nel live stream) e (2) con l’aiuto dell’intelligenza artificiale sulla base delle informazioni vocali presenti in un elemento.

  ![Avatour Note e filtro delle note](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-present-asset-menu-meeting-showing-notes-and-filters.png) *Avatour Note e filtri delle note*

>**Note generate dall’IA: comandi vocali** – Queste vengono generate automaticamente con comandi vocali espliciti come “inserisci una nota”, “prendi nota” o “crea una nota” durante la registrazione del contenuto. Queste note compaiono quindi sulla timeline e devono essere **posizionate e finalizzate** dall’utente. L’IA aiuterà anche a posizionare la nota cercando di individuare gli oggetti menzionati.

  ![Note di Avatour - Generate tramite comando vocale](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-notes-voice-command-generated.png) *Note di Avatour - Generate tramite comando vocale*

>**Note generate dall’IA: prove verbali implicite** – Queste vengono generate automaticamente quando la registrazione rileva menzioni nella traccia audio del video che sembrano indicare questioni da registrare per un seguito. Le note generate dall’IA devono prima essere approvate dal proprietario della nota (vedi la dashboard dell’area di lavoro qui sotto). Una volta approvate, sono simili alle note dei comandi vocali in quanto compaiono sulla timeline e devono essere **posizionate e finalizzate** dall’utente. L’IA aiuterà anche a posizionare la nota cercando di individuare gli oggetti menzionati.

- **Pannello delle note e del riepilogo** – Apre un pannello laterale che mostra tutte le note, gli argomenti chiave e un riepilogo esecutivo per la risorsa. Cliccando su una voce si viene reindirizzati a quel momento del video.  

  ![Sintesi esecutiva delle risorse Avatour](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-present-asset-menu-meeting-showing-exec-summary.png) *Sintesi esecutiva di Avatour durante la presentazione di una risorsa in una riunione*

  ![Argomenti di Avatour](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-present-asset-menu-meeting-showing-topics.png) *Argomenti di Avatour durante la presentazione di una risorsa in una riunione*

  Dal **pannello laterale** è possibile **stampare un report sull’asset** o **scaricarlo come file TXT o CSV**. I report possono includere diversi elementi che è possibile **selezionare prima dell’esportazione**. 

  ![Menu di stampa del rapporto sulle risorse di Avatour](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-asset-report-print-menus.png) 
 *Menu di stampa/download del rapporto sulle risorse di Avatour*  

  ![Selezione degli elementi del rapporto sulle risorse di Avatour](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-asset-report-element-selection.png) 
 *Menu di selezione degli elementi del rapporto sulle risorse di Avatour*

- **Condividi link** – Condividi un link a una nota o a una scena specifica contenuta nell’asset.  
- **Sottotitoli (CC)** – Visualizza la trascrizione testuale sullo schermo durante la riproduzione del video.

##### Barra degli strumenti dell’asset (Area di lavoro)

Quando si esamina un asset in un’area di lavoro, la barra degli strumenti è simile ma ottimizzata per l’uso individuale:

![Menu di Avatour durante la presentazione di una risorsa al di fuori di una riunione, ad esempio quando si visita un'area di lavoro](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-present-asset-menu-workspace.png) *Menu di Avatour durante la presentazione di una risorsa in un’area di lavoro*

- **Timeline video / Barra di avanzamento** – Mostra l’avanzamento del video con note e argomenti chiave estratti dalla traccia audio. Clicca in un punto qualsiasi della timeline per scorrere il video. Clicca su una nota o su un argomento per passare a quel momento e aprire la nota. Include i controlli **Riproduci / Pausa**.  
- **Istantanea, Note, Pannello delle note e del riepilogo, Condividi link, Sottotitoli**  
- Non disponibili: **Spotlight, POV** (richiedono la presenza di partecipanti in diretta)  
- Controlli aggiuntivi:
    - **Intervalli di 10 secondi** – Avanzamento/riavvolgimento 
 - **Velocità di riproduzione** – Regola la velocità (0,5×–2×) 
 - **Ritaglia video** – Ritaglia l’inizio o la fine del contenuto


## 4. Per gli utenti Host e Admin - Console web di Avatour {#for-host-and-admin-users-avatour-web-console}

Una volta effettuato l'accesso al proprio account utente Avatour, si accederà alla **Console Web**.  

### 4.1 Console Web - Panoramica del menu principale {#web-console-overview-main-menu}

Sul lato sinistro vedrai le seguenti voci di menu:

![Console Web di Avatour - Menu principale](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu.png) *Console Web di Avatour - Menu principale*

- **Aree di lavoro** – Organizza i tuoi contenuti in modo efficiente. Ogni area di lavoro contiene **Risorse**, **Collaboratori**, **Riunioni** e **Impostazioni**.  
- **Risorse** – Accedi e gestisci tutte le tue risorse (video, immagini, PDF). Gli amministratori possono visualizzare tutte le risorse dell’account, mentre quelle condivise sono visibili a tutti gli utenti.  
- **Profilo** – Gestisci la lingua, la password e l’autenticazione a due fattori (2FA).  
- **Analisi** – Tieni traccia dell’attività delle sessioni, dell’utilizzo degli spazi di lavoro e delle metriche sul ROI.  
- **Impostazioni** *(solo amministratori)* – Configura le impostazioni predefinite per spazi di lavoro, riunioni e risorse a livello dell’organizzazione. Gli amministratori possono anche personalizzare il branding (logo, colori, sfondi).  
- **Account** *(solo amministratori)* – Gestisci gli utenti registrati e le telecamere a 360°.  
- **Accesso dal dispositivo** – Inserisci il codice visualizzato sulla tua telecamera a 360° per associarla al tuo account. Vedi anche il punto 5.3 Account qui sotto.
- **Tutorial** – Accedi ai tutorial guidati e alla presente Guida per l’utente e alle migliori pratiche 
- **Esci** – Esci dalla console.

> Sezioni come Profilo, Accesso dispositivo, Tutorial e Esci sono intuitive e non presentano sottosezioni dettagliate.

---

### 4.2 Console web - Dettagli per voce di menu (con immagini) {#web-console-details-by-menu-item}

#### 4.2.1 Ambienti di lavoro

Gli ambienti di lavoro sono unità organizzative flessibili che consentono di gestire risorse, collaboratori e riunioni in un unico posto. È possibile creare un nuovo ambiente di lavoro tramite il pulsante **Nuovo ambiente di lavoro** nell’angolo in alto a destra.

![Console web di Avatour - Voce di menu principale “Spazi di lavoro”](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-workspaces.png) *Console web di Avatour - Voce di menu principale “Spazi di lavoro”*

Fai clic sull’icona a forma di campana per visualizzare un riepilogo delle attività dello spazio di lavoro degli ultimi 7 giorni.

![Console Web di Avatour - Attività recenti dell’area di lavoro](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-workspace-recent-activities.png) *Attività recenti dell’area di lavoro*

All’interno di uno spazio di lavoro:

![Spazio di lavoro Avatour con pannello delle risorse, dashboard e pannello delle riunioni](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-workspace-dashboard.png) *Area di lavoro con risorse (a sinistra), dashboard dell’area di lavoro (al centro), riunioni (a destra)*

Al centro è visibile la dashboard dell’area di lavoro, che offre una panoramica di tutte le note presenti nelle risorse assegnate a quell’area di lavoro, con diversi menu a tendina per la selezione in base a vari attributi delle note. Qui è anche possibile accettare o eliminare le note suggerite dall’IA. È inoltre possibile esportare tutte le note da questa vista.

Nei menu in basso troverete:

- **Risorse** – Gestite i file assegnati a questo spazio di lavoro e aggiungetene di nuovi.  
- **Collaboratori** – 
  Controllate l’accesso agli spazi di lavoro tramite 
 - **Visualizzatore** – Può visualizzare le risorse. L’invito crea un utente Ospite, se necessario. 
 - **Editor** – Controllo completo dell’area di lavoro, stessi diritti dell’Host. L’invito promuove l’utente a Host, se necessario.  
> Più utenti possono accedere contemporaneamente a un’area di lavoro senza bisogno di una riunione. Gli spazi di lavoro pubblici e le impostazioni di accesso alle riunioni offrono modalità di accesso alternative.  
- **Report** – Genera un report utilizzando un modello di ispezione sulle risorse selezionate dello spazio di lavoro. Le risposte vengono generate dall’IA sulla base delle tracce audio presenti nei video selezionati e possono essere modificate.  

![Rapporto sull’area di lavoro Avatour e selezione delle risorse](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-asset-selection-and-workspace-report.png) *Rapporto sull’area di lavoro e selezione delle risorse*

- **Mappa** – Visualizza su una mappa le posizioni degli asset con dati GPS, come descritto sopra per le riunioni. 
- **Riunioni** – Organizza riunioni nell’area di lavoro con le seguenti opzioni: 
 - **Avvia riunione** – Avvia una riunione ad hoc. Il pulsante mostrerà **Partecipa alla riunione** quando una riunione è già in corso.
    - **Copia link della riunione** – Copia il link della riunione negli appunti interni e inseriscilo dove necessario (ad esempio in un invito nel sistema di calendario di tua scelta o in un’e-mail).
    - **Invita con calendario esterno** – Utilizza i sistemi di calendario di Microsoft Teams, Microsoft 365, Outlook, Google o Apple per inviare i tuoi inviti.
    - **Aggiungi** – Genera un invito con Avatour. Tuttavia, le modifiche all’evento del calendario potrebbero non essere aggiornate correttamente. È preferibile invitare utilizzando le opzioni sopra indicate **Copia link della riunione** e **Invita con calendario esterno**.
- **Impostazioni** – Configura le impostazioni predefinite dell’area di lavoro e delle riunioni:

![Impostazioni Avatour - Vista area di lavoro](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-workspace-settings.png) *Impostazioni dell’area di lavoro*

**Impostazioni dell’area di lavoro**

- **Modello di report** – Seleziona un modello di ispezione per i report generati dall’IA. Puoi caricarli nell’account (vedi sotto).  
- **Abilita notifiche** – Email di riepilogo giornaliere relative alle modifiche dello stato delle note.  

![Notifiche via e-mail - Esempio](https://res.cloudinary.com/avatour/image/upload/c_crop,h_600,w_600,x_170,y_60/avatour-screenshot-email-notification.png) *Esempio di notifiche via e-mail*

- **Area di lavoro pubblica** – Chiunque disponga del link può visualizzare direttamente le risorse.

**Impostazioni della riunione**
  
* **Autenticazione richiesta** – I partecipanti devono effettuare l’accesso.  
* **Consenti accesso come ospite** – Consente agli utenti non registrati di visualizzare le risorse. 
* **Avvio automatico della registrazione / Avvio manuale** – Scegli se le riunioni devono essere registrate automaticamente o avviate manualmente. 
* **Richiedi organizzatore** – L’organizzatore deve ammettere i partecipanti; la riunione termina quando l’organizzatore esce.
* **Consenti accesso come spettatore** – Partecipa senza microfono o videocamera; comunica tramite chat. Quando abilitata, viene visualizzato un link per la riunione in modalità spettatore.
* **Riunioni protette da password** – Richiedi una password per partecipare.
* **Mostra domanda sul risparmio sui viaggi** – Chiedi ai partecipanti se la riunione ha ridotto gli spostamenti.

> Le impostazioni possono essere combinate (ad es., nessun organizzatore richiesto ma protezione con password).

---

#### 4.2.2 Risorse

Gestisci tutti i video a 360°/2D (MP4, MOV), le immagini (PNG, JPEG / JPG, HEIC, GIF, BMP, TIFF) e i PDF. Carica/scarica risorse, assegnale agli spazi di lavoro, condividile con altri utenti, rinominalle, stampa/scarica report, attiva la sfocatura dei volti e la sintesi tramite IA.

![Console web Avatour - Voce del menu principale "Risorse"](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-assets.png) *Voce del menu principale "Risorse"*

È inoltre possibile generare il codice HTML per abilitare l’incorporamento pubblico di una risorsa, ad esempio sul proprio sito web. È sufficiente selezionare la casella di controllo “Abilita incorporamento pubblico” e quindi fare clic su Salva per ottenere il codice.

![Console Web Avatour - Voce di menu principale "Risorse"](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-assets-embed-code.png) *Voce di menu principale "Risorse"*

#### 4.2.3 Impostazioni

Gli utenti amministratori hanno accesso a questo menu per gestire **centralmente le impostazioni dell’intera piattaforma Avatour per TUTTI gli spazi di lavoro. Le modifiche a tali impostazioni saranno applicate a partire dal momento in cui vengono effettuate (ad esempio, agli spazi di lavoro appena creati e non a quelli esistenti)**. Ogni impostazione può essere selezionata o deselezionata per diventare l’impostazione predefinita su tutta la piattaforma. Ogni impostazione può anche essere bloccata, il che significa che l’impostazione predefinita non potrà essere modificata da altri utenti della piattaforma. Offriamo inoltre domini personalizzati e branding personalizzato.

![Console web di Avatour - Voce del menu principale "Impostazioni"](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-settings-1-of-2?_v_2026-10-31.png)

![Console web Avatour - Impostazioni del menu principale](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-settings-2-of-2.png) *Sezione Impostazioni*

#### 4.2.4 Account

Qui è possibile visualizzare i dettagli del proprio account e gestire gli account utente registrati (Host, Admin, Ospite), compreso il loro accesso all’area di lavoro, nonché caricare modelli di ispezione per generare report sull’area di lavoro (vedi sopra).

![Console Web Avatour - Voce del menu principale "Account"](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-account-1-of-3.png) *Panoramica dell’account - Sezioni superiori*

![Console web Avatour - Voce di menu principale "Account"](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-account-2-of-3.png) *Panoramica dell’account - Gestione dell’accesso all’area di lavoro*

![Console web di Avatour - Voce di menu principale "Account"](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-account-3-of-3.png) *Panoramica dell'account - Sezioni inferiori*

#### 4.2.5 Analisi

Fornisce approfondimenti su riunioni, utilizzo dello spazio di lavoro e metriche relative al ROI.

![Console web Avatour - Voce di menu principale "Analisi" (1 di 3)](https://res.cloudinary.com/avatour/image/upload/v1794224327/avatour-screenshot-main-menu-analytics-1-of-3.png) *Analisi - Riunioni in tempo reale e coinvolgimento nell’area di lavoro*

![Console web Avatour - Voce di menu principale "Analisi" (2 di 3)](https://res.cloudinary.com/avatour/image/upload/v1794402103/avatour-screenshot-main-menu-analytics-2-of-3.png) *Attività nell’area di lavoro e risorse visualizzate*

![Console web Avatour - Voce del menu principale "Analisi" (3 di 3)](https://res.cloudinary.com/avatour/image/upload/v1794384113/avatour-screenshot-main-menu-analytics-3-of-3.png) *Risparmi e utilizzo delle licenze dei dispositivi* 

## 5. In loco - Come utilizzare il kit chiavi in mano Avatour {#onsite-how-to-use-the-avatour-turnkey-kit}

### 5.1 Per iniziare
Qui troverai una guida online molto completa per muovere i primi passi con il kit Avatour Turnkey: [Guida rapida – Kit Avatour Turnkey 3.1 (Configurazione Pilot PanoX V2)](https://avatour.com/quickstart-panox-v2)

Ecco inoltre l’immagine con le istruzioni che troverai all’interno del coperchio della valigetta del kit 3.1.
![Immagine all’interno del coperchio della valigetta del kit Avatour](https://res.cloudinary.com/avatour/image/upload/avatour-turnkey-kit-3.1-inside-lid-picture.png) *Immagine all’interno del coperchio della valigetta del kit Avatour* 

Seguite la guida e le istruzioni per disimballare, assemblare e accendere la vostra fotocamera.

---

### 5.2 Suggerimenti utili

#### Batteria esterna – Riunioni in diretta più lunghe e migliori prestazioni termiche 

La batteria interna della videocamera dura 30-45 minuti. Quando la batteria si sta scaricando, verrà visualizzato un avviso. Con una batteria esterna è possibile prolungare il tempo di funzionamento e persino renderlo illimitato, poiché è possibile sostituire le batterie durante l’utilizzo.

- **Se il kit include una batteria Ulanzi:** fissala tra la base del treppiede e l’asta estensibile, quindi collega la batteria alla videocamera tramite USB-C.  

- **Se il kit include un'asta con batteria Telesin:** montare la videocamera direttamente sull'asta estensibile con batteria Telesin e collegarla tramite USB-C.  

Utilizzo della batteria esterna:

1. Estende la durata totale della batteria da 30-45 minuti (solo batteria della videocamera) a 2-3 ore.  
2. Aumenta la stabilità dell’assetto della videocamera.  
3. Aiuta a prevenire un potenziale surriscaldamento.  

**Note importanti:** 
> Si consiglia di utilizzare sempre la batteria esterna fin dall’inizio, specialmente per le riunioni in diretta. 
> 
> È possibile utilizzare qualsiasi batteria esterna, ma le soluzioni sopra indicate si integrano perfettamente con la videocamera a 360°. 
> 
> È anche possibile collegare la videocamera a 360° direttamente alla rete elettrica, ma ciò limiterà la mobilità.

#### Considerazioni sull’audio per riunioni in diretta e registrazioni

- **Ambienti rumorosi:** 
  Utilizzate le cuffie Shokz incluse nel kit per una registrazione audio chiara. 
 - **Accensione/Spegnimento:** Tenete premuto il pulsante “+” per 3 secondi (LED blu = acceso, LED rosso = spento).  
    - **Modalità di accoppiamento Bluetooth:** con le cuffie spente, tenere premuto il pulsante “+” per 5 secondi (il LED lampeggia in blu/rosso). 
 - **Volume:** utilizzare i pulsanti “+” e “-”.  

- **Ambienti più silenziosi / più partecipanti vicino alla videocamera:** 
  Utilizza l’altoparlante a clip NoxGear. Non offre la stessa fedeltà audio degli altoparlanti da conferenza (ad es. Jabra Speak), ma è facile da agganciare alla camicia e cattura efficacemente le voci nelle vicinanze.  
    - **Accensione/Spegnimento:** Tieni premuto il pulsante Riproduci/Pausa per 2 secondi. 
 - **Modalità di accoppiamento Bluetooth:** Entra automaticamente in modalità di accoppiamento all’accensione (il LED lampeggia in blu/rosso; rimane blu fisso una volta accoppiato).  
    - **Volume:** Utilizza i pulsanti “+” e “-”.  

- **Utilizzo del proprio dispositivo:** Se preferisci un’alternativa (ad es. un altoparlante da conferenza o un auricolare personale), puoi accoppiarlo tramite la videocamera: Impostazioni → Bluetooth.

**Note importanti:** 
> Quando un dispositivo audio si è connesso correttamente, sentirai un messaggio di conferma e vedrai nella parte superiore dello schermo della videocamera l’icona di un auricolare.
> 
> Rimanete ben all’interno del raggio d’azione della connessione Bluetooth, altrimenti rischiate di perdere la connessione audio. 

#### Connettività
**Prima di iniziare:** Assicuratevi di disporre di una connessione Internet tramite:

- **Wi-Fi locale** (preferibile)
- **Rete mobile** (se fuori dal raggio d’azione del Wi-Fi)

**Larghezza di banda consigliata:** 10 Mbps in upload/download per lo streaming completo a 360° (~5 Mbps). Una larghezza di banda inferiore (1–2 Mbps) funziona solo se si rimane fermi.

##### Verifica della velocità di rete
- **Test in un’unica posizione:** Utilizza qualsiasi strumento di verifica della velocità che usi abitualmente (ad es. [Speedtest](https://www.speedtest.net)) per verificare sia la larghezza di banda in upload che quella in download.   
- **Test camminando all’interno del sito:** Dalla fotocamera: Impostazioni → Rete → Test di connessione. Percorri l’intero spazio per verificare la copertura e la larghezza di banda.

##### Wi-Fi locale
- Altamente consigliato per connessioni stabili.  
- Se il reparto IT richiede l’inserimento nella whitelist, individua l’indirizzo MAC: Impostazioni → Informazioni → Indirizzo Wi-Fi.

##### Rete mobile
**Opzione A: hotspot e SIM forniti con il kit**  

- Collegare l’hotspot GlocalMe alla batteria portatile Telesin (magnete).  
- Assicura l’assenza di interferenze e mantiene la connessione anche allontanandosi dalla telecamera.  
- Risoluzione dei problemi:
    - Verificare che la SIM sia quella preinstallata (non la Cloud SIM). 
 - Abilitare il 5G in Gestione scheda SIM.  
    - Verifica che l’APN sia corretto per la tua regione ([Guida alla configurazione APN](https://avatour.com/support/how-do-i-change-the-apn-on-my-glocalme-hotspot)).

**Opzione B: Hotspot personale / SIM**
- Utilizza il tuo smartphone o un hotspot dedicato.  

**Note importanti:**  
> Tieni l’hotspot disattivato mentre sei connesso al Wi-Fi; attivalo solo quando sei fuori portata. Il sistema operativo della fotocamera passa dinamicamente da una rete Wi-Fi all’altra in base alla potenza del segnale e potrebbe passare inavvertitamente all’hotspot anche quando il Wi-Fi è disponibile.

> Mantieni sempre l’hotspot in linea diretta con la fotocamera a 360°, ad esempio non metterlo nella tasca posteriore dei pantaloni poiché il tuo corpo farebbe da ostacolo.

> Le reti mobili potrebbero limitare la larghezza di banda in modo imprevisto. Verifica con il tuo operatore i limiti del piano dati oppure contatta l’assistenza Avatour se utilizzi il nostro hotspot e la nostra SIM.
 
> In alcuni casi le reti 4G/LTE potrebbero fornire un segnale migliore rispetto alle reti 5G. Prova sempre entrambe.

##### Situazioni con bassa larghezza di banda
- Registrate in anticipo dei video della località per riprodurli in un secondo momento ([guida alla registrazione](https://avatour.com/support/how-do-you-record-and-upload-360-videos-with-the-avatour-app)).  
- Condividi lo streaming della fotocamera dello smartphone per ovviare alle aree con bassa larghezza di banda (0,1–0,3 Mbps in upload).

##### Assenza di connettività
- È possibile utilizzare solo video preregistrati ([guida alla registrazione](https://avatour.com/support/how-do-you-record-and-upload-360-videos-with-the-avatour-app)).

#### Altri partecipanti in loco – Best practice

Quando più partecipanti si uniscono a una riunione Avatour in diretta dalla stessa posizione della telecamera a 360°, è fondamentale gestire con attenzione **l’audio e la larghezza di banda**:  

- Ogni smartphone, tablet o laptop connesso in loco consuma larghezza di banda di rete e può influire negativamente sul flusso video della telecamera a 360°.  
- La presenza di più microfoni e altoparlanti nello stesso spazio può causare **feedback audio**, rendendo l’esperienza della riunione sgradevole per tutti i partecipanti.

Per affrontare queste sfide, segui queste **migliori pratiche**:

- **Utilizza cuffie con cavo o wireless:** preferibilmente con cancellazione del rumore per evitare eco e feedback.  
- **Modalità "In loco":** Partecipate alla riunione in modalità "In loco" quando siete fisicamente presenti vicino alla telecamera a 360°, poiché questa modalità è ottimizzata per l’uso in loco:
    - Disattiva per impostazione predefinita il microfono e l’altoparlante del partecipante.
    - **Non** trasmette il feed della videocamera del partecipante.
    - **Non** visualizza il feed della videocamera a 360° nel browser del partecipante.
    - Risparmia la larghezza di banda di rete, garantendo che la telecamera a 360° disponga della massima larghezza di banda in upload disponibile per lo streaming live.
    - Utile quando un utente desidera condividere dettagli specifici; è **possibile condividere a sua volta il proprio video** per inquadrature mirate.
- **Disattivare l’audio quando non si sta parlando attivamente:** previene feedback audio indesiderati e distrazioni.
- **Utilizzare una rete separata, se possibile:** collegare lo smartphone a una rete diversa da quella della telecamera per ridurre le interferenze.

Seguire queste linee guida garantisce un tour in diretta fluido e di alta qualità sia per i partecipanti in loco che per quelli remoti.

### 5.3 App Avatour Camera

Ecco i menu (1) Livello superiore, (2) Impostazioni e (3) Impostazioni di rete. - Tre menu](https://res.cloudinary.com/avatour/image/upload/v1795447938/avatour-screenshot-cam-app-3-menu-screens.png) *App Avatour 360° Camera - 3 menu*

**Acquisizione rapida** - Per una comoda registrazione offline di video a 360° sulla scheda di memoria SD inserita nella fotocamera a 360°. - Per una descrizione dettagliata, consulta [Come si registrano e si caricano i video a 360° con l’app Avatour?](https://avatour.com/support/how-do-you-record-and-upload-360-videos-with-the-avatour-app). Si consiglia di utilizzare un dispositivo audio esterno (collegato tramite Bluetooth). N.B. È anche possibile modificare l’ampiezza dell’inquadratura da 360° a 270°, 180° e a video e foto standard in 2D, ad esempio per mettere a fuoco o oscurare aree riservate: basta cambiare le modalità nell’angolo in basso a destra una volta nella schermata QC (*tuttavia, ciò è possibile solo se nelle Impostazioni per Quick Capture è stata selezionata una risoluzione 4K – vedi sotto*)

**Riunione in diretta** - Per videoconferenze in diretta a 360°. Vedrai i tuoi spazi di lavoro e, cliccando su uno di essi, avvierai lo streaming video in diretta dalla telecamera a 360°. Prima di poter partecipare alla riunione con la tua telecamera a 360°, devi collegare un dispositivo audio tramite Bluetooth. Per una descrizione dettagliata, consulta [Come avviare una riunione Live Capture con la tua telecamera Pilot?](https://avatour.com/support/how-to-start-a-live-capture-meeting-with-your-pilot-camera)

Quando si ospita una riunione Live Capture con la propria telecamera a 360°, si avranno a disposizione strumenti simili a quelli disponibili quando si partecipa alla riunione tramite browser. Ecco una panoramica delle diverse schermate a cui si avrà accesso durante una riunione in diretta. È sufficiente scorrere lateralmente per cambiare la visualizzazione.

![App Avatour per fotocamera a 360° - Tre menu](https://res.cloudinary.com/avatour/image/upload/v1792394922/avatour-screenshot-cam-app-5-live-meeting-screens.png) *App Avatour 360° Camera - 5 schermate durante una riunione in diretta*

Toccando lo schermo avrai accesso ad alcune impostazioni, la maggior parte delle quali è già stata descritta in precedenza. Ecco un’altra panoramica.

![App Avatour 360° Camera - Impostazioni durante le riunioni in diretta](https://res.cloudinary.com/avatour/image/upload/v1792394922/avatour-screenshot-cam-app-5-live-meeting-settings-screens.png) *App Avatour 360° Camera - Impostazioni durante le riunioni in diretta*

L’opzione “Ottimizza movimento” è pensata principalmente per quando gli spettatori utilizzano visori VR, al fine di ridurre il potenziale rischio di cinetosi e tremolio dell’immagine. Il “Blocco direzione” e la modifica dell’angolazione video sono descritti sopra.

**Galleria** - Qui troverai tutti i tuoi video e le tue immagini a 360° pronti per essere caricati sulla console web di Avatour: non sono necessari ulteriori passaggi manuali come l’unione delle immagini o la conversione dei formati di file. Puoi caricare ed eliminare risorse in blocco: tocca “Seleziona” nella parte superiore dello schermo. Prima del caricamento puoi scegliere diverse operazioni di elaborazione come “Sfocare i volti”, generare un “Riassunto AI” e ottimizzare il segnale audio con “Migliora il parlato”. Puoi anche scegliere un’area di lavoro a cui assegnare il contenuto: ovviamente questo sarà presente anche nella sezione generale dei contenuti della Web Console.

**Impostazioni** - All’interno delle Impostazioni sono disponibili le seguenti opzioni:

- **Rete**: questa opzione consente di modificare la rete Wi-Fi a cui è connessa la videocamera o di eseguire un test di connessione di rete per visualizzare la velocità di streaming
- **Audio Bluetooth**: collegate qui qualsiasi dispositivo audio Bluetooth per le riunioni in diretta (obbligatorio) e per la cattura rapida (altamente raccomandato). Il microfono e l’altoparlante integrati nella telecamera non sono molto potenti.
- **Acquisizione in diretta**: regola le impostazioni di Acquisizione in diretta in base alla larghezza di banda disponibile, alla sensibilità VR dell’ospite o alla presenza delle lenti protettive installate sulla videocamera:

    - **Frequenza fotogrammi target (opzionale)**: regola la frequenza fotogrammi del video in Live Capture tra 15 fps, 24 fps e 30 fps. Frequenze fotogrammi più elevate producono un video più fluido, ma richiedono una maggiore larghezza di banda in upload. Impostazione predefinita: 15 fps
    - **Bitrate target**: consente di aumentare o diminuire il bitrate massimo di streaming per la Live Capture. È possibile impostare il bitrate target tra 1 Mbps e 10 Mbps. Bitrate più elevati comportano una risoluzione video più alta, ma richiedono una maggiore larghezza di banda in upload. Impostazione predefinita: 5 Mbps
    - **Ottimizza il movimento**: questa opzione riduce la frequenza dei fotogrammi del video, generando un carico minore sulla larghezza di banda in upload della rete e aumentando il bitrate di streaming. Inoltre, questa opzione aiuta a ridurre la cinetosi per i partecipanti in realtà virtuale. Impostazione predefinita: Disattivato
    - **Blocco direzione**: questa opzione “blocca” la visione a 360°, indipendentemente da come si muova la videocamera a 360°. Se desideri che il video a 360° si muova seguendo il movimento della videocamera, ad esempio se vuoi “puntare” con l’obiettivo anteriore verso qualcosa, imposta il Blocco direzione su No. In questo modo la videocamera si comporterà come una videocamera tradizionale e potrebbe risultare più utile per le visite guidate. Impostazione predefinita: Sì
    - **Orientamento iniziale**: quando si imposta il Blocco direzione su No, è possibile scegliere quale obiettivo (anteriore o posteriore) debba essere l’orientamento iniziale all’avvio del video in diretta. Impostazione predefinita: rivolto verso l’operatore, poiché questo è il modo più naturale per avviare una riunione in diretta (= obiettivo posteriore). La funzione “Acquisizione rapida” funziona in modo diverso (l’obiettivo anteriore è l’orientamento iniziale per impostazione predefinita – vedi sotto).

- **Acquisizione rapida**: Regola le impostazioni di "Acquisizione rapida" in base alla frequenza dei fotogrammi video preferita, alla larghezza di banda disponibile per il caricamento dei video registrati e ad altre preferenze. Le funzionalità relative alla mappa, come spiegato sopra (ad es. visualizzazione della mappa, note sulla mappa), sono disponibili quando viene ricevuto un segnale GPS e l’impostazione della posizione nelle impostazioni native della fotocamera è abilitata (dovrebbe esserlo per impostazione predefinita). L’icona della posizione/GPS nell’angolo in alto a destra della schermata di Acquisizione rapida dovrebbe essere verde. Potrebbero essere necessari alcuni istanti per ricevere il segnale GPS e stabilire la connessione.
    - **Risoluzione**: Qui è possibile modificare la risoluzione. *(Le risoluzioni a 6k sono sperimentali e richiedono una fase di unione manuale nella Galleria prima del caricamento sulla console web di Avatour.)*
 - **4k** - È la risoluzione standard e garantisce un buon equilibrio tra qualità video e dimensione del file.
 - **6k a 30 fps** *(richiede un’ulteriore fase di unione nella Galleria)*
 - **6k a 10 fps** *(richiede un’ulteriore fase di unione nella Galleria)* - È utile se si desidera mantenere le dimensioni del file inferiori rispetto a quelle a 30 fps, quando la fluidità del movimento è meno importante.
        - Per altre risoluzioni è possibile utilizzare anche le app native della fotocamera, anche su PanoX V2; per i dettagli, consultare [Come si registrano e si caricano video a 360° con l’app Avatour?](https://avatour.com/support/)how-do-you-record-and-upload-360-videos-with-the-Avatour-app)
    - **Frequenza fotogrammi target** *(disponibile solo per la risoluzione 4K)* - Regola la frequenza fotogrammi per le tue registrazioni video in modalità Quick Capture tra 15 fps, 24 fps e 30 fps. Frequenze di fotogrammi più elevate producono un video più fluido, ma aumentano le dimensioni del file video e il tempo di caricamento. Consigliato: 30 fps
    - **Bitrate target** *(disponibile solo per la risoluzione 4K)* Imposta il bitrate target per i caricamenti in modalità "Quick Capture" tra 5 Mbps e 20 Mbps. Bitrate più bassi aumentano la velocità di caricamento, ma riducono la qualità del video. Consigliato: 20 Mbps
    - **Blocco dell’orientamento**: come sopra nella sezione “Live Capture”. L’orientamento iniziale predefinito per “Quick Capture” è sempre l’obiettivo frontale.

  > Consulta anche il nostro [Calcolatore delle dimensioni dei file video Avatour a 360°](https://avatour.com/support/avatour-360deg-video-file-size-calculator) per ulteriori consigli sulle impostazioni sopra indicate e sulle dimensioni dei file video. Per evitare di esaurire lo spazio di archiviazione, verrà visualizzato un avviso che ti consentirà di interrompere la registrazione e liberare spazio (ad esempio caricando i video dalla Galleria nella sezione “Risorse” della console web di Avatour).

- **Tutorial**: apri il breve tutorial per gli operatori di ripresa.

- **Avvio / Schermata iniziale**: qui puoi impostare Avatour come schermata iniziale predefinita all’accensione della fotocamera. (N.B.: scegli solo Avatour o Launcher2 tra le opzioni visualizzate).

![App Avatour 360° Camera - Accesso all’account](https://res.cloudinary.com/avatour/image/upload/v1795508708/avatour-screenshot-cam-app-3-startup-screens) *App Avatour 360° Camera - Avvio / Selezione schermata iniziale*

- **Informazioni**: visualizza il numero di serie del dispositivo e la versione del software

**Account / Accesso** - Per accedere con il proprio account host o amministratore Avatour. Quando si è disconnessi, le voci di menu "Live Meeting" e "Accesso" appariranno disattivate. Fai clic su “Accedi” per visualizzare il codice a 6 cifre, quindi vai alla sezione “Dispositivo” nella console web sul tuo portatile e inserisci lì il codice (vedi anche “Accesso al dispositivo” al punto 4.1 sopra). Puoi anche scansionare il codice a barre con il tuo smartphone: verrai reindirizzato alla sezione "Dispositivo" sullo smartphone, dove potrai inserire il codice a 6 cifre (è necessario che tu abbia effettuato l’accesso sul tuo smartphone). *App Avatour 360° Camera - Accesso all’account*

**Modo "Handsfree"** - Qui puoi collegare il tuo smartphone tramite Bluetooth alla fotocamera a 360° per effettuare "Quick Captures" e avviare/interrompere una riunione in diretta dal tuo smartphone. Attualmente supportiamo solo Chrome sui telefoni Android per la pagina di connessione (Avatour.live/remote...). Inserisci il PIN di accoppiamento sul tuo smartphone e clicca su “Connetti”. Segui le istruzioni sul tuo telefono per accoppiare la fotocamera. 

![App Avatour 360° Camera - Accesso all'account](https://res.cloudinary.com/avatour/image/upload/v1795452577/avatour-screenshot-cam-app-1-plus-3-handsfree-screens.png) *App Avatour 360° Camera - Schermate "Handsfree" sulla fotocamera e sullo smartphone*

Dopo aver accoppiato con successo la fotocamera a 360° con il tuo smartphone, vedrai le due schermate sopra riportate sulla destra del tuo smartphone, che ti consentono di utilizzare la funzione "Acquisizione rapida" e di avviare/interrompere una riunione in diretta dal tuo smartphone.

Questa funzione è pensata per casi d’uso in cui, ad esempio, desideri controllare la fotocamera a 360° da remoto quando è montata su un casco. Per le diverse opzioni di montaggio, consulta anche [Quali sono le varie opzioni di montaggio per la fotocamera a 360°?](https://avatour.com/support/what-are-the-various-mounting-options-for-the-avatour-hardware)

## 6. Consigli sulle migliori pratiche {#best-practice-advice}

### 6.1 Primi utilizzi (informali) e familiarizzazione

Per i primi utilizzi e per familiarizzare con la console web di Avatour e il kit Avatour Turnkey, consigliamo di seguire questi passaggi:

1. Portate il kit a casa e provatelo con familiari e amici utilizzando la vostra connessione Internet domestica.
2. Portate il kit in ufficio e collegatelo alla rete aziendale (potrebbero sorgere alcune problematiche aziendali, ad esempio i firewall aziendali, ma sapete già dal primo passo che Avatour funziona e che si tratta di un aspetto che il vostro team IT dovrà risolvere con l’aiuto di Avatour).
3. Iniziate a utilizzare Avatour in loco (fuori dal vostro ufficio) presso la sede della riunione dove i partecipanti remoti dovrebbero normalmente recarsi. Potrebbero emergere ulteriori questioni relative alla connettività; Avatour vi aiuterà in collaborazione con il vostro team IT.
4. Iniziate a utilizzarlo con partecipanti remoti interni ed esterni.

### 6.2 Prima di una riunione live con video a 360°

- Se il tempo lo consente, vi consigliamo di realizzare un tour video a 360° registrato prima di qualsiasi tour live, per tre motivi: (1) Disporre di una soluzione di riserva per il tour in diretta, (2) avere materiale di documentazione e per una revisione successiva (oltre al tour in diretta registrato) e (3) iniziare a creare una libreria di video a 360° di tutte le vostre sedi, che potrà rivelarsi utile in molti casi d’uso. 
- Caricare tutti i componenti del kit per almeno 90 minuti prima della riunione in diretta. Si consiglia di tenere tutti i dispositivi in ricarica continua quando non sono in uso. In questo modo tutti i dispositivi saranno sempre pronti, anche per riunioni ad hoc non pianificate.
- Assicurarsi che il kit sia completamente assemblato (1. base del treppiede + 2. batteria Ulanzi / asta estensibile Telesin + 3. videocamera a 360°).
- Verificare che sia stato creato uno spazio di lavoro per ospitare una riunione in diretta e includere tutte le risorse pertinenti.
- Invita tutti i partecipanti alla riunione tramite il tuo Workspace. In questo modo verrà creato un invito sui calendari di tutti i partecipanti, che includerà il link di invito alla riunione.
- Accoppia e collega alla videocamera le cuffie Bluetooth o l’altoparlante che intendi utilizzare per il tour.
- Tutti gli utenti di smartphone presenti in loco dovrebbero connettersi da una rete diversa da quella della videocamera. Ciò ridurrà il carico sulla larghezza di banda della rete della telecamera.
- Se sei l’unico operatore di ripresa, porta con te uno smartphone nel caso in cui desideri condividere lo schermo dello smartphone per mostrare i dettagli più piccoli.
- Verifica che la telecamera a 360° possa connettersi alla tua rete Wi-Fi locale.
- Prima di una riunione Avatour, pianifica il percorso che seguirai all’interno della struttura. Effettua una riunione Avatour di prova con la telecamera e verifica che tutte le aree abbiano una larghezza di banda con bitrate superiore a 1 Mbps. Puoi controllare questo dato direttamente sullo schermo della telecamera oppure, se partecipi da remoto, andando su Impostazioni e attivando l’opzione “Mostra bitrate”.
- Se notate che alcune aree hanno una larghezza di banda scarsa o assente, è meglio scattare delle foto o effettuare una registrazione. Queste potranno poi essere presentate durante la riunione affinché i partecipanti remoti possano esaminarle. Potete seguire la guida sopra riportata che spiega la nostra funzione “Acquisizione rapida” per la registrazione offline e il caricamento di video/immagini.
- Se alla riunione partecipano da remoto persone che non hanno mai utilizzato Avatour in precedenza, fornite loro una breve panoramica della piattaforma, delle sue funzionalità (video live a 360°, risorse, istantanee, annotazioni, spotlight) e degli strumenti di riunione.
- È possibile iniziare utilizzando un’altra soluzione di videoconferenza (ad es. Teams, Zoom, Google Meet), ma prima di passare ad Avatour è necessario chiudere completamente l’altra applicazione di videoconferenza. In alcuni casi, queste altre applicazioni daranno la priorità al microfono, agli altoparlanti o alla webcam del tuo dispositivo, causandone la disattivazione per Avatour. Inoltre, NON eseguire Avatour E un’altra videoconferenza contemporaneamente, poiché ciò ridurrà la larghezza di banda disponibile.
- Se si prevede di utilizzare la videocamera a 360° in un ambiente con temperature elevate, si consiglia di utilizzare il modulo di raffreddamento (solo Pilot Pano). Ciò contribuirà a ridurre il rischio che la videocamera si surriscaldi e si spenga automaticamente.

### 6.3 Quando si utilizza la fotocamera in loco per una riunione video live a 360°

- Durante l’utilizzo della fotocamera, assicurati di **camminare lentamente** e di **fermarti spesso per appoggiare la fotocamera sul treppiede**. Ciò contribuisce a (1) migliorare la qualità video, poiché si generano meno dati video evitando di spostare inutilmente la fotocamera, e (2) ridurre eventuali interruzioni del video quando la connessione di rete della fotocamera passa da un punto di accesso Wi-Fi (AP) all’altro.
- Tenete la videocamera davanti a voi, al di sopra dell’altezza degli occhi. Ciò consente a tutti i partecipanti in remoto di vedere la maggior parte dell’area circostante.
- Nei casi in cui la videocamera debba rimanere stabile, utilizzate il treppiede e regolate l’altezza della videocamera in modo corretto, preferibilmente all’altezza degli occhi.
- Collegate sempre la videocamera alla vostra rete Wi-Fi locale, ove possibile. Nelle aree prive di accesso Wi-Fi, utilizzate l’hotspot in dotazione o uno vostro. Tenete sempre l’hotspot spento quando non lo utilizzate in ambienti interni, poiché altrimenti la videocamera a 360° potrebbe connettersi all’hotspot, cosa che non desideriamo in ambienti interni. Mantenete sempre l’hotspot in linea diretta con la telecamera a 360°, ad esempio non mettete l’hotspot nella tasca posteriore dei pantaloni, poiché il vostro corpo farebbe da ostacolo.
- Quando la velocità di trasmissione della telecamera inizia a scendere al di sotto dei 2 Mbps, camminate più lentamente o fermatevi completamente finché il segnale non si stabilizza nuovamente. Questo di solito accade quando si passa da un punto di accesso Wi-Fi a un altro. 
- Se sapete che la connessione e il video subiranno un calo quando vi sposterete in una determinata posizione (ad esempio: passando da un’area di produzione al chiuso a un’area all’aperto), avvisate in anticipo i partecipanti remoti.
- Se devi mostrare qualcosa con un elevato livello di dettaglio o con caratteri piccoli, puoi avvicinarti molto con la videocamera a 360° e puoi anche utilizzare il tuo smartphone o quello di un partecipante in loco per collegarti alla riunione e mostrare la fotocamera (posteriore) del tuo/loro telefono.
- Se possibile, consigliamo la presenza di una persona in più in loco per aiutare con la condivisione della fotocamera dello smartphone descritta sopra, poiché spesso si rivela utile o necessaria.
- Idealmente, gli utenti di smartphone presenti in loco dovrebbero collegarsi alla riunione (1) in modalità in loco e (2) su una rete diversa da quella utilizzata dalla telecamera, per non sottrarre alla telecamera a 360° la larghezza di banda di upload necessaria.
- Tutti i partecipanti in loco che si collegano dal proprio smartphone dovrebbero avere l’audio disattivato, a meno che non stiano parlando attivamente.

### 6.4 Quando si utilizza la fotocamera in loco per riprese veloci (registrazione video a 360° offline)

- I consigli sopra riportati, non relativi alla connettività, valgono in generale anche per la registrazione offline (ad es. procedere lentamente)
- Utilizzare sempre un auricolare Bluetooth esterno.
- Verificare che il GPS funzioni quando necessario.
- Anticipare ciò che gli spettatori vorranno vedere, ad esempio i dettagli: avvicinarsi molto con la videocamera a 360° e attendere qualche istante.
- Appoggia la fotocamera e puntala verso gli elementi che desideri mettere in evidenza. Se imposti il Blocco direzione su No, puoi persino puntare verso qualcosa con la fotocamera a 360° (ad es. utilizzando l’obiettivo frontale).  
- Se registri per un report generato dall’IA, consulta la sezione successiva.

### 6.5 Ottenere i migliori risultati dai report generati dall’IA {#ai-best-practice}

Tieni a mente l’obiettivo finale: il tuo report. Considera il tuo percorso come un prompt composto da audio e video: più è chiaro e ben strutturato, migliore sarà la capacità dell’IA di generare il tuo **rapporto sulle risorse** (sintesi esecutiva, riepilogo per ubicazioni, note, argomenti, trascrizione) e, se utilizzi un modello di ispezione, il tuo **rapporto sull’area di lavoro**.

**Prima del tour**

- Utilizza sempre un dispositivo audio Bluetooth esterno: un segnale audio chiaro è fondamentale per l’elaborazione da parte dell’IA.
- Pianifica il percorso che intendi seguire.
- Se desideri un rapporto sull’area di lavoro, carica il tuo **modello di ispezione** (nella sezione Account) e selezionalo come **Modello di rapporto** nelle impostazioni dell’area di lavoro. Prendi familiarità con le sue sezioni e le domande.

**Durante il sopralluogo**

- All’inizio del sopralluogo, fornisci le informazioni generali (ad es. nome del sito, dimensioni del sito, data dell’ispezione).
- Indica il nome di ogni sezione del sito (ad es. stanza, area, piano) quando vi entri e segnala quando ne esci. Visita una sezione dopo l’altra. Se torni in una sezione in un secondo momento, specifica che ci sei tornato; altrimenti l’IA potrebbe assegnare i tuoi commenti alla sezione sbagliata.
- Commenta gli elementi mentre ti trovi nella sezione corretta e mentre sono visibili, in modo che i tuoi commenti siano ancorati al momento giusto nella sequenza temporale – e, se l’IA è in grado di rilevare l’oggetto, anche alla posizione corretta nel video.
- Descrivete chiaramente i problemi e le azioni richieste. L’IA rileva tali menzioni e crea da esse delle **note generate dall’IA (prove verbali implicite)**.
- Nominate l’oggetto concreto su cui state commentando mentre è in primo piano: l’IA utilizza questa informazione per posizionare la nota su quell’oggetto nel video.
- Per assicurarti che venga creata una nota in un punto specifico, usa un comando vocale (“crea una nota”, “prendi nota” o “inserisci nota”) per creare una **Nota tramite comando vocale**.
- Se utilizzi un modello di ispezione, fai riferimento alle sue sezioni e domande e usa la stessa terminologia, in modo che l’IA possa abbinare i tuoi commenti a esse.
- Non è possibile effettuare misurazioni direttamente dal video: misura con un dispositivo adeguato e leggi i valori ad alta voce, includendo le unità di misura.
- Parla in modo chiaro e ad alta voce, fai una breve pausa tra un elemento e l’altro ed evita conversazioni parallele: tutto ciò che viene detto diventa parte della trascrizione.

**Dopo il sopralluogo**

- Quando carichi dalla Galleria, seleziona **Sintesi AI** e **Migliora il parlato**.
- Approva le note generate dall’IA nella **Dashboard dell’area di lavoro**, quindi posizionale e finalizzale insieme alle tue note con comando vocale.
- Controlla i riassunti e il report dell’area di lavoro e modificali se necessario. I risultati generati dall’IA sono bozze da sottoporre alla tua revisione.

Maggiore è il supporto che fornisci all’IA durante la dimostrazione, minore sarà la necessità di modificare il report finale.



