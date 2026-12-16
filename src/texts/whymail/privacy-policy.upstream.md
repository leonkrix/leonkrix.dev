# Datenschutzerklärung WhyMail

Stand: 15. Dezember 2026

## 1. Wer verantwortlich ist

Verantwortlich für diese App ist:

[NAME DES HERAUSGEBERS]
[ANSCHRIFT]
Telefon: [TELEFON]
E-Mail: whymail.app@gmail.com

Das ist auch die Adresse für alle Fragen zum Datenschutz.

## 2. Das Wichtigste in Kürze

- WhyMail ist ein E-Mail-Programm. Es hat **keinen eigenen Server**. Die App verbindet sich direkt mit dem Server deines
  Mailanbieters (IMAP und SMTP). Deine Mails, Adressen und dein Passwort gehen **nicht an uns**.
- Alles, was die App von deinen Mails speichert, liegt **auf deinem Gerät**.
- **Keine Werbung, keine Nutzungsanalyse, kein Tracking, keine Weitergabe oder Verkauf von Daten.**
- Berichte über Abstürze und Fehler sowie Feedback schickst nur du, nachdem du gesehen hast, was drinsteht.
- Bilder aus dem Internet lädt die App in einer Mail nur für Absender, bei denen du es erlaubt hast.
- Die App ist für Personen ab 18 Jahren gedacht.

## 3. Was auf deinem Gerät gespeichert wird

- Deine Zugangsdaten zum Mailkonto: Adresse, Benutzername und die Server deines Anbieters. Das Passwort ist mit einem
  Schlüssel aus dem Android Keystore verschlüsselt und verlässt das Gerät nur auf dem Weg zu deinem Mailanbieter.
- Deine Mails (Kopfzeilen, Texte, Anhänge), die Chats und Kontakte, die die App daraus bildet, Entwürfe, noch nicht
  gesendete Mails und Änderungen, ein Suchindex und deine Einstellungen, auch die je Chat und Kontakt (zum Beispiel
  stumm, angeheftet, abgemeldet, Bilder erlaubt). Die Mails schützt die Verschlüsselung deines Geräts.
- WhyMail lädt nach und nach **die Mails deines Kontos** von deinem Mailanbieter auf das Gerät: zuerst die der letzten
  30 Tage, danach die älteren (aus dem Spam-Ordner nur die der letzten 30 Tage). Ältere Mails lädt die App im WLAN
  ohne Grenze, über mobile Daten höchstens 90 Tage zurück, und nur solange mindestens 1 GB Speicher frei ist.
- Anhänge liegen im privaten Speicher der App. Die App braucht dafür keinen Zugriff auf deine Dateien. WhyMail lädt
  Anhänge von Mails der letzten 30 Tage **automatisch im Hintergrund** von deinem Mailanbieter, ohne dass du sie
  antippst, zurzeit bis 10 MB je Datei und solange genug Speicher frei ist. In den Einstellungen wählst du unter
  „Anhänge automatisch laden“, ob das nur per WLAN geschieht (so ist es voreingestellt), auch über mobile Daten oder
  gar nicht. Alle anderen lädt die App, wenn du sie antippst. „Geladene Anhänge löschen“ entfernt sie wieder vom Gerät.
  Dateien von Mails, die noch nicht fertig gesendet sind, bleiben dabei erhalten.
- **Was Android und andere Apps davon bekommen:**
  - Eine Benachrichtigung über eine neue Mail zeigt den Absender und den Anfang der Mail (bis zu 100 Zeichen), sonst
    den Betreff. Zum Sperrbildschirm siehe Abschnitt 6.
  - Für einen Chat mit neuer Mail gibt die App Android eine Verknüpfung: den Titel des Chats, Namen und Adressen der
    Absender und ein Bild mit Anfangsbuchstaben. Damit zeigt Android die Benachrichtigung als Unterhaltung und, wenn
    du es erlaubst, als schwebendes Chat-Fenster.
  - Öffnest du einen Anhang, bekommt die App, die ihn anzeigt, Zugriff auf genau diese Datei. „Speichern unter“ legt
    eine Kopie an dem Ort ab, den du wählst; sie gehört dann nicht mehr zu WhyMail.
  - Hängst du eine Datei an oder teilst du aus einer anderen App Text oder Dateien mit WhyMail, behält WhyMail eine
    Kopie im privaten Speicher, bis du die Datei oder den Entwurf entfernst. Sendest du die Mail, bleibt die Kopie der
    Datei als geladener Anhang dieser Mail auf dem Gerät.
  - Kopierst du Text aus einer Mail, liegt er in der Zwischenablage von Android.
- **Nichts davon kommt in ein Cloud-Backup oder auf ein neues Gerät.** Auf einem neuen Gerät legst du das Konto neu an,
  die Mails kommen vom Server.
- **Löschen:** „Abmelden“ in den Einstellungen löscht alles von diesem Konto auf dem Gerät: Mails, Chats,
  Kontakte, Anhänge, Entwürfe, das Passwort und die zwischengespeicherten Bilder der Mail-Ansicht. Es bleiben Dateien,
  die du mit „Speichern unter“ abgelegt hast, sowie Absturzberichte, das Diagnoseprotokoll (Abschnitt 5) und
  Einstellungen der App, die zu keinem Konto gehören (zum Beispiel das Design). Beim Deinstallieren der App löscht
  Android alle Daten der App. Die Mails auf dem Server deines Anbieters bleiben unberührt.

## 4. Was die App über das Netz sendet

| Wohin | Wozu | Was dabei übertragen wird |
| --- | --- | --- |
| Server deines Mailanbieters (IMAP, SMTP) | Mails und Anhänge holen, Mails senden und eine Kopie in „Gesendet“ ablegen, deine Änderungen übernehmen (gelesen, markiert, verschoben, gelöscht), neue Mails sofort melden | deine Zugangsdaten, deine Mails; immer verschlüsselt (TLS, mit Prüfung des Zertifikats) |
| Server unter der Domain deiner Adresse (`autoconfig.` mit deiner Domain und die Domain selbst) und die Konfigurationsdatenbank von Mozilla (`autoconfig.thunderbird.net`), über HTTPS | die Servereinstellungen zu deiner Adresse finden, wenn du ein Konto anlegst | die **Domain** deiner Adresse (der Teil nach dem @) und die IP-Adresse deines Geräts |
| Google Public DNS (`dns.google`) über HTTPS | wenn dort nichts gefunden wurde: den Mailserver der Domain nachschlagen (MX) | die Domain und die IP-Adresse deines Geräts |
| Server unter dem Namen der gefundenen Mailserver (höchstens drei, auch unter ihren übergeordneten Domains) und noch einmal die Datenbank von Mozilla, über HTTPS | dort nach den Servereinstellungen fragen | den Namen des Mailservers oder seiner Domain und die IP-Adresse deines Geräts |
| Server, auf denen Bilder einer Mail liegen (der Absender der Mail bestimmt sie), über HTTPS | Bilder in einer Mail anzeigen, **nur für Absender, bei denen du es erlaubt hast** | die Adresse des Bildes, die IP-Adresse deines Geräts und was die Browser-Komponente von Android bei jeder Anfrage mitsendet: ihre Kennung (sie nennt die Android-Version und kann das Gerätemodell nennen), die Sprachen deines Geräts und je nach Version den Namen der App; keine Cookies |
| der DNS-Server deines Netzwerks | vor jeder Verbindung die Adresse des Servers nachschlagen, wie bei jeder App | den Namen des Servers (zum Beispiel `autoconfig.` mit deiner Domain) und die IP-Adresse deines Geräts; unverschlüsselt, außer Android verschlüsselt DNS („Privates DNS“). Der Name des Servers steht außerdem unverschlüsselt im Aufbau der TLS-Verbindung |

Nie übertragen werden bei der Suche nach den Servereinstellungen der Teil deiner Adresse vor dem @, die ganze Adresse
und das Passwort. Leitet einer dieser Server weiter, folgt die App höchstens drei Weiterleitungen, nur über HTTPS; auch
jeder Server, an den weitergeleitet wird, sieht dann die IP-Adresse deines Geräts.

**Mails mit Formatierung und Bilder.** WhyMail zeigt eine solche Mail in einer geschützten Ansicht: Programmcode aus der
Mail läuft nicht (kein JavaScript), eingebettete Seiten und Eingabefelder sind entfernt, Cookies sind aus, und außer
Bildern lädt die Ansicht nichts aus dem Internet. Bilder, die in der Mail selbst stecken, zeigt die App direkt. **Bilder
aus dem Internet sind blockiert**, bis du im Hinweis über der Mail „Für diesen Absender immer laden“ antippst. Danach
lädt die App die Bilder in Mails mit der Adresse dieses Absenders, auch in späteren, über HTTPS von den Servern, die die
Mail nennt. Diese Server sehen dabei deine IP-Adresse und können erkennen, dass und wann du die Mail geöffnet hast; die
Adresse eines Bildes kann dafür eine Kennung enthalten, die der Absender für dich vergeben hat. Du nimmst die Erlaubnis
im Kontakt des Absenders mit dem Schalter „Bilder aus dem Internet laden“ zurück. Die Ansicht speichert geladene Bilder
zwischen; „Abmelden“ löscht sie. Die Ansicht ist eine Komponente von Android (WebView): WhyMail hat ihre
Nutzungsberichte an Google und ihre Prüfung von Adressen bei Google (Safe Browsing) abgeschaltet.

**Links und Abmelden.** Ein Link in einer Mail öffnet sich in deinem Browser oder einer anderen App, erst nach deinem
Tipp. Bei Weblinks zeigt WhyMail vorher, wohin sie führen (mit „Vor dem Öffnen von Links fragen“ abschaltbar; bei
verdächtigen Links immer). Ein Link auf eine Mail-Adresse öffnet eine neue Mail in WhyMail, einer auf eine Telefonnummer
die Telefon-App. „Abmelden“ bei einem Newsletter fragt zuerst und öffnet dann die Abmeldeseite des Absenders in deinem
Browser oder sendet eine Mail aus deinem Konto an seine Abmeldeadresse. Die App selbst stellt dabei keine Anfrage an den
Absender.

Beim Nachschlagen des Mailservers (MX) sendet die App die Anfrage über HTTPS an Google Public DNS. Nach eigenen
Angaben speichert Google die Anfrage samt IP-Adresse in temporären Protokollen, die es normalerweise innerhalb von
24 bis 48 Stunden löscht. Für Sicherheit und den Schutz vor Missbrauch kann es sie länger behalten. Daneben behält
Google eine Stichprobe ohne IP-Adresse, mit der angefragten Domain und einem Ort auf Stadt- oder Regionsebene. Das
sind Angaben von Google, auf die wir keinen Einfluss haben.

## 5. Berichte an das Team

- Stürzt die App ab, speichert sie einen Bericht auf dem Gerät. Beim nächsten Start mit einem Konto bietet sie an,
  ihn **über WhyMail zu senden**. Du siehst alle wartenden Berichte auf dem Bildschirm zum Schreiben einer Mail.
  Wenn du das Angebot oder den Entwurf schließt, bleiben die Dateien auf dem Gerät. Lehnst du ab oder sendest du,
  werden die Dateien gelöscht. Es bleiben höchstens fünf Absturzberichte gespeichert.
- Ein Absturzbericht enthält die Art des Fehlers (Klassennamen), den Stapel der Aufrufe (Namen aus dem Programmcode mit
  Zeilennummer), die App-Version, die Android-Version sowie Hersteller und Modell des Geräts. **Keine Texte aus
  Fehlermeldungen, keine Mails, keine Adressen, keine Zugangsdaten.**
- Feedback und Fehlerberichte kannst du in den Chat- und Mail-Listen sowie in den Einstellungen („Feedback senden“)
  schreiben, oder einen Fehlerbericht im Menü einer Bubble (einer Mail im Chat, „Anzeigefehler melden“). Wie ein
  Absturzbericht nennt ein Bericht die App-Version, die Android-Version sowie Hersteller und Modell des Geräts. WhyMail
  hängt das lokale **Diagnoseprotokoll** an den Entwurf, wenn es vorhanden ist. Das Protokoll listet Ereignisse (Uhrzeit
  auf die Minute, Art, Anzahl oder Fehlerklasse; ab Android 11 auch, wann und warum ein Prozess der App früher beendet
  wurde und wie wichtig er Android dabei war, als Kennungen von Android ohne dessen Texte; bei Änderungen, die der
  Mail-Server mehrmals abgelehnt hat, deren Art, etwa „gelesen“ oder „gelöscht“, und den Kurzcode des Servers ohne
  dessen Text; bei einer Mail, die der Server endgültig abgelehnt hat, deren Fehlerart und den Antwortcode des Servers
  ohne dessen Text und ohne Adresse) und bleibt nach dem Senden auf deinem Gerät. Es ist höchstens 64 KB groß; ist es
  voll, fallen die ältesten Einträge weg. Du kannst den Anhang vor dem Senden entfernen. Absturzberichte enthalten es
  nie.
- Ein Bericht zu einer Bubble enthält technische Angaben, etwa die Parser-Version, ob ein Zitat oder eine Signatur
  erkannt wurde und wie groß die Textteile sind. WhyMail hängt die **Struktur der Mail** automatisch an: eine Textdatei
  mit diesen Angaben und dem Aufbau der Mail und ihrer Bubble. Darin ist jeder Buchstabe durch „a“ oder „A“ ersetzt
  (Groß- und Kleinschreibung bleibt sichtbar), jede Ziffer durch „9“ und andere Zeichen wie Emojis durch „*“. Lesbar
  bleiben nur eine feste Liste allgemeiner Wörter, an denen die App Zitate, Grußformeln, Signaturen sowie Kopf und Fuß
  von Newslettern erkennt (zum Beispiel „schrieb“, „Von“, „Grüße“ oder „abmelden“), und technische Bezeichnungen der
  Formatierung. Satzzeichen, Leerzeichen und die Länge der Wörter und Zeilen bleiben; man erkennt also, wo ein Link oder
  eine Adresse steht, aber nicht, wie sie lautet. Ist die Mail eine Antwort, sagt ein Buchstabe pro Zeile, ob die Zeile
  neu ist oder auch in der beantworteten Mail steht; diese Mail selbst ist nicht enthalten. Betreff, Absender und
  Kopfzeilen bleiben draußen; nur einige Ja/Nein-Angaben dazu stehen darin: ob die Mail eine andere beantwortet, ob
  ihr Betreff wie bei einer Antwort oder Weiterleitung beginnt, ob sie eine Kopfzeile zum Abmelden von einem
  Newsletter hat und ob ihr Absender eine No-reply-Adresse ist (etwa noreply@). Du kannst auf den Anhang tippen, um
  ihn anzusehen, und ihn vor dem Senden entfernen.
- WhyMail erkennt keine Screenshots. Über die Fotoauswahl des Systems kannst du Bilder an Feedback oder einen
  Fehlerbericht anhängen. Ein Screenshot kann Mails zeigen. Die Fotoauswahl gibt der App nur die von dir gewählten
  Bilder, ohne Speicherberechtigung. WhyMail sendet ein Bild unverändert, mit seinem Dateinamen und den Angaben, die in
  der Datei stehen (bei Fotos zum Beispiel Zeit und Ort der Aufnahme).
- Du siehst vor dem Senden alles, was gesendet wird. Du kannst eine Nachricht schreiben, Anhänge entfernen oder
  den ganzen Bericht verwerfen. Der technische Teil lässt sich nicht bearbeiten. Erst wenn du den Bericht sendest,
  verlässt er dein Gerät.
- Der Bericht geht als normale Mail **aus deinem Konto** an `whymail.app@gmail.com`. Das Team sieht deine
  Absenderadresse im Kopf der Mail. Das Postfach liegt bei Google (Gmail). Das Team löscht Berichte, sobald der Fehler
  behoben ist, spätestens nach 12 Monaten. Wie bei jeder gesendeten Mail liegt eine Kopie in deinem Ordner „Gesendet“,
  bei deinem Mailanbieter und in der App; die löschst du selbst.

## 6. Berechtigungen

- **Internet und Netzwerkstatus:** zum Abrufen und Senden von Mails und um zu wissen, ob du online bist.
- **Vordergrunddienst („besonderer Zweck“) und Benachrichtigungen:** WhyMail hält eine Verbindung zu deinem
  Posteingang offen, damit neue Mails sofort ankommen. Dafür zeigt Android eine dauerhafte Benachrichtigung. Es gibt
  keinen Push-Server von uns. In den Einstellungen kannst du „Sofort-Mail“ ausschalten; dann prüft die App alle
  15 Minuten. Was eine Benachrichtigung auf dem Sperrbildschirm von der Mail zeigt, folgt der Einstellung deines
  Geräts für vertrauliche Inhalte.
- **Vordergrunddienst („Datensynchronisierung“):** nur wenn du beim Laden älterer Mails „Im Hintergrund
  herunterladen“ antippst. Dann lädt WhyMail weiter, auch wenn die App geschlossen ist, und zeigt den Fortschritt in
  einer Benachrichtigung, in der du das Laden stoppen kannst.
- **Start nach dem Neustart und Aufwecken des Geräts:** damit Sofort-Mail und die Prüfung auf neue Mails nach einem
  Neustart oder einem Update der App weiterlaufen und während einer Synchronisation das Gerät nicht einschläft.

Die App fragt keine Berechtigung für Kontakte, Dateien, Fotos, Kamera, Mikrofon oder Standort an.

## 7. Google Play

Du bekommst die App über Google Play. Google verarbeitet dabei Daten nach seinen eigenen Bedingungen (zum Beispiel für
den Download und für Statistiken über Installationen). Darauf haben wir keinen Einfluss. Wenn du in Android das Teilen
von Nutzungs- und Diagnosedaten erlaubt hast, kann Google uns in der Play Console Berichte über Abstürze und Hänger
(ANR) zeigen, mit Stacktrace, App-Version, Android-Version und Gerätemodell. Das sind Berichte von Google, nicht von
WhyMail: Wir filtern sie nicht und haben keinen Einfluss darauf, was Google hineinschreibt. Sie sind etwas anderes als
die Berichte, die du selbst über WhyMail sendest (Abschnitt 5).

## 8. Rechtsgrundlagen

- Die Verarbeitung, die zum Lesen und Senden deiner Mails nötig ist (Verbindung zu deinem Anbieter, Suche nach den
  Servereinstellungen), geschieht, um die App so zu erbringen, wie du sie nutzt (Art. 6 Abs. 1 lit. b DSGVO).
- Berichte an das Team beruhen auf deiner Einwilligung, die du mit dem Senden gibst und für die Zukunft widerrufen
  kannst (Art. 6 Abs. 1 lit. a DSGVO).
- Bilder aus dem Internet lädt die App nur mit deiner Einwilligung, die du je Absender gibst und im Kontakt des
  Absenders für die Zukunft zurücknehmen kannst (Art. 6 Abs. 1 lit. a DSGVO).
- Bei der Suche nach den Servereinstellungen und beim Laden von Bildern kann deine IP-Adresse an Server außerhalb der
  EU gelangen (Mozilla, beim MX-Nachschlagen Google Public DNS, die Server der Bilder). Wir haben keinen Einfluss
  darauf, wie diese sie verarbeiten.

## 9. Deine Rechte

Du hast das Recht auf Auskunft (Art. 15 DSGVO), Berichtigung (Art. 16), Löschung (Art. 17), Einschränkung der
Verarbeitung (Art. 18), Datenübertragbarkeit (Art. 20) und Widerspruch (Art. 21) und kannst eine erteilte Einwilligung
jederzeit widerrufen. Da die Mails nur auf deinem Gerät und bei deinem Mailanbieter liegen, kannst du sie dort selbst
einsehen und löschen. Für Daten, die wir erhalten haben (Berichte), schreib an whymail.app@gmail.com.
Du kannst dich außerdem bei einer Datenschutz-Aufsichtsbehörde beschweren, zum Beispiel bei [AUFSICHTSBEHÖRDE].

## 10. Änderungen

Ändert sich die App so, dass sie andere Daten sendet oder speichert, ändern wir diese Erklärung und das Datum oben.

---

# Privacy policy of WhyMail

Last updated: 15 December 2026

## 1. Who is responsible

The person responsible for this app is:

[NAME OF THE PUBLISHER]
[ADDRESS]
Phone: [PHONE]
Email: whymail.app@gmail.com

This is also the address for all questions about privacy.

## 2. The short version

- WhyMail is an email app. It has **no server of its own**. The app connects directly to the server of your email
  provider (IMAP and SMTP). Your Mails, addresses and your password **do not go to us**.
- Everything the app stores of your Mails is **on your device**.
- **No ads, no usage analytics, no tracking, no passing on or selling of data.**
- Only you send reports about crashes, errors or feedback, after you have seen what is in them.
- The app loads images from the internet into a Mail only for senders you have allowed.
- The app is meant for people aged 18 and over.

## 3. What is stored on your device

- Your login details for the mail account: the address, the user name and the servers of your provider. The password
  is encrypted with a key from the Android Keystore and leaves the device only on its way to your email provider.
- Your Mails (headers, texts, attachments), the Chats and Contacts that the app forms from them, drafts, Mails and
  changes that are not sent yet, a search index and your settings, also those of a Chat or Contact (for example
  muted, pinned, unsubscribed, images allowed). The encryption of your device protects the Mails.
- WhyMail downloads **the Mails of your Account** from your email provider to the device step by step: first those of
  the last 30 days, then the older ones (from the spam folder only those of the last 30 days). The app downloads older
  Mails without a limit on Wi-Fi, at most 90 days back on mobile data, and only while at least 1 GB of storage is
  free.
- Attachments are in the private storage of the app. The app needs no access to your files for that. WhyMail downloads
  the attachments of Mails of the last 30 days **automatically in the background** from your email provider, without
  a tap of yours, at the moment up to 10 MB a file and while enough storage is free. Under "Auto-download attachments"
  in the settings you choose whether that happens on Wi-Fi only (the default), also on mobile data, or not at all. The
  app loads all others when you tap them. "Delete downloaded attachments" removes them from the device again. Files of
  Mails that are not fully sent yet are kept.
- **What Android and other apps get of it:**
  - A notification about a new Mail shows the sender and the beginning of the Mail (up to 100 characters), or else
    the subject. For the lock screen see section 6.
  - For a Chat with new Mail the app gives Android a shortcut: the title of the Chat, the names and addresses of the
    senders and a picture with initials. With it Android shows the notification as a conversation and, if you allow
    it, as a floating chat window.
  - When you open an attachment, the app that shows it gets access to exactly that file. "Save as" puts a copy where
    you choose; it then no longer belongs to WhyMail.
  - When you attach a file, or share text or files from another app with WhyMail, WhyMail keeps a copy in its private
    storage until you remove the file or the draft. When you send the Mail, the copy of the file stays on the device as
    a downloaded attachment of that Mail.
  - When you copy text from a Mail, it is in Android's clipboard.
- **None of this goes into a cloud backup or to a new device.** On a new device you add the Account again and the Mails
  come from the server.
- **Deleting:** "Sign out" in the settings deletes everything of that Account from the device: Mails, Chats,
  Contacts, attachments, drafts, the password and the cached images of the Mail view. What stays: files you put
  somewhere with "Save as", crash reports, the diagnostics log (section 5) and settings of the app that belong to no
  Account (for example the theme). When you uninstall the app, Android deletes all its data. The Mails on your
  provider's server are not touched.

## 4. What the app sends over the network

| Where to | What for | What is sent |
| --- | --- | --- |
| The server of your email provider (IMAP, SMTP) | fetching Mails and attachments, sending Mails and keeping a copy in "Sent", carrying out your changes (read, starred, moved, deleted), telling you about new Mail at once | your login details, your Mails; always encrypted (TLS, with a check of the certificate) |
| Servers under the domain of your address (`autoconfig.` with your domain, and the domain itself) and the configuration database of Mozilla (`autoconfig.thunderbird.net`), over HTTPS | finding the server settings for your address when you add an Account | the **domain** of your address (the part after the @) and the IP address of your device |
| Google Public DNS (`dns.google`) over HTTPS | if nothing was found there: looking up the mail server of the domain (MX) | the domain and the IP address of your device |
| Servers under the name of the mail servers that were found (three at most, also under their parent domains) and the database of Mozilla once more, over HTTPS | asking there for the server settings | the name of the mail server or of its domain, and the IP address of your device |
| Servers that hold the images of a Mail (the sender of the Mail chooses them), over HTTPS | showing images in a Mail, **only for senders you have allowed** | the address of the image, the IP address of your device and what Android's browser component sends with every request: its identifier (it names the Android version and can name the device model), the languages of your device and, depending on its version, the name of the app; no cookies |
| The DNS server of your network | before every connection: looking up the address of the server, as with every app | the name of the server (for example `autoconfig.` with your domain) and the IP address of your device; not encrypted unless Android encrypts DNS ("Private DNS"). The name of the server also stands unencrypted in the setup of the TLS connection |

Never sent when looking for the server settings: the part of your address before the @, the whole address and the
password. If one of these servers redirects, the app follows at most three redirects, over HTTPS only; each server it is
redirected to then sees the IP address of your device too.

**Formatted Mails and images.** WhyMail shows such a Mail in a protected view: program code from the Mail does not run
(no JavaScript), embedded pages and input fields are removed, cookies are off, and the view loads nothing from the
internet but images. Images that are part of the Mail itself show directly. **Images from the internet are blocked**
until you tap "Always load for this sender" in the note above the Mail. From then on the app loads the images in Mails
that carry the address of that sender, later ones too, over HTTPS from the servers the Mail names. These servers see
your IP address and can tell that and when you opened the Mail; the address of an image can hold an identifier that the
sender made for you. You take the permission back with the switch "Load images from the internet" in the Contact of the
sender. The view caches loaded images; "Sign out" deletes them. The view is a component of Android (WebView):
WhyMail has turned off its usage reports to Google and its checks of addresses with Google (Safe Browsing).

**Links and Unsubscribe.** A link in a Mail opens in your browser or another app, only after you tap it. For web links
WhyMail first shows where they lead (you can turn this off with "Ask before opening links"; for suspicious links it
always shows). A link to an email address opens a new Mail in WhyMail, one to a phone number the phone app.
"Unsubscribe" for a newsletter asks first and then opens the sender's unsubscribe page in your browser or sends a Mail
from your Account to the sender's unsubscribe address. The app itself makes no request to the sender.

When the app looks up the mail server (MX), it sends the query over HTTPS to Google Public DNS. According to Google,
it keeps the query with the IP address in temporary logs that it normally deletes within 24 to 48 hours. It can keep
them longer for security and to protect against abuse. Google also keeps a sample without the IP address, with the
requested domain and a place at city or region level. These are statements of Google, on which we have no influence.

## 5. Reports to the team

- If the app crashes, it saves a report on the device. The next time the app starts with an Account, it offers to
  **send it through WhyMail**. You see all pending reports on the screen for writing a Mail.
  The files stay on the device if you leave the offer or close the draft. If you decline or send, the files are
  deleted. At most the last five crash reports are kept.
- A crash report contains the kind of error (class names), the stack of calls (names from the program code, with a line
  number), the version of the app, the version of Android, and the maker and model of the device. **No texts from error
  messages, no Mails, no addresses, no login details.**
- You can also send feedback or a bug report from the lists of Chats and Mails or from Settings ("Send feedback"), or
  report a Bubble from its menu (a Mail shown in a Chat, "Report display issue"). Like a crash report, such a report
  names the version of the app, the version of Android, and the maker and model of the device. WhyMail attaches the
  local **diagnostics log** to the draft when it is available. The log lists events (time to the minute, kind, count or
  error class; from Android 11 also when and why a process of the app ended earlier and how important it was to Android
  then, as Android's codes without its texts; for changes the mail server refused several times, their kind, such as
  "read" or "deleted", and the server's short code without its text; for a Mail the server refused for good, the kind
  of error and the server's reply code, without its text and without any address) and stays on your device after
  sending. It is at most 64 KB; when it is full, the oldest entries drop out. You can remove the attachment before you
  send. Crash reports never include this log.
- A report about a Bubble adds technical facts such as the parser version, whether it found a quote or signature, and
  the sizes of the text parts. WhyMail attaches the **structure of the Mail** by default: a text file with these facts
  and the shape of the Mail and its Bubble. In it, every letter is replaced by "a" or "A" (capitals stay visible), every
  digit by "9" and other characters such as emoji by "*". Only a fixed list of common words by which the app recognizes
  quotes, closings, signatures and the head and footer of newsletters (such as "wrote", "From", "regards" or
  "unsubscribe") and technical names of the formatting stay readable. Plain punctuation, spaces and the length of words
  and lines stay, so one can see where a link or an address stands, but not what it says. If the Mail is a reply, one
  letter per line says whether the line is new or also in the Mail that was answered; that Mail itself is not included.
  The subject, sender and headers stay out; only a few yes/no facts about them are in it: whether the Mail answers
  another one, whether its subject starts like a reply or a forward, whether it has a header to unsubscribe from a
  newsletter, and whether its sender is a no-reply address (such as noreply@). You can tap the attachment to preview
  it and remove it before sending.
- WhyMail does not detect screenshots. You can choose images for feedback or a bug report with the system photo picker.
  A screenshot can show Mails. The picker gives WhyMail access only to the images you choose, with no storage
  permission. WhyMail sends an image as it is, with its file name and the details stored in the file (for photos, for
  example, the time and place they were taken).
- You see everything that will be sent. You can write a message, remove attachments, or discard the whole report.
  The technical part is read-only. Nothing in a report leaves the device until you send it.
- The report goes as a normal Mail **from your Account** to `whymail.app@gmail.com`. The team sees your sender address
  in the header of the Mail. The mailbox is at Google (Gmail). The team deletes reports once the error is fixed, after
  12 months at the latest. As with every Mail you send, a copy is in your "Sent" folder, at your email provider and in
  the app; you delete that one yourself.

## 6. Permissions

- **Internet and network state:** to fetch and send Mails and to know whether you are online.
- **Foreground service ("special use") and notifications:** WhyMail keeps a connection to your Inbox open so that new
  Mail arrives at once. Android shows a permanent notification for it. There is no push server of ours. In the
  settings you can turn off "Instant Mail"; the app then checks every 15 minutes. What a notification shows of a
  Mail on the lock screen follows your device's setting for sensitive content.
- **Foreground service ("data sync"):** only when you tap "Download in the background" while older Mails download.
  WhyMail then goes on downloading when the app is closed, and shows the progress in a notification where you can
  stop it.
- **Start after a restart and keeping the device awake:** so that Instant Mail and the check for new Mail go on after
  a restart or an update of the app, and the device does not fall asleep during a sync.

The app asks for no permission for contacts, files, photos, camera, microphone or location.

## 7. Google Play

You get the app through Google Play. Google processes data under its own terms (for example for the download and for
statistics about installs). We have no influence on that. If you have allowed the sharing of usage and diagnostics
data in Android, Google can show us reports about crashes and hangs (ANR) in the Play Console, with a stack trace,
the app version, the Android version and the device model. These are reports of Google, not of WhyMail: we do not
filter them and have no influence on what Google writes into them. They are not the reports that you send yourself
through WhyMail (section 5).

## 8. Legal bases

- The processing that is needed to read and send your Mails (the connection to your provider, the search for the server
  settings) is done to provide the app as you use it (Art. 6(1)(b) GDPR).
- Reports to the team rest on your consent, which you give by sending and can withdraw for the future
  (Art. 6(1)(a) GDPR).
- The app loads images from the internet only with your consent, which you give for each sender and can take back
  for the future in the Contact of the sender (Art. 6(1)(a) GDPR).
- When the app looks for the server settings or loads images, your IP address can reach servers outside the EU
  (Mozilla, Google Public DNS for the MX lookup, the servers of the images). We have no influence on how they process
  it.

## 9. Your rights

You have the right of access (Art. 15 GDPR), rectification (Art. 16), erasure (Art. 17), restriction of processing
(Art. 18), data portability (Art. 20) and objection (Art. 21), and you can withdraw a consent at any time. Since the
Mails are only on your device and with your email provider, you can see and delete them there yourself. For data that we
received (reports) write to whymail.app@gmail.com. You can also complain to a data protection supervisory authority, for
example [SUPERVISORY AUTHORITY].

## 10. Changes

If the app changes so that it sends or stores other data, we change this policy and the date above.
