# GymTrek – Informativa privacy

*English version below.*

Ultimo aggiornamento: 23 dicembre 2026.

Questa informativa vale per **GymTrek per Android** e **GymTrek per iPhone**. Dove le due app sono
diverse, è scritto.

GymTrek è un'app per registrare gli allenamenti in palestra e, se attivata, l'alimentazione.
**Non ha account e non ha server propri: tutti i dati che inserisci restano sul tuo telefono.**
Chi sviluppa l'app non riceve, non vede e non conserva nessuno dei tuoi dati di allenamento,
salute o alimentazione. Riceve solo i voti e le idee che scegli di inviare dalla sezione Idee
(vedi sotto). Su Android lo scanner dei codici usa una libreria di Google, che invia a Google
statistiche tecniche (vedi "Fotocamera e scanner").

## Quali dati gestisce l'app, e dove restano

- Schede, allenamenti, serie, pesi, note, misure corporee (peso, circonferenze, percentuale di
  grasso), profilo (sesso, anno di nascita, altezza), diario alimentare, obiettivi e impostazioni:
  **solo sul telefono**, nella memoria privata dell'app.
- I report PDF vengono creati sul telefono ed escono solo se scegli tu di condividerli. Su Android
  il file resta nella memoria temporanea dell'app; su iPhone viene cancellato quando chiudi il menu
  di condivisione.
- Una scheda condivisa (file `.gymplan` o codice QR) contiene **solo la scheda** (giornate,
  esercizi, serie, ripetizioni, recuperi, note): niente storico, pesi usati, misure,
  alimentazione o dati personali. Esce dal telefono solo quando scegli tu a chi mandarla.
- **Crea scheda con l'AI** (su Android): l'app prepara una richiesta con le tue scelte e l'elenco degli
  esercizi ufficiali. L'app non la invia a nessuno: sei tu a copiarla o condividerla con l'assistente
  che scegli, che la tratta secondo la propria informativa. I tuoi allenamenti delle ultime 4 settimane
  e i record sono inclusi solo se lo attivi tu.
- Durante un allenamento le notifiche (e su iPhone la **Live Activity**) mostrano sulla schermata di
  blocco l'esercizio, il peso e il tempo, e permettono di confermare una serie anche con il telefono
  bloccato. Puoi spegnerle nelle impostazioni del telefono.

## Collegamenti a internet

L'app usa internet solo per:

- **liste ufficiali** (esercizi, schede modello, alimenti base): scarica file pubblici da GitHub.
  Non invia nessun dato tuo;
- **Open Food Facts** (solo nella sezione Alimentazione, quando cerchi un prodotto per nome o con
  lo scanner): invia il testo cercato o il codice a barre al servizio pubblico Open Food Facts
  (openfoodfacts.org), che risponde con i dati del prodotto. Non vengono inviati altri dati;
- **Google Play o App Store** (solo se GymTrek Pro è disponibile): l'acquisto e il rinnovo
  dell'abbonamento, e il riscatto dei codici del Pro a vita, sono gestiti interamente da Google (su
  Android) o da Apple (su iPhone), secondo le loro informative privacy. L'app chiede al negozio solo
  se l'abbonamento o il Pro a vita sono attivi; non riceve i tuoi dati di pagamento;
- **bacheca delle idee**: scarica da GitHub il file pubblico con le idee e i voti, insieme alle
  liste ufficiali. Se hai acceso gli avvisi sulle idee, l'app può controllarlo anche una volta al
  giorno in background. Non invia nessun dato tuo;
- **sezione Idee** (solo quando voti, ritiri un voto, proponi un'idea o chiedi di cancellare i
  tuoi dati): vedi "Sezione Idee";
- **statistiche tecniche dello scanner** (solo su Android): vedi "Fotocamera e scanner".

Come ogni collegamento internet, il servizio contattato vede l'indirizzo IP del telefono.

## Fotocamera e scanner

La fotocamera serve solo a leggere codici a barre e codici QR, quando apri lo scanner e con il tuo
permesso: nessuna foto viene salvata o inviata.

**Su iPhone** i codici vengono letti sul telefono con le funzioni di iOS: la lettura non invia nulla.

**Su Android** lo scanner usa **ML Kit**, una libreria di Google. Le immagini della fotocamera e i
codici letti vengono elaborati **sul telefono** e ML Kit non li invia a Google.

La libreria invia però a Google, con collegamento cifrato, dati tecnici per la diagnostica e le
statistiche d'uso: informazioni sul telefono (per esempio marca, modello e versione di Android) e
sull'app (nome e versione), identificativi dell'installazione, prestazioni, impostazioni usate,
dimensione dei dati elaborati, tipo di evento ed eventuali errori. Non contengono allenamenti,
misure, alimentazione o testi scritti da te. Chi sviluppa GymTrek non riceve questi dati. Google li
tratta secondo la sua [informativa privacy](https://policies.google.com/privacy) e dichiara di non
passarli ad altri.

Se non usi lo scanner puoi sempre cercare i prodotti per nome.

## Sezione Idee

Nella sezione Idee puoi votare le idee per l'app e proporne di nuove. Per contare i voti, l'app
invia a un **modulo Google gestito dallo sviluppatore** (Google Forms; le risposte finiscono in
un foglio Google che vede solo lo sviluppatore):

- un **identificativo casuale dell'installazione**, creato dall'app e non legato al telefono, al
  tuo nome, al tuo account Google o al tuo Apple Account;
- per un voto: il numero dell'idea, se voti o ritiri il voto, e quando;
- per una proposta: il titolo, la descrizione, la categoria e la lingua che scrivi, un codice
  casuale della proposta e quando l'hai inviata;
- per una richiesta di cancellazione: l'identificativo e quando l'hai chiesta.

**Non vengono inviati** dati di allenamento, salute, alimentazione o profilo, né il tuo nome o
la tua email. Il modulo non chiede l'accesso a Google. Google, che gestisce il modulo, vede
l'indirizzo IP del telefono come in ogni collegamento.

Le proposte vengono lette dallo sviluppatore prima di essere pubblicate: non scrivere dati
personali nel testo. Le idee pubblicate (con il testo eventualmente corretto o tradotto) e il
numero dei voti diventano pubblici nella bacheca dell'app, senza nessun identificativo.

**Segnala (su iPhone):** su ogni idea pubblicata, "Segnala" apre la tua app di posta con un'email già
scritta ad appgymtrackers@gmail.com, con il numero e il titolo dell'idea. L'email parte solo se la
mandi tu, e lo sviluppatore riceve il tuo indirizzo email come in ogni email.

**Per quanto tempo:** i voti e le proposte pubblicate restano nel foglio finché l'idea è nella
bacheca, perché servono a contare i voti. Le proposte non pubblicate vengono cancellate dal foglio
entro 30 giorni dalla decisione.

**Cancellazione:** in **Impostazioni → Idee → Elimina le mie idee e i miei voti** l'app cancella
dal telefono le tue proposte e i tuoi voti e invia una richiesta di cancellazione per il tuo
identificativo. Lo sviluppatore cancella dal foglio tutte le righe di quell'identificativo al
conteggio successivo, e comunque entro 30 giorni. Le idee già pubblicate restano nella bacheca,
senza più alcun legame con te. Da quel momento l'app usa un identificativo nuovo.

La sezione Idee è facoltativa: se non voti e non proponi, non viene inviato nulla. Le notifiche
sulle idee sono locali (create dall'app sul telefono) e si attivano solo se lo scegli tu; con gli
avvisi spenti l'app non fa nessun controllo in background.

## Backup

- **Backup su file**: lo crei tu dalle Impostazioni e scegli dove salvarlo. Contiene anche i tuoi
  voti, le tue proposte e l'identificativo della sezione Idee, così su un telefono nuovo continui
  a vedere le tue idee.
- **Backup automatico di Android**: se è attivo nelle impostazioni di Android, il sistema salva i
  dati dell'app nello spazio di backup del **tuo** account Google. GymTrek lo permette solo
  sui telefoni con blocco schermo (PIN, sequenza o impronta), cioè quando il backup è cifrato in
  modo che nemmeno Google possa leggerlo. Puoi disattivarlo dalle impostazioni di Android.
- **Backup di iCloud o del computer (iPhone)**: se è attivo nelle impostazioni dell'iPhone, il
  sistema salva anche i dati dell'app nel backup del **tuo** Apple Account o del tuo computer. Il
  backup di iCloud è cifrato da Apple; la cifratura end-to-end, che impedisce anche ad Apple di
  leggerlo, richiede la Protezione avanzata dei dati. Puoi escludere GymTrek dal backup di iCloud
  nelle impostazioni dell'iPhone.

## Nessuna pubblicità, nessun tracciamento

L'app non contiene pubblicità né strumenti di tracciamento, e non vende dati a nessuno. Lo
sviluppatore non raccoglie statistiche d'uso; le uniche sono quelle tecniche che, su Android, la
libreria dello scanner invia a Google, descritte sopra.

## Cancellare i dati

Disinstallando l'app i dati sul telefono vengono cancellati. Il backup automatico di Android si
cancella dalle impostazioni di Android (Google → Backup) o dal tuo account Google; quello di iCloud
dalle impostazioni dell'iPhone (nome → iCloud → Gestisci spazio → Backup). I file di backup che hai
salvato tu restano dove li hai messi. Per i voti e le proposte già inviati dalla
sezione Idee usa prima "Elimina le mie idee e i miei voti" (vedi sopra): disinstallare l'app non
li cancella dal foglio dello sviluppatore.

## Contatti

Per domande sulla privacy: appgymtrackers@gmail.com.

---

# GymTrek – Privacy policy

Last updated: 23 December 2026.

This policy applies to **GymTrek for Android** and **GymTrek for iPhone**. Where the two apps differ,
it says so.

GymTrek is an app to log gym workouts and, if turned on, nutrition. **It has no accounts and
no servers of its own: all the data you enter stays on your phone.** The developer does not
receive, see or keep any of your training, health or nutrition data. The developer only receives
the votes and ideas you choose to send from the Ideas section (see below). On Android the code
scanner uses a Google library, which sends technical statistics to Google (see "Camera and scanner").

## What data the app handles, and where it stays

- Plans, workouts, sets, weights, notes, body measurements (weight, circumferences, body fat),
  profile (sex, birth year, height), food diary, goals and settings: **only on the phone**, in
  the app's private storage.
- PDF reports are created on the phone and leave it only if you choose to share them. On Android the
  file stays in the app's temporary storage; on iPhone it is deleted when you close the share menu.
- A shared plan (`.gymplan` file or QR code) contains **only the plan** (days, exercises, sets,
  repetitions, rests, notes): no history, weights used, measurements, nutrition or personal data.
  It leaves the phone only when you choose whom to send it to.
- **Create a plan with AI** (on Android): the app prepares a request with your choices and the list of
  official exercises. The app sends it to no one: you copy it or share it with the assistant you
  choose, which handles it under its own privacy policy. Your workouts of the last 4 weeks and your
  records are included only if you turn that on.
- During a workout the notifications (and the **Live Activity** on iPhone) show the exercise, weight
  and time on the lock screen, and let you confirm a set while the phone is locked. You can turn them
  off in the phone settings.

## Internet connections

The app uses the internet only for:

- **official lists** (exercises, template plans, base foods): it downloads public files from
  GitHub. None of your data is sent;
- **Open Food Facts** (only in the Nutrition section, when you search a product by name or with
  the scanner): the search text or the barcode is sent to the public Open Food Facts service
  (openfoodfacts.org), which answers with the product data. No other data is sent;
- **Google Play or App Store** (only when GymTrek Pro is available): buying and renewing the
  subscription, and redeeming codes for lifetime Pro, are handled entirely by Google (on Android) or
  Apple (on iPhone), under their privacy policies. The app only asks the store whether the
  subscription or lifetime Pro is active; it never receives your payment details;
- **board of ideas**: it downloads from GitHub the public file with the ideas and votes, together
  with the official lists. If you turned on idea notifications, the app may also check it once a day
  in the background. None of your data is sent;
- **Ideas section** (only when you vote, withdraw a vote, suggest an idea or ask to delete your
  data): see "Ideas section";
- **technical statistics of the scanner** (Android only): see "Camera and scanner".

As with any internet connection, the service contacted sees the phone's IP address.

## Camera and scanner

The camera is only used to read barcodes and QR codes, when you open the scanner and with your
permission: no photo is saved or sent.

**On iPhone** codes are read on the phone with iOS features: reading them sends nothing.

**On Android** the scanner uses **ML Kit**, a Google library. Camera images and the codes read are
processed **on the phone**, and ML Kit does not send them to Google.

The library does send Google, over an encrypted connection, technical data for diagnostics and usage
statistics: information about the phone (for example brand, model and Android version) and the app
(name and version), identifiers of the installation, performance, settings used, size of the data
processed, type of event and any errors. They hold no workouts, measurements, nutrition or texts you
wrote. The developer of GymTrek does not receive this data. Google handles it under its
[privacy policy](https://policies.google.com/privacy) and states that it does not pass it on to others.

If you do not use the scanner, you can always search products by name.

## Ideas section

In the Ideas section you can vote for ideas for the app and suggest new ones. To count the votes,
the app sends to a **Google form run by the developer** (Google Forms; the answers go to a Google
sheet only the developer can see):

- a **random installation id**, created by the app and not tied to the phone, your name, your
  Google account or your Apple Account;
- for a vote: the idea number, whether you vote or withdraw the vote, and when;
- for a suggestion: the title, description, category and language you write, a random code of
  the suggestion and when you sent it;
- for a deletion request: the id and when you asked.

**No** training, health, nutrition or profile data is sent, nor your name or email. The form does
not ask you to sign in to Google. Google, which runs the form, sees the phone's IP address as with
any connection.

Suggestions are read by the developer before they are published: do not write personal data in
them. Published ideas (with text possibly corrected or translated) and vote counts become public
on the app's board, without any id.

**Report (on iPhone):** on every published idea, "Report" opens your mail app with an email already
written to appgymtrackers@gmail.com, with the idea's number and title. The email leaves only if you
send it, and the developer receives your email address as with any email.

**How long:** votes and published suggestions stay in the sheet while the idea is on the board,
because they are needed to count the votes. Suggestions that are not published are deleted from
the sheet within 30 days of the decision.

**Deletion:** in **Settings → Ideas → Delete my ideas and votes** the app deletes your suggestions
and votes from the phone and sends a deletion request for your id. The developer deletes every row
of that id from the sheet at the next count, and in any case within 30 days. Ideas already
published stay on the board, with no link to you anymore. From then on the app uses a new id.

The Ideas section is optional: if you do not vote or suggest, nothing is sent. Notifications about
ideas are local (created by the app on the phone) and only on if you choose so; with them off the
app makes no background check.

## Backups

- **Backup file**: you create it from Settings and choose where to save it. It also holds your
  votes, your suggestions and the Ideas section id, so on a new phone you keep seeing your ideas.
- **Android automatic backup**: if it is on in the Android settings, the system saves the app data
  in the backup space of **your** Google account. GymTrek allows it only on phones with a screen
  lock (PIN, pattern or fingerprint), that is when the backup is encrypted so that not even Google
  can read it. You can turn it off in the Android settings.
- **iCloud or computer backup (iPhone)**: if it is on in the iPhone settings, the system also saves
  the app data in the backup of **your** Apple Account or your computer. iCloud backups are encrypted
  by Apple; end-to-end encryption, which keeps even Apple from reading them, requires Advanced Data
  Protection. You can leave GymTrek out of the iCloud backup in the iPhone settings.

## No advertising, no tracking

The app contains no advertising or tracking tools, and does not sell data to anyone. The developer
collects no usage statistics; the only ones are the technical ones that, on Android, the scanner
library sends to Google, described above.

## Deleting data

Uninstalling the app deletes the data on the phone. Android's automatic backup is deleted from the
Android settings (Google → Backup) or from your Google account; the iCloud backup from the iPhone
settings (name → iCloud → Manage Storage → Backups). Backup files you saved stay where you put them.
For votes and suggestions already sent from the Ideas section, first use "Delete my
ideas and votes" (see above): uninstalling the app does not delete them from the developer's
sheet.

## Contact

Privacy questions: appgymtrackers@gmail.com.
