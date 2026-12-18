# Broom — mappa tecnica

Documento di riferimento del repository: come l'app è fatta oggi, il protocollo di
sincronizzazione previsto per la v2 e l'invariante di fusione da cui dipende. Serve a
progettare la v2 senza ricostruire questa mappa ogni volta, e a non dimenticare due lavori
piccoli già decisi.

**Data:** 2026-10-24 · **Versione app mappata:** 0.1.10 (`package.json`) · **Automerge
installato:** 3.3.2

Convenzioni usate sotto, per non confondere livelli diversi:

- **verificato** — misurato in questo repository il 2026-10-24, con il comando indicato.
- **deciso** — scelta già presa da Luca, da rispettare.
- **proposta** — dettaglio tecnico proposto qui, ancora aperto: si può cambiare.
- **da verificare** — assunto plausibile ma non controllato.
- **da fare** — lavoro futuro, descritto ma non eseguito.

Questo documento **non** implementa la v2: nessuna riga di codice di sincronizzazione è
stata scritta quel giorno. Descrive lo stato attuale e il progetto.

---

## 1. Architettura attuale

### 1.1 Che cosa è

App per le pulizie domestiche, single-user-per-telefono ma pensata per due persone
conviventi. Nata come PWA (HomeSync) e ricostruita come app Android con Capacitor: è una
WebView che carica un bundle Vite/React, con alcuni servizi nativi (filesystem,
notifiche, condivisione file).

Non esiste backend: nessuna API, nessun account, nessun server di sincronizzazione. Lo
stato vive sul telefono, in un documento CRDT Automerge.

**verificato** — l'unica chiamata di rete in tutto il codice applicativo è il controllo
versioni su GitHub (`https://api.github.com/repos/Lukentony/broom/releases/latest`, solo
in `src/services/updateCheck.js`); non ci sono `axios`, API REST o socket.

### 1.2 Stack e build

| Livello | Scelta |
|---|---|
| UI | React 18 + React Router 6, Tailwind 3, `lucide-react`, `clsx` |
| Stato | `@automerge/automerge` 3.3.2 (CRDT), singleton di modulo in `src/store.js` |
| Persistenza | `localStorage` su web; Capacitor Filesystem su nativo |
| Nativo | Capacitor 8 (`filesystem`, `local-notifications`, `share`) |
| Build | Vite 5 + `vite-plugin-wasm` + `vite-plugin-top-level-await` (Automerge è WASM) |
| Test | Vitest + jsdom |

Pipeline CI, tre workflow distinti:

- `.github/workflows/ci.yml` — su push/PR verso `main`: `npm ci` + `npm run build`.
- `.github/workflows/android.yml` — su push `main`: build APK e artifact `broom-apk`.
- `.github/workflows/release.yml` — su tag `v*`: build APK, rinomina in `broom.apk`,
  pubblica la release GitHub.

L'APK è **debug** con un keystore fisso versionato in `ci/debug.keystore`: serve solo a
mantenere stabile la firma, così Android accetta l'aggiornamento in-place. Non è una firma
di release.

**verificato** — la CI esegue la build ma **non** `npm test`: i 118 test esistono e passano
localmente, ma una regressione nei test non blocca il merge. Vedi §6.

### 1.3 Mappa dei componenti

```text
index.jsx
└── App.jsx  ── gate su localStorage 'broom_user_id'
    │           banner: OfflineBanner · UpdateBanner (SW) · NewReleaseBanner (GitHub)
    │           registra il service worker, lancia store.initNativeStorage()
    │           e checkForUpdate(pkg.version)
    ├── pages/OnboardingPage   /setup        → addUser, setCurrentUser
    ├── pages/Dashboard        /             → getDueTasks, getRooms, getStats, getWidgets, completeTask
    ├── pages/TasksPage        /tasks        → CRUD task, snooze, undo, completeOnDemand
    ├── pages/RoomsPage        /rooms        → CRUD stanze
    ├── pages/CalendarPage     /calendar     → getTasks + getRooms, proiezione occorrenze (6 mesi)
    ├── pages/ScorePage        /score        → getStats, getHistory
    ├── pages/StoricaPage      /storico      → getHistory, deleteHistoryItem
    └── pages/SettingsPage     /settings     → utenti, preferenze, punteggio, sync, export/import
    components/SideDrawer · BottomNav · TaskCard · WhoAreYouModal · CompletionSheet …
    hooks/useTasks · useSettings · usePolling · useOnlineStatus
    logic/  ← funzioni pure, nessuno stato: scoring, scheduling, assignment, idempotency
    services/notifications.js · services/updateCheck.js
    store.js  ← cuore dell'app
    storage.js ← adapter localStorage / Capacitor Filesystem
```

`src/store.js` (1052 righe) è il pezzo centrale: espone un'API a Promise che imita quella
del vecchio backend Express (`getTasks`, `createTask`, `completeTask`…), così le pagine
non sanno che sotto c'è un CRDT locale. Le pagine non si iscrivono a nessun evento:
rileggono dopo ogni azione o al mount. Solo `Dashboard` fa polling ogni 30 s, e solo con
scheda visibile e `navigator.onLine`.

### 1.4 Modello dati (documento Automerge)

Il documento ha esattamente quattro collezioni (`initDoc()`, `src/store.js:77`):

| Collezione | Campi | Note |
|---|---|---|
| `users` | `id`, `name`, `emoji`, `color`, `total_points`, `is_active` | `id` numerico; solo i primi due utenti attivi sono "A" e "B" per il turno |
| `rooms` | `id`, `name`, `icon`, `sort_order`, `is_active` | seed iniziale: Cucina, Bagno, Soggiorno, Camera |
| `tasks` | `id`, `room_ids[]`, `name`, `frequency_days`, `recurrence_days`, `difficulty`, `assignment_type`, `fixed_user_id`, `grace_period_days`, `next_due_date`, `is_active`, `is_quick_action`, `tags`, `last_performer_id`, `next_performer_id`, `penalized_delays[]`, `created_at` | `room_id` singolo è legacy, normalizzato in lettura da `getRoomIds()`; il task finisce con `is_active:false`, non viene mai rimosso |
| `completions` | `id` (stringa `c_<ts>_<rand>`), `task_id`, `user_id`, `completed_at`, `points_awarded`, `was_on_demand`, `was_automated`, `is_shared`, `task_name`, `user_name` | append-only: è lo storico **e** la fonte dei punti |

**Fuori dal documento**, quindi oggi non sincronizzabili:

- `broom_settings` (localStorage): vacanza, giorni di riposo, regole punteggio, widget.
- `broom_user_id` (localStorage): chi è l'utente davanti allo schermo.
- `broom_last_update_check` (localStorage).

Questa separazione è la ragione per cui "sincronizza i dati" oggi muove utenti, stanze,
task e storico, ma **non** impostazioni e identità. È una scelta da confermare in v2
(§4, riga 4).

### 1.5 Ciclo di vita del documento

1. **Boot** — `loadDoc()` legge `broom_doc_v2` da localStorage e fa `A.load()`; se manca,
   `initDoc()` crea il documento con le 4 stanze di default. In entrambi i casi segue
   `A.change(doc, 'check-overdue-penalties', …)`: **ogni avvio genera una modifica CRDT**,
   anche se non cambia nulla di visibile.
2. **Mutazione** — tutte passano da `mutate(fn)`: `A.change` → `scheduleSave` (debounce
   500 ms) → `notifyChange()` (ricalcola le notifiche locali).
3. **Salvataggio** — 500 ms dopo l'ultima modifica: `A.save(doc)` → array JSON in
   `localStorage`; su nativo anche `Directory.Data` e, in più, una copia in
   `Directory.Documents/Broom/backup.automerge` (storage pubblico: sopravvive alla
   disinstallazione). Nessuna rotazione: c'è un solo backup, sovrascritto.
4. **Ripristino** — su installazione pulita (zero utenti) `checkForBackup()` legge il
   backup e `WhoAreYouModal` propone di ripristinarlo; `restoreFromBackup()` **sostituisce**
   il documento locale.
5. **Storage nativo** — `initNativeStorage()` è chiamato in `App.jsx` dopo il mount: se
   trova il documento su `Directory.Data`, sostituisce `doc` in silenzio, senza
   `notifyChange()` e senza far rileggere le pagine già montate.

**Da tenere presente per la v2:** al punto 5 il documento cambia sotto i piedi della UI.
Qualunque motore di sincronizzazione deve agganciarsi dopo questo passaggio e deve poter
avvisare le pagine (oggi non esiste un `subscribe`).

### 1.6 Notifiche e aggiornamenti

- Notifiche **locali**, non push: due slot fissi (8:00 faccende in sospeso, 20:00 riepilogo
  punti), ricalcolati a ogni mutazione e all'avvio; soppressi nei giorni di riposo. Solo su
  nativo (`ensureInit()` verifica `Capacitor.isNativePlatform()`), altrimenti no-op.
- Controllo aggiornamenti: `checkForUpdate()` interroga l'API GitHub **al massimo una volta
  ogni 24 h**; se trova una versione più recente mostra `NewReleaseBanner` con il link
  `html_url` della release. Non scarica e non installa niente.
  **verificato** — il timestamp del controllo viene scritto **prima** della `fetch`
  (`src/services/updateCheck.js:37`): un controllo fallito brucia la finestra di 24 h e non
  viene ritentato fino al giorno dopo. Rilevante per il lavoro A di §5.

### 1.7 Sincronizzazione oggi disponibile (v1.10): manuale

Due percorsi distinti, in `SettingsPage`:

| Funzione | Cosa muove | Comportamento |
|---|---|---|
| "Esporta / Importa Task" | solo stanze e task, come JSON leggibile | template: le stanze si riusano per nome, i task si **aggiungono sempre** (anche se identici). Non tocca punti e storico |
| "Sincronizza con un altro telefono" | documento intero (utenti, punti, storico) | `exportDoc()` → file `.automerge` via menu di condivisione di Android; sull'altro telefono `importDoc()` fonde. Ripetibile senza doppioni |

Entrambi richiedono **un'azione manuale ogni volta**: condividere il file, riceverlo,
importarlo. Non c'è QR, non c'è scoperta automatica, non c'è socket. Il QR e la
sincronizzazione automatica sulla stessa WiFi **non esistono ancora** nel codice: sono
l'oggetto della v2 (§3).

---

## 2. L'invariante di fusione (il cuore del problema)

> **Regola, decisa:** `A.merge()` di Automerge non va **mai** usato fra due documenti nati
> da `initDoc()` indipendenti. Fra due telefoni installati separatamente serve la fusione
> manuale idempotente di `store.importDoc()`.

### 2.1 Perché `A.merge()` distrugge dati

Due telefoni che installano Broom da zero eseguono ciascuno `initDoc()`: due documenti con
la **stessa forma** ma **storia CRDT completamente diversa**, nessun antenato comune.
`A.merge()` è pensato per fonderli solo quando la storia è condivisa (un clone, un fork).
Senza storia comune, per ogni campo il merge tiene **un solo valore intero**: non fa una
fusione voce per voce, sceglie un ramo e scarta l'altro. Il ramo perdente **non viene
fuso: sparisce**, compresi utenti, task e storico.

**verificato** il 2026-10-24 sui due telefoni simulati (`users=1, rooms=4, tasks=1,
completions=1` ciascuno):

| Dopo `A.merge(A, B)` fra documenti indipendenti | Risultato |
|---|---|
| `users` | 1 su 2 — l'utente dell'altro telefono è sparito |
| `tasks` | 1 su 2 — il task dell'altro telefono è sparito |
| `completions` | 1 su 2 — lo storico e i punti dell'altro telefono sono spariti |
| `rooms` | 4 (le stanze di default coincidono per nome, ma resta un solo ramo) |

Due dettagli che contano per chi progetta la v2:

- **Il vincitore non è "l'ultimo che fonde".** `A.merge(A, B)` e `A.merge(B, A)` danno lo
  **stesso** vincitore: dipende dagli actor id, che sono UUID casuali generati alla nascita
  del documento. Quale telefono perde i dati è quindi **imprevedibile e non riproducibile**
  — non basta "fare il merge nell'ordine giusto". (Il commento in `store.js` dice "vince
  l'ultimo": la conseguenza è corretta, il meccanismo no.)
- **Con storia condivisa invece funziona.** Due cloni dello stesso documento che divergono
  e poi si fondono con `A.merge()` danno `users=2`: nessuna perdita. È il caso
  "telefono B ha adottato il documento di A".

Riproduzione (serve `npm ci`): salvare il blocco qui sotto come `merge-probe.mjs` nella
radice del repo — `package.json` è `type: module` — e lanciarlo con `node merge-probe.mjs`.
È un file temporaneo: serve solo a leggere l'output, poi si cancella.

```javascript
import * as A from '@automerge/automerge';

// Le stesse 4 stanze di initDoc() in src/store.js
const rooms = () => [
  { id: 1, name: 'Cucina', icon: 'ChefHat', sort_order: 0, is_active: true },
  { id: 2, name: 'Bagno', icon: 'Bath', sort_order: 1, is_active: true },
  { id: 3, name: 'Soggiorno', icon: 'Sofa', sort_order: 2, is_active: true },
  { id: 4, name: 'Camera', icon: 'BedDouble', sort_order: 3, is_active: true },
];
const device = (uid, uname, tid, tname, cid, points) => {
  let d = A.from({ users: [], rooms: rooms(), tasks: [], completions: [] });
  d = A.change(d, x => { x.users.push({ id: uid, name: uname }); });
  d = A.change(d, x => {
    x.tasks.push({ id: tid, room_ids: [1], name: tname, frequency_days: 7, difficulty: 3,
      assignment_type: 'ANY', next_due_date: '2026-08-01', is_active: true });
    x.completions.push({ id: cid, task_id: tid, user_id: uid,
      completed_at: '2026-07-10T09:00:00.000Z', points_awarded: points, task_name: tname });
  });
  return d;
};

const a = device(1, 'Luca', 1, 'Lavare i piatti', 'c_A_1', 30);
const b = device(2, 'Anna', 2, 'Pulire il bagno', 'c_B_1', 40);

const merged = A.merge(A.clone(a), b);
console.log('users:', merged.users.map(u => u.name));
console.log('tasks:', merged.tasks.map(t => t.name));
console.log('completions:', merged.completions.map(c => c.id));
console.log('rooms:', merged.rooms.length);
console.log('vincitore invertendo gli argomenti:', A.merge(A.clone(b), a).users.map(u => u.name));
```

Output di un'esecuzione reale del 2026-10-24 (Automerge 3.3.2):

```text
users: [ 'Anna' ]
tasks: [ 'Pulire il bagno' ]
completions: [ 'c_B_1' ]
rooms: 4
vincitore invertendo gli argomenti: [ 'Anna' ]
```

Tutti i dati di A sono spariti, e il vincitore **non cambia** invertendo gli argomenti.
Quale dei due nomi compaia varia da esecuzione a esecuzione, perché dipende dagli actor id
casuali: è esattamente il motivo per cui questa strada va evitata.

### 2.2 La fusione manuale: `store.importDoc()`

Regola di abbinamento, come è scritta oggi in `src/store.js:846`:

| Collezione | Chiave di abbinamento | Se esiste già | Se non esiste |
|---|---|---|---|
| `users` | `name` normalizzato (trim + minuscole) | riusa l'`id` locale, non aggiunge nulla | aggiunge con `nextId()` locale |
| `rooms` | `name` normalizzato, come sopra | riusa l'`id` locale | aggiunge con `nextId()` locale |
| `tasks` | `name` normalizzato **+ almeno una stanza in comune** (`.some()`, non uguaglianza dell'insieme) | **non** viene aggiunto: è questo che rende la fusione idempotente | aggiunge, rimappando `room_ids`; `fixed_user_id`, `last_performer_id`, `next_performer_id` passano per la mappa utenti (o `null`) |
| `completions` | `id` (stringa unica per device+timestamp) | ignorato | accodato, con `task_id` e `user_id` rimappati |

Proprietà che ne derivano:

- **Mai riusare gli id in arrivo**: gli id numerici dell'altro telefono non vengono mai
  adottati, vengono tradotti in id locali. Quindi due telefoni possono avere id uguali per
  cose diverse senza corrompere nulla.
- **Idempotenza**: importare lo stesso file due volte non duplica task né storico
  (verificato: 1 task, 1 voce di storico dopo il secondo import).
- **Idempotenza anche fra telefoni diversi**: le 4 stanze di default, che su ogni telefono
  sono inserimenti CRDT distinti, vengono riconosciute per nome e non raddoppiano (4 stanze,
  non 8).
- **Punti e date non si ricalcolano**: restano quelli del telefono che ha prodotto il fatto.
  Corretto, perché `completions` è append-only.
- **`is_active:false` in arrivo viene saltato**: le cancellazioni non viaggiano (§2.3).

### 2.3 Limiti noti, verificati

Sono i punti da chiudere (o accettare esplicitamente) prima che la v2 usi `importDoc()` come
passo di applicazione del protocollo.

1. **Le cancellazioni non si sincronizzano e risorgono.** A cancella un task
   (`is_active:false`), B lo ha ancora attivo; B esporta, A importa: `importDoc()` salta i
   record inattivi ma il task di B è attivo e non trova corrispondenza attiva in A, quindi
   **lo riaggiunge come nuovo**. Effetto: il task cancellato ricompare. Ripetere la fusione
   non peggiora (resta 1 istanza), ma la cancellazione è persa. *Verificato* con un probe
   temporaneo su `store` il 2026-10-24; il probe è stato rimosso.
2. **Omonimie.** Due persone con lo stesso nome vengono fuse in un'unica persona: la chiave
   è il nome.
3. **Impostazioni e identità non viaggiano** (fuori dal documento, §1.4).
4. **`nextId()` è `Date.now()` incrementale**: due telefoni possono generare lo stesso id
   numerico. Oggi è innocuo perché l'import rimappa sempre; diventerebbe un problema reale
   se in futuro si abilitasse un merge nativo fra documenti con id condivisi.
5. **Ogni avvio scrive una modifica** (`check-overdue-penalties`), quindi il documento non è
   mai "identico a prima": confronti basati su hash vanno fatti sull'esito, non sul fatto
   che non ci siano state scritture.

### 2.4 Che cosa non deve regredire

- `A.merge()` **solo** fra documenti con storia condivisa (clone/fork). Mai fra due
  installazioni indipendenti.
- Le regole di abbinamento di §2.2: cambiare una chiave (per esempio "task per nome esatto"
  invece di "nome + almeno una stanza") rompe l'idempotenza fra telefoni diversi.
- I test che coprono questi comportamenti (in `src/__tests__/store.test.js`): import
  idempotente, fusione con stanze di default duplicate, import da un device genuinamente
  diverso con storico e punti, rifiuto di byte non validi. Sono il contratto della fusione.

---

## 3. Protocollo di sincronizzazione previsto (v2)

Stato: **da fare**. Qui c'è il progetto, non l'implementazione.

### 3.1 Obiettivi e non-obiettivi

**Deciso:**

- Telefono ↔ telefono, nessun backend, nessun account, nessun relay.
- L'abbinamento avviene **una volta sola** inquadrando un QR.
- Scoperta e connessione avvengono sulla stessa rete locale (UDP per trovarsi, WebSocket per
  trasferire).
- Dopo l'abbinamento non serve **nessuna azione manuale**: i due telefoni si allineano da
  soli quando si incontrano di nuovo.
- La fusione resta quella di §2.2: la sincronizzazione **non** può perdere dati al primo
  scambio.

**Non-obiettivi (espliciti):**

- Sincronizzare fuori dalla LAN (niente internet, niente NAT traversal, niente server
  Turn/relay).
- Sincronizzazione in background con app chiusa (vedi §3.6).
- Sostituire l'export/import manuale: resta come via di recupero e come formato di
  interscambio identico (bytes `A.save`).

### 3.2 Vincolo tecnico che decide il disegno

**verificato** nel repository: in una WebView Capacitor il codice JS può essere **client**
WebSocket, ma **non può mettersi in ascolto**. La libreria già in `package.json`
`@automerge/automerge-repo-network-websocket` non risolve il problema: il suo
`WebSocketServerAdapter` riceve in costruttore un server HTTP/`ws` già esistente (dipendenza
`ws`, Node), quindi non gira dentro l'app.

Conseguenza: **il lato che ascolta deve essere nativo**. Serve un plugin Capacitor che
esponga almeno: socket UDP (bind + broadcast/multicast), listener TCP con handshake WebSocket,
e lettura dello schermo/QR per l'abbinamento. Senza questo plugin la v2 non esiste, qualunque
sia il disegno dei messaggi.

Stato dei mattoni disponibili (**verificato su npm** il 2026-10-24, compatibilità con
Capacitor 8 **da verificare**):

| Pezzo | Candidato | Stato |
|---|---|---|
| Lettura QR | `@capacitor-mlkit/barcode-scanning` 8.2.1 | major 8, allineata; richiede Google ML Kit |
| UDP (scoperta) | `capacitor-udp-socket` 7.0.0 (2025) · `@frontall/capacitor-udp` 0.3.4 (2021) | nessuno dichiara Capacitor 8: da provare |
| WebSocket **server** in-app | nessuno maturo (`capacitor-websocket-server` è 0.0.1) | serve plugin proprio, o fork |

Le tre dipendenze `@automerge/automerge-repo*` in `package.json` **non sono usate da nessuna
riga di `src/`**: sono lì per la v2. Nota che `automerge-repo` presuppone un peer che fa da
server di sincronizzazione: adottarlo significherebbe comunque ospitare quel server nel
plugin nativo. Alternativa più semplice (proposta): **non** usare `automerge-repo` e parlare
il protocollo sotto, fatto di snapshot completi `A.save` + `importDoc`.

### 3.3 Ruoli e scoperta

- **Host**: mostra il QR, apre la porta, risponde ai beacon UDP.
- **Guest**: inquadra il QR, ascolta i beacon, apre la WebSocket verso l'host.

**Payload del QR (proposta, da congelare come v1 del formato):**

```text
broom://pair?sid=<id-sessione>&dev=<id-dispositivo>&secret=<segreto>
          &port=<porta>&v=1[&addr=<ip-suggerito>]
```

`sid` è effimero (vive quanto la sessione di abbinamento) e serve a distinguere il peer
giusto in una rete con altri telefoni; `secret` è il segreto condiviso che autentica la
connessione (senza QR non si entra); `addr`/`port` sono un suggerimento, non la verità: la
rete può cambiare (DHCP) e per questo esiste UDP.

**Beacon UDP (proposta):** datagramma JSON periodico (~1 s) su broadcast della subnet,
`{v, sid, dev, proto, port, docHint, pairing}`. Serve a due cose: scoprire l'host quando il
suo IP è cambiato, e permettere l'auto-riconnessione **senza QR** dopo il primo abbinamento
(`pairing:true` → il guest sa che quel dispositivo è già suo e può connettersi diretto).
In assenza di QR (per esempio QR illeggibile) il guest può anche limitarsi ad ascoltare i
beacon e proporre i peer trovati — *proposta*, non necessario al primo giro.

### 3.4 Sessione: macchina a stati

```text
                 QR letto / beacon visto
 idle ────────────────────────────────► discovering
   ▲                                        │ peer compatibile
   │                                        ▼
   │                                   handshake  ── versione o segreto errati ──► failed
   │                                        │ ok
   │                                        ▼
   │                                    exchange   (snapshot completo, nei due sensi)
   │                                        │ ricevuto + validato
   │                                        ▼
   │                                    apply      (importDoc, idempotente)
   │                                        │
   └──────────────── done ◄─────────────────┘        errore in qualunque punto → idle
```

Messaggi (proposta; envelope JSON per il controllo, frame binari per i byte):

| Fase | Messaggio | Contenuto |
|---|---|---|
| handshake | `hello` | `protoVersion`, `dev`, `secret`, `schema`, `docHash`, `chunkSize` |
| handshake | `hello-ok` / `hello-err` | versione accettata, motivo del rifiuto |
| exchange | `snapshot-begin` | `totalBytes`, `sha256`, `totalChunks` |
| exchange | *(binario)* | chunk numerati, `chunkSize` ~64 KB, con indice |
| exchange | `snapshot-end` | conferma hash lato ricevente |
| apply | `applied` | `imported` (conteggi), nuovo `docHash` |
| chiusura | `bye` | motivo: `done` / `retry` / `abort` |

Regola che rende il protocollo **senza stato sui dati**: entrambi i telefoni inviano il
proprio **snapshot completo** nello stesso momento (full duplex) e ciascuno applica quello
ricevuto con `importDoc()`. Non servono cursori, vector clock né "chi ha ragione": la fusione
è commutativa per come è scritta (abbinamento per nome/id) e idempotente, quindi:

- se una sessione si interrompe a metà, si richiude tutto e si riparte da capo: nessun
  stato parziale da riconciliare;
- se lo stesso snapshot arriva due volte, il secondo `importDoc()` non aggiunge nulla;
- non esiste un ordine obbligato fra i due telefoni.

Convergenza: con la fusione manuale i due documenti diventano **equivalenti nel contenuto**
(stessi utenti, stanze, task per nome, stesso storico per id), anche se restano CRDT
distinti con storie diverse. Ri-sincronizzare è sicuro e non accumula duplicati. *Nota:* per
questo `importDoc` va reso "tombstone-aware" (§2.3 punto 1) **prima** di usarlo come passo
`apply`, altrimenti ogni sync settimanale riporta in vita i task cancellati.

### 3.5 Concorrenza e integrità

- **Snapshot, non live**: `A.save(doc)` all'inizio della fase `exchange`; le modifiche
  arrivate durante il trasferimento non entrano nello snapshot e verranno prese alla sessione
  successiva. Regola semplice, niente lock.
- **Hash come guardia**: `sha256` dello snapshot in `snapshot-begin`; se `docHash` in
  `hello` coincide col proprio, la fase `exchange` si salta (niente lavoro inutile).
- **Applicazione atomica**: `importDoc()` esegue una sola `A.change`, quindi o entra tutto o
  niente. Byte non validi → `A.load` lancia → il documento locale resta intatto (già così
  oggi).
- **Dopo l'applicazione**: `scheduleSave` salva anche il backup, e le pagine devono
  rileggere. Oggi manca un meccanismo di notifica (§1.5): `importDoc()` va affiancato da un
  evento o da un `refetch` esplicito come già fa `SettingsPage` dopo l'import manuale.

### 3.6 "Nessuna azione manuale": cosa significa davvero

Dopo il primo abbinamento si salva un record persistente per peer (`dev`, `secret`, nome,
ultimo incontro) — in `localStorage` o, meglio, `@capacitor/preferences`. All'apertura
dell'app: si ascoltano i beacon, si riconosce il peer noto, si sincronizza in background
rispetto alla UI e si aggiorna lo stato.

Limite da mettere a verbale: **Android non tiene socket aperti con l'app in background** se
non c'è un foreground service. Quindi "automatico" significa *automatico quando l'app è
aperta sui due telefoni*, non "sempre". Un foreground service permanente (notifica fissa) è
una scelta di prodotto, **da decidere**: consuma batteria ed è visibile all'utente.

### 3.7 Sicurezza

- La rete è la LAN di casa; il modello di minaccia è "qualcuno sulla stessa WiFi".
- Il `secret` nel QR autentica l'abbinamento (chi non ha inquadrato il QR non si connette,
  e l'host rifiuta `hello` con segreto errato). Non cifra nulla: i dati viaggiano in chiaro
  sulla LAN.
- TLS non è la strada facile: una WebSocket `wss` richiede un certificato, e un certificato
  self-signed non è accettato dal client browser senza pinning. L'unico modo pulito è
  terminare `wss` nel plugin nativo con certificato generato in fase di abbinamento e
  fingerprint nel QR — **da decidere** se vale la complessità rispetto al rischio di una
  LAN domestica.
- Da evitare: rendere l'host raggiungibile fuori dalla LAN, o accettare `hello` senza
  segreto "per comodità".

### 3.8 Criteri di accettazione della v2 (verificabili)

1. Due telefoni configurati **in modo indipendente** (utenti e task diversi) si sincronizzano
   al primo abbinamento: dopo la sync **entrambi** vedono i 2 utenti, tutti i task e tutto lo
   storico. È l'invariante di §2.1 promossa a test d'integrazione sul livello di trasporto.
2. Sync ripetuta N volte: nessun duplicato (task per nome+stanza, storico per id).
3. Connessione interrotta a metà trasferimento: i due documenti restano validi e la sessione
   successiva completa.
4. Secondo incontro **senza QR**: si sincronizza da solo.
5. Nessun traffico verso internet durante la sincronizzazione (verificabile con un proxy o
   dai log di rete).
6. Un task cancellato su un telefono non ricompare dopo la sync (richiede §2.3 punto 1).

---

## 4. Riepilogo delle decisioni ancora aperte

| # | Domanda | Default proposto |
|---|---|---|
| 1 | Plugin nativo proprio per UDP + WS server, o fork di uno esistente? | Plugin proprio, minimale, solo `localhost`+LAN |
| 2 | `automerge-repo` o protocollo proprio su `A.save`/`importDoc`? | Protocollo proprio: meno superficie, la fusione è già scritta |
| 3 | La fusione deve onorare le cancellazioni? | Sì, prima della v2 (altrimenti §3.8 punto 6 non passa) |
| 4 | Le impostazioni (`broom_settings`) devono sincronizzarsi? | No, restano per dispositivo; l'identità (`broom_user_id`) mai |
| 5 | `wss` con certificato generato, o chiaro sulla LAN? | Chiaro su LAN + segreto nel QR, e lo si dichiara nella UI |
| 6 | Foreground service per la sync "sempre"? | No nella prima versione: sync quando l'app è aperta |

---

## 5. Due lavori piccoli in sospeso (specificati, non fatti)

Entrambi in **Impostazioni**, indipendenti dalla v2, entrambi piccoli. Stato: **da fare**.

### 5.A — Bottone "Controlla aggiornamenti" con link diretto

**Problema oggi:** l'unico controllo è automatico, silenzioso e limitato a una volta ogni
24 h; se il controllo automatico non trova nulla (o fallisce, caso in cui la finestra di 24 h
viene comunque bruciata — §1.6) l'utente non ha modo di chiedere "sono aggiornato?".

**Cosa serve:**

1. Una sezione in Impostazioni (o un bottone accanto al footer versione) "Controlla
   aggiornamenti".
2. Al tocco: controllo **che ignora il throttle** (nuova opzione in `checkForUpdate`, per
   esempio `{ force: true }`, senza toccare il comportamento del controllo automatico).
3. Tre esiti distinti, non uno solo: *sei aggiornato (vX)* · *nuova versione disponibile
   vY* con link diretto alla pagina GitHub
   (`https://github.com/Lukentony/broom/releases/latest`, oppure `html_url` della release
   trovata) · *controllo non riuscito* (offline, API giù, quota esaurita).
4. Nessun download e nessuna installazione automatica: il link apre il browser, l'utente
   scarica l'APK come fa oggi. Coerente con la firma debug e con l'installazione manuale.

**Vincoli:** non introdurre dipendenze; riusare `parseVersion`/`isNewer`. Una decisione da
prendere, con il default consigliato: il timestamp del controllo va scritto **solo dopo un
controllo riuscito**, così un errore di rete non spegne il controllo automatico per 24 h
(è il difetto descritto in §1.6). Il comportamento del controllo automatico non deve
cambiare.

### 5.B — Crediti "creato da" nelle Impostazioni

**Situazione oggi:** il footer dice solo `Broom Ecosystem — v0.1.10`.

**Cosa serve:** una riga di credito visibile in Impostazioni, per esempio sotto la versione:

> *creato da Luca*

**Vincoli:** solo testo, nessun logo, nessuna immagine nuova, nessuna chiamata di rete; una
riga sola nel footer già esistente, in linea con lo stile del posto (maiuscoletto, colore
`ink3`). Se si vuole un link al profilo GitHub, va deciso esplicitamente: apre il browser e
porta fuori dall'app.

---

## 6. Stato di verifica del repository (2026-10-24)

Comandi e valori attesi, per ricontrollare senza rifare l'analisi:

| Controllo | Comando | Atteso |
|---|---|---|
| Test | `npm ci && npx vitest run` | 7 file, **118 test** verdi |
| Build | `npm run build` | `dist/` generata (avviso: chunk > 500 kB, non bloccante) |
| Lint | `npm run lint` | **non eseguibile**: `eslint: not found`, vedi lacune |
| Versione Automerge | `node -e "console.log(require('./node_modules/@automerge/automerge/package.json').version)"` | 3.3.2 |
| Nessuna chiamata di rete oltre GitHub | `grep -rn "fetch(" src/ \| grep -v __tests__` | solo `services/updateCheck.js` |
| `automerge-repo` inutilizzato | `grep -rn "automerge-repo" src/` | nessun risultato |
| Il merge distrugge dati | probe descritto in §2.1 | `users=1, tasks=1, completions=1` dopo il merge |

**Lacune di documentazione trovate:**

- I commenti in `store.js`, `storage.js` e `WhoAreYouModal.jsx` rimandano a
  `PIANO_BROOM_V1_10.md`, che **non è nel repository** (né in storia Git): il piano vive
  altrove. Questo documento copre la parte architetturale; il piano resta un riferimento
  esterno non versionato.
- La CI non esegue i test (§1.2): il contratto della fusione di §2.2 è protetto solo da chi
  lancia i test a mano.
- **Lo script `lint` non è utilizzabile**: `package.json` dichiara
  `eslint . --ext js,jsx --max-warnings 0` ma `eslint` non è fra le `devDependencies`
  (**verificato**: `npm run lint` → `sh: 1: eslint: not found`, dopo `npm ci` pulito).
  O si aggiunge la dipendenza e la configurazione, o si toglie lo script: oggi promette un
  controllo che non esiste.
- Codice non raggiunto da nessun percorso di produzione ma ancora presente:
  `logic/idempotency.js` (`generateIdempotencyKey`) e `computeVacationShift` in
  `logic/scheduling.js` sono usati solo dai test; la dipendenza `tailwind-merge` non è
  importata da nessun file; `SCHEMA_VERSION` in `App.jsx` viene scritto e mai letto.
  Sono candidati alla pulizia, **non** da toccare durante un lavoro di documentazione.
- `README.md` descrive correttamente lo stato attuale (scambio manuale, QR e sync automatica
  come prossimo passo): questa mappa e il README non si contraddicono.
