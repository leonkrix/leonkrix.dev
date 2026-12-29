# Datenschutzerklärung WhyMail

Stand: 29. Dezember 2026

## 1. Wer verantwortlich ist

Verantwortlich für diese App ist:

[NAME DES HERAUSGEBERS]
[ANSCHRIFT]
Telefon: [TELEFON]
E-Mail: whymail.app@gmail.com

Das ist auch die Adresse für alle Fragen zum Datenschutz.

## 2. Das Wichtigste in Kürze

- WhyMail ist ein E-Mail-Programm. Es hat **keinen eigenen Server**. Die App verbindet sich direkt mit dem Server deines
  Mailanbieters (IMAP und SMTP, bei persönlichen Microsoft-Konten zum Senden über HTTPS). Dein Passwort erhalten wir
  nie. Mails erhalten wir nur, wenn du uns selbst eine schickst, etwa einen Bericht; wir sehen dann wie jeder Empfänger
  deinen Absendernamen und deine E-Mail-Adresse.
- Alles, was die App von deinen Mails speichert, liegt **auf deinem Gerät**.
- **Keine Werbung, keine Nutzungsanalyse, kein Tracking, keine Weitergabe oder Verkauf von Daten.**
- Berichte über Abstürze und Fehler sowie Feedback schickst nur du. Vorher siehst du den Text und welche Dateien
  angehängt sind.
- Bilder aus dem Internet lädt die App in einer Mail nur für Absender, bei denen du es erlaubt hast, und in einer Mail
  von deiner eigenen Adresse nur für diese Mail.
- Die App ist für Personen ab 18 Jahren gedacht.

## 3. Was auf deinem Gerät gespeichert wird

- Deine Zugangsdaten zum Mailkonto: Adresse, Benutzername und die Server deines Anbieters. Das Passwort ist mit einem
  Schlüssel aus dem Android Keystore verschlüsselt und verlässt das Gerät nur auf dem Weg zu deinem Mailanbieter.
- Bei einem **persönlichen Microsoft-Konto** (outlook.com, hotmail.com, live.com und ähnliche) speichert die App kein
  Passwort, sondern das **Aktualisierungstoken (Refresh-Token)**, das Microsoft nach deiner Anmeldung ausgibt, und die
  Kennung deines Microsoft-Kontos. Beide sind mit einem Schlüssel aus dem Android Keystore verschlüsselt; das Token
  verlässt das Gerät nur auf dem Weg zu Microsoft. Damit holt die App bei Microsoft kurzlebige Zugriffsschlüssel, die
  sie nur im Arbeitsspeicher hält, bis sie ablaufen oder die App beendet wird, nie im Speicher des Geräts.
- Deinen **Absendernamen**. Du gibst ihn beim Einrichten an und kannst ihn in den Einstellungen ändern. Bei einem
  persönlichen Microsoft-Konto übernimmt die App stattdessen den Namen deines Microsoft-Kontos, auch bei einer erneuten
  Anmeldung; ändern kannst du ihn nur dort. Deine Eingabe gilt nur, wenn Microsoft keinen nutzbaren Namen liefert.
- Deine Mails (Kopfzeilen, Texte, Anhänge), die Chats und Kontakte, die die App daraus bildet, Entwürfe, noch nicht
  gesendete Mails und Änderungen, ein Suchindex und deine Einstellungen, auch die je Chat und Kontakt (zum Beispiel
  stumm, angeheftet, abbestellt, Bilder erlaubt). Die Mails schützt die Verschlüsselung deines Geräts.
- WhyMail lädt nach und nach **die Mails deines Kontos** von deinem Mailanbieter auf das Gerät: zuerst die der letzten
  30 Tage, danach die älteren (aus dem Spam-Ordner nur die der letzten 30 Tage). Ältere Mails lädt die App im
  Hintergrund im WLAN ohne Grenze, über mobile Daten höchstens 90 Tage zurück, und nur solange mindestens 1 GB Speicher
  frei ist. Scrollst du in einem Chat nach oben, lädt sie ältere Mails dieses Chats auch ohne diese Grenzen.
- Anhänge liegen im privaten Speicher der App. Die App braucht dafür keinen Zugriff auf deine Dateien. WhyMail lädt
  Anhänge von Mails der letzten 30 Tage **automatisch im Hintergrund** von deinem Mailanbieter, ohne dass du sie
  antippst, zurzeit bis 10 MB je Datei und solange genug Speicher frei ist. In den Einstellungen wählst du unter
  „Anhänge automatisch laden“, ob das nur per WLAN geschieht (so ist es voreingestellt), auch über mobile Daten oder
  gar nicht. Unabhängig davon lädt die App Bilder, die im Text einer Mail stecken (bis 10 MB je Bild), wenn du die Mail
  öffnest, auch über mobile Daten. Alle anderen Anhänge lädt sie, wenn du sie antippst oder die Mail weiterleitest.
  „Geladene Anhänge löschen“ entfernt sie wieder vom Gerät. Dateien von Mails, die noch nicht fertig gesendet sind,
  bleiben dabei erhalten.
- **Was Android und andere Apps davon bekommen:**
  - Eine Benachrichtigung über eine neue Mail zeigt den Absender und den Anfang der Mail (bis zu 100 Zeichen), in
    Gruppenchats und bei Diensten, die für mehrere Personen senden, auch den Titel des Chats. In einem Chat mit einer
    Person oder einem Dienst steht der Betreff davor (bis zu 50 Zeichen); ohne Text zeigt sie nur den Betreff. In einem
    Gruppenchat ohne Text zeigt sie den Betreff, wie er in der Mail steht (bis zu 100 Zeichen). Eine Benachrichtigung
    über ein Problem beim Senden zeigt den Titel des Chats und den Sendestatus. Bei mehreren betroffenen Mails im selben
    Chat zeigt sie neben dem Titel deren Anzahl. Zum Sperrbildschirm siehe Abschnitt 6.
  - Für einen Chat mit neuer Mail gibt die App Android eine Verknüpfung: den Titel des Chats, Namen und Adressen der
    Absender und ein Bild mit Anfangsbuchstaben. Damit zeigt Android die Benachrichtigung als Unterhaltung und, wenn
    du es erlaubst, als schwebendes Chat-Fenster.
  - Öffnest du einen Anhang, bekommt die App, die ihn anzeigt, Zugriff auf genau diese Datei. „Speichern unter“ legt
    eine Kopie an dem Ort ab, den du wählst; sie gehört dann nicht mehr zu WhyMail.
  - Hängst du eine Datei an oder teilst du aus einer anderen App Text oder Dateien mit WhyMail, behält WhyMail eine
    Kopie im privaten Speicher, bis du die Datei oder den Entwurf entfernst. Sendest du die Mail, bleibt die Kopie der
    Datei als geladener Anhang dieser Mail auf dem Gerät. Dein Mailanbieter und die Empfänger bekommen Fotos, Videos,
    Audiodateien und andere Dateien mit ihrem Dateinamen und den darin gespeicherten Angaben.
  - Kopierst du Text aus einer Mail, liegt er in der Zwischenablage von Android.
- **Nichts davon kommt in ein Cloud-Backup oder auf ein neues Gerät.** Auf einem neuen Gerät legst du das Konto neu an,
  die Mails kommen vom Server.
- **Löschen:** „Abmelden“ in den Einstellungen löscht alles von diesem Konto auf dem Gerät: Mails, Chats, Kontakte,
  Anhänge, Entwürfe, das Passwort (bei Microsoft-Konten das Refresh-Token und die Kontokennung) und die
  zwischengespeicherten Bilder der Mail-Ansicht. Es bleiben Dateien, die du mit „Speichern unter“ abgelegt hast, sowie
  Absturzberichte, das Diagnoseprotokoll (Abschnitt 5) und Einstellungen der App, die zu keinem Konto gehören (zum
  Beispiel das Design). Beim Deinstallieren der App löscht Android alle Daten der App. Die Mails auf dem Server deines
  Anbieters bleiben unberührt.

## 4. Was die App über das Netz sendet

| Wohin | Wozu | Was dabei übertragen wird |
| --- | --- | --- |
| Server deines Mailanbieters (IMAP, SMTP) | Mails und Anhänge holen, Mails senden und eine Kopie in „Gesendet“ ablegen, deine Änderungen übernehmen (gelesen, markiert, verschoben, gelöscht), neue Mails sofort melden | deine Zugangsdaten (der Benutzername kann von deiner Adresse abweichen), deine Mails. Jede Mail, die du sendest, enthält deinen Absendernamen und deine Adresse. Bei bekannten Empfängeradressen kann die App die gespeicherten Kontaktnamen hinzufügen. Immer verschlüsselt (TLS, mit Prüfung des Zertifikats) |
| Server unter der Domain deiner Adresse (`autoconfig.` mit deiner Domain und die Domain selbst) und die Konfigurationsdatenbank von Mozilla (`autoconfig.thunderbird.net`), über HTTPS | die Servereinstellungen zu deiner Adresse finden, wenn du ein Konto anlegst | die **Domain** deiner Adresse (der Teil nach dem @) und die IP-Adresse deines Geräts |
| Google Public DNS (`dns.google`) über HTTPS | wenn dort nichts gefunden wurde: den Mailserver der Domain nachschlagen (MX) | die Domain und die IP-Adresse deines Geräts |
| Server unter dem Namen der gefundenen Mailserver (höchstens drei, auch unter ihren übergeordneten Domains) und noch einmal die Datenbank von Mozilla, über HTTPS | dort nach den Servereinstellungen fragen | den Namen des Mailservers oder seiner Domain und die IP-Adresse deines Geräts |
| Server, auf denen Bilder einer Mail liegen (der Absender der Mail bestimmt sie), und Server, an die sie die Anfrage weiterleiten, über HTTPS | Bilder in einer Mail anzeigen, **nur für Absender, bei denen du es erlaubt hast, und in einer Mail von deiner eigenen Adresse nur, solange du sie nach „Für diese Mail laden“ geöffnet hast** | die Adresse des Bildes, die IP-Adresse deines Geräts und was die Browser-Komponente von Android bei jeder Anfrage mitsendet: ihre Kennung (sie nennt die Android-Version und kann das Gerätemodell nennen), die Sprachen deines Geräts und je nach Version den Namen der App; keine Cookies |
| der DNS-Server deines Netzwerks | vor jeder Verbindung die Adresse des Servers nachschlagen, wie bei jeder App | den Namen des Servers (zum Beispiel `autoconfig.` mit deiner Domain) und die IP-Adresse deines Geräts; unverschlüsselt, außer Android verschlüsselt DNS („Privates DNS“). Der Name des Servers steht außerdem unverschlüsselt im Aufbau der TLS-Verbindung |

**Anmeldung bei Microsoft.** Bei einem persönlichen Microsoft-Konto meldest du dich auf der Seite von Microsoft an, in
deinem Browser. **WhyMail sieht dein Microsoft-Passwort nie.** Die App öffnet dazu `login.microsoftonline.com` mit
deiner Adresse als Vorschlag für das Anmeldefeld; nach deiner Zustimmung gibt Microsoft der App einen Code zurück, den
sie über HTTPS an Microsoft zurückschickt und gegen die Tokens tauscht. Danach holt die App deine Mails bei
`outlook.office365.com` und meldet sich dort mit dem Zugriffsschlüssel an. Microsoft sieht dabei die IP-Adresse deines
Geräts und, dass WhyMail Zugriff auf dein Konto hat. Ob und wie lange Microsoft Daten dazu speichert, regelt dessen
Datenschutzerklärung. Mails, die du von einem solchen Konto sendest, schickt die App über HTTPS an Microsoft Graph
(`graph.microsoft.com`) statt an einen SMTP-Server; Microsoft verschickt sie und legt die Kopie unter „Gesendet“ ab.
Den Zugriff nimmst du jederzeit auf `https://account.live.com/consent/Manage` zurück; die App meldet dann, dass du
dich neu anmelden musst.

Nie übertragen werden bei der Suche nach den Servereinstellungen der Teil deiner Adresse vor dem @, die ganze Adresse
und das Passwort. Für erkannte persönliche Microsoft-Adressen sowie für gmail.com und googlemail.com kennt die App die
Einstellungen und fragt dafür keine Konfigurationsserver ab. Leitet ein Konfigurationsserver weiter, folgt die App
höchstens drei Weiterleitungen, nur über HTTPS; auch jeder Server, an den weitergeleitet wird, sieht dann die IP-Adresse
deines Geräts.

**Mails mit Formatierung und Bilder.** WhyMail zeigt eine solche Mail in einer geschützten Ansicht: Programmcode aus der
Mail läuft nicht (kein JavaScript), eingebettete Seiten und Eingabefelder sind entfernt, Cookies sind aus, und außer
Bildern lädt die Ansicht nichts aus dem Internet. Bilder, die in der Mail selbst stecken, zeigt die App direkt. **Bilder
aus dem Internet sind blockiert**, bis du im Hinweis über der Mail „Für diesen Absender immer laden“ antippst oder im
Kontakt des Absenders „Bilder aus dem Internet laden“ einschaltest. Danach lädt die App die Bilder in Mails mit der
Adresse dieses Absenders, auch in späteren, über HTTPS von den Servern, die die Mail nennt; in Mails im Spam bleiben sie
auch dann blockiert. Bei einer Mail von deiner eigenen Adresse bietet der Hinweis stattdessen „Für diese Mail laden“:
Dann lädt die App die Bilder nur in dieser Mail und nur, solange du sie geöffnet hast; im Spam fehlt der Knopf. Dein
eigener Kontakt hat keinen Schalter für Bilder. Die Server sehen beim Laden deine IP-Adresse und können erkennen, dass
und wann du die Mail geöffnet hast; die Adresse eines Bildes kann dafür eine Kennung enthalten, die der Absender für
dich vergeben hat. Leitet ein Bildserver die Anfrage weiter, sieht auch der nächste Server deine IP-Adresse und die
angefragte Bildadresse. Mit demselben Schalter im Kontakt nimmst du die Erlaubnis zurück. Leitest du eine Mail weiter,
können die Adressen ihrer Bilder darin bleiben, auch wenn du die Bilder blockiert hast. Lädt der Empfänger sie, kann der
ursprüngliche Absender sehen, wann die Weiterleitung geöffnet wurde. Die Ansicht speichert geladene Bilder zwischen;
„Abmelden“ löscht sie. Die Ansicht ist eine Komponente von Android (WebView): WhyMail hat ihre Nutzungsberichte an
Google und ihre Prüfung von Adressen bei Google (Safe Browsing) abgeschaltet.

**Links und Abbestellen.** Ein Link in einer Mail öffnet sich in deinem Browser oder einer anderen App, erst nach deinem
Tipp. Bei Weblinks zeigt WhyMail vorher, wohin sie führen (mit „Vor dem Öffnen von Links fragen“ abschaltbar; bei
verdächtigen Links immer). Ein Link auf eine Mail-Adresse öffnet eine neue Mail in WhyMail, einer auf eine Telefonnummer
die Telefon-App. „Newsletter abbestellen“ (oder „Abbestellen“) fragt zuerst und öffnet dann die Abmeldeseite des
Absenders in deinem Browser oder sendet eine Mail aus deinem Konto an seine Abmeldeadresse. Die App selbst stellt dabei
keine Anfrage an den Absender.

Beim Nachschlagen des Mailservers (MX) sendet die App die Anfrage über HTTPS an Google Public DNS. Nach eigenen
Angaben speichert Google die Anfrage samt IP-Adresse in temporären Protokollen, die es normalerweise innerhalb von
24 bis 48 Stunden löscht. Für Sicherheit und den Schutz vor Missbrauch kann es sie länger behalten. Daneben behält
Google eine Stichprobe ohne IP-Adresse, mit der angefragten Domain und einem Ort auf Stadt- oder Regionsebene. Das
sind Angaben von Google, auf die wir keinen Einfluss haben.

## 5. Berichte an das Team

- Stürzt die App ab, speichert sie einen Bericht auf dem Gerät. Beim nächsten Start mit einem Konto bietet sie an, ihn
  **über WhyMail zu senden**. Du siehst alle wartenden Berichte auf dem Bildschirm zum Schreiben einer Mail. Wenn du das
  Angebot oder den Entwurf schließt, bleiben die Dateien auf dem Gerät. Lehnst du ab oder sendest du, werden die Dateien
  gelöscht. Es bleiben höchstens die letzten fünf Absturzberichte gespeichert.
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
  ohne dessen Text und ohne Adresse) und bleibt nach dem Senden auf deinem Gerät. Außerdem steht darin höchstens einmal
  pro Stunde, wie viele Synchronisationen seit dem letzten solchen Eintrag liefen und wie lang dieser Zeitraum war, was
  sie ausgelöst hat, wie viele Mails und Texte sie geladen haben, wie viele Anhänge die App nicht von selbst laden
  konnte, nach Art des Grundes, und wie viele Daten dafür schon angekommen waren, und wie viele Daten und Datenpakete
  die App gesendet und empfangen hat; und einmal pro Start der App und Konto (ein zweites Mal, wenn die Zahl für den
  Posteingang erst später feststeht), wie viele Mails im Posteingang und im Ordner „Gesendet“ liegen (ab 100 gerundet,
  etwa 48.000 statt 48.123), und welche von drei technischen Funktionen der Mail-Server anbietet. Es kann auch
  festhalten, wann und wodurch „Sofort-Mail“ gestartet werden sollte (etwa durch das Öffnen der App, einen Neustart des
  Geräts oder die regelmäßige Prüfung) und wie der Start ausging, außerdem, warum die App für ein Konto nicht mehr auf
  neue Mails wartet oder warum der Dienst endet. Das steht dort in festen Wörtern, bei einem Fehler auch mit dessen
  technischem Namen. Bricht die Verbindung ab, die auf neue Mails wartet, kann das Protokoll die Art des Abbruchs nennen
  und zwei Zeiten in Sekunden: seit der letzten Antwort des Servers und seit die App das Warten beenden wollte. Es ist
  höchstens 64 KB groß. Ist es voll, fallen die ältesten Einträge weg. Du kannst den Anhang vor dem Senden entfernen.
  Absturzberichte enthalten das Protokoll nie.
- Ein Bericht zu einer Bubble enthält technische Angaben, etwa die Parser-Version, ob ein Zitat oder eine Signatur
  erkannt wurde und wie groß die Textteile sind. WhyMail hängt die **Struktur der Mail** automatisch an: eine Textdatei
  mit diesen Angaben und dem Aufbau der Mail und ihrer Bubble. Darin ist jeder Buchstabe durch „a“ oder „A“ ersetzt
  (Groß- und Kleinschreibung bleibt sichtbar), jede Ziffer durch „9“ und andere Zeichen wie Emojis durch „*“. Lesbar
  bleiben nur eine feste Liste allgemeiner Wörter, an denen die App Zitate, Grußformeln, Signaturen sowie Kopf und Fuß
  von Newslettern erkennt (zum Beispiel „schrieb“, „Von“, „Grüße“ oder „abmelden“), und technische Bezeichnungen der
  Formatierung. Einfache Satzzeichen, Leerzeichen und die Länge der Wörter und Zeilen bleiben; man erkennt also, wo ein
  Link oder eine Adresse steht, aber nicht, wie sie lautet. Ist die Mail eine Antwort, sagt ein Buchstabe pro Zeile, ob
  die Zeile neu ist oder auch in der beantworteten Mail steht; diese Mail selbst ist nicht enthalten. Betreff, Absender
  und Kopfzeilen bleiben draußen; nur einige Ja/Nein-Angaben dazu stehen darin: ob die Mail eine andere beantwortet, ob
  ihr Betreff wie bei einer Antwort oder Weiterleitung beginnt, ob sie eine Kopfzeile zum Abmelden von einem Newsletter
  hat, ob ihr Absender eine No-reply-Adresse ist (etwa noreply@) und ob die App die erste Zeile der Bubble weggelassen
  hat, weil dort nur der Name des Absenders stand. Du kannst auf den Anhang tippen, um den Anfang anzusehen, und ihn vor
  dem Senden entfernen.
- WhyMail erkennt keine Screenshots. Über die Fotoauswahl des Systems kannst du Bilder an Feedback oder einen
  Fehlerbericht anhängen. Ein Screenshot kann Mails zeigen. Die Fotoauswahl gibt der App nur die von dir gewählten
  Bilder, ohne Speicherberechtigung. WhyMail sendet ein Bild unverändert, mit seinem Dateinamen und den Angaben, die in
  der Datei stehen (bei Fotos zum Beispiel Zeit und Ort der Aufnahme).
- Du siehst vor dem Senden den ganzen Text des Berichts und welche Dateien angehängt sind. Von der Struktur der Mail
  kannst du den Anfang ansehen (bis zu 4.000 Zeichen); das Diagnoseprotokoll lässt sich vor dem Senden nicht öffnen. Du
  kannst eine Nachricht schreiben, Anhänge entfernen oder den ganzen Bericht verwerfen. Der technische Teil lässt sich
  nicht bearbeiten. Erst wenn du den Bericht sendest, verlässt er dein Gerät.
- Der Bericht geht als normale Mail **aus deinem Konto** an `whymail.app@gmail.com`. Das Team sieht im Absenderfeld der
  Mail deinen Absendernamen und deine E-Mail-Adresse. Das Postfach liegt bei Google (Gmail). Das Team löscht Berichte,
  sobald der Fehler behoben ist, spätestens nach 12 Monaten. Wie bei jeder gesendeten Mail liegt eine Kopie in deinem
  Ordner „Gesendet“, bei deinem Mailanbieter und in der App; die löschst du selbst.

## 6. Berechtigungen

- **Internet und Netzwerkstatus:** zum Abrufen und Senden von Mails und um zu wissen, ob du online bist.
- **Vordergrunddienst („besonderer Zweck“) und Benachrichtigungen:** WhyMail hält eine Verbindung zu deinem Posteingang
  offen, damit neue Mails sofort ankommen. Dafür zeigt Android eine dauerhafte Benachrichtigung. Du kannst sie in
  Android ausblenden. Es gibt keinen Push-Server von uns. In den Einstellungen kannst du „Sofort-Mail“ ausschalten; dann
  prüft die App etwa alle 15 Minuten. Was eine Benachrichtigung auf dem Sperrbildschirm von der Mail zeigt, folgt der
  Einstellung deines Geräts für vertrauliche Inhalte.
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
- Bilder aus dem Internet lädt die App nur mit deiner Einwilligung, die du je Absender gibst und in dessen Kontakt für
  die Zukunft zurücknehmen kannst. Bei einer Mail von deiner eigenen Adresse gilt sie nur, solange du diese Mail
  geöffnet hast (Art. 6 Abs. 1 lit. a DSGVO).
- Bei der Suche nach den Servereinstellungen und beim Laden von Bildern kann deine IP-Adresse an Server außerhalb der
  EU gelangen (Mozilla, beim MX-Nachschlagen Google Public DNS, die Server der Bilder). Wir haben keinen Einfluss
  darauf, wie diese sie verarbeiten.
- Deine Mails, deine E-Mail-Adresse und deine IP-Adresse gehen an deinen Mailanbieter. Je nach Anbieter, zum Beispiel
  Microsoft oder Google, können sie auch auf Servern außerhalb der EU verarbeitet werden. Darauf haben wir keinen
  Einfluss; es gilt die Datenschutzerklärung deines Anbieters.
- Berichte, die du an das Team sendest, liegen in unserem Postfach bei Google (Gmail), mit deinem Absendernamen, deiner
  Adresse und allem, was du mitschickst. Google kann sie auch auf Servern außerhalb der EU verarbeiten. Für die USA gibt
  es einen Angemessenheitsbeschluss der EU-Kommission (EU-US Data Privacy Framework); Google ist dafür zertifiziert.
  Wann wir sie löschen, steht in Abschnitt 5.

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

Last updated: 29 December 2026

## 1. Who is responsible

The person responsible for this app is:

[NAME OF THE PUBLISHER]
[ADDRESS]
Phone: [PHONE]
Email: whymail.app@gmail.com

This is also the address for all questions about privacy.

## 2. The short version

- WhyMail is an email app. It has **no server of its own**. The app connects directly to the server of your email
  provider (IMAP and SMTP, for personal Microsoft accounts HTTPS for sending). We never receive your password. We
  receive a Mail only when you send us one yourself, such as a report; like any recipient we then see your sender name
  and email address.
- Everything the app stores of your Mails is **on your device**.
- **No ads, no usage analytics, no tracking, no passing on or selling of data.**
- Only you send reports about crashes, errors or feedback. Before that, you see the text and which files are attached.
- The app loads images from the internet into a Mail only for senders you have allowed, and in a Mail from your own
  address only for that Mail.
- The app is meant for people aged 18 and over.

## 3. What is stored on your device

- Your login details for the mail account: the address, the user name and the servers of your provider. The password is
  encrypted with a key from the Android Keystore and leaves the device only on its way to your email provider.
- For a **personal Microsoft account** (outlook.com, hotmail.com, live.com and similar) the app stores no password but
  the **refresh token** that Microsoft issues after you sign in, and the identifier of your Microsoft account. Both are
  encrypted with a key from the Android Keystore; the token leaves the device only on its way to Microsoft. With it the
  app gets short-lived access tokens from Microsoft, which it keeps only in memory until they expire or the app closes,
  never in the device's storage.
- Your **sender name**. You enter it during setup and can change it in the settings. For a personal Microsoft account
  the app takes the name of your Microsoft account instead, also when you sign in again; you can change it only there.
  The name you entered counts only if Microsoft gives none the app can use.
- Your Mails (headers, texts, attachments), the Chats and Contacts that the app forms from them, drafts, Mails and
  changes that are not sent yet, a search index and your settings, also those of a Chat or Contact (for example
  muted, pinned, unsubscribed, images allowed). The encryption of your device protects the Mails.
- WhyMail downloads **the Mails of your Account** from your email provider to the device step by step: first those of
  the last 30 days, then the older ones (from the spam folder only those of the last 30 days). The app downloads older
  Mails in the background without a limit on Wi-Fi, at most 90 days back on mobile data, and only while at least 1 GB of
  storage is free. If you scroll up in a Chat, it loads older Mails of that Chat without these limits too.
- Attachments are in the private storage of the app. The app needs no access to your files for that. WhyMail downloads
  the attachments of Mails of the last 30 days **automatically in the background** from your email provider, without
  a tap of yours, at the moment up to 10 MB a file and while enough storage is free. Under "Auto-download attachments"
  in the settings you choose whether that happens on Wi-Fi only (the default), also on mobile data, or not at all.
  Regardless of that, the app loads pictures that are part of the text of a Mail (up to 10 MB each) when you open the
  Mail, also on mobile data. It loads all other attachments when you tap them or forward the Mail. "Delete downloaded
  attachments" removes them from the device again. Files of Mails that are not fully sent yet are kept.
- **What Android and other apps get of it:**
  - A notification about a new Mail shows the sender and the beginning of the Mail (up to 100 characters), in group
    Chats and for services that send for several people also the title of the Chat. In a Chat with one person or service
    the subject stands before it (up to 50 characters); without text it shows only the subject. In a group Chat without
    text it shows the subject as written in the Mail (up to 100 characters). A notification about a sending problem
    shows the title of the Chat and the sending status. For several affected Mails in the same Chat, it shows the title
    and the number of Mails. For the lock screen see section 6.
  - For a Chat with new Mail the app gives Android a shortcut: the title of the Chat, the names and addresses of the
    senders and a picture with initials. With it Android shows the notification as a conversation and, if you allow
    it, as a floating chat window.
  - When you open an attachment, the app that shows it gets access to exactly that file. "Save as" puts a copy where
    you choose; it then no longer belongs to WhyMail.
  - When you attach a file, or share text or files from another app with WhyMail, WhyMail keeps a copy in its private
    storage until you remove the file or the draft. When you send the Mail, the copy of the file stays on the device as
    a downloaded attachment of that Mail. Your email provider and the recipients get photos, videos, audio files and
    other files with their file name and the details stored in them.
  - When you copy text from a Mail, it is in Android's clipboard.
- **None of this goes into a cloud backup or to a new device.** On a new device you add the Account again and the Mails
  come from the server.
- **Deleting:** "Sign out" in the settings deletes everything of that Account from the device: Mails, Chats, Contacts,
  attachments, drafts, the password (for Microsoft accounts the refresh token and the account identifier) and the cached
  images of the Mail view. What stays: files you put somewhere with "Save as", crash reports, the diagnostics log
  (section 5) and settings of the app that belong to no Account (for example the theme). When you uninstall the app,
  Android deletes all its data. The Mails on your provider's server are not touched.

## 4. What the app sends over the network

| Where to | What for | What is sent |
| --- | --- | --- |
| The server of your email provider (IMAP, SMTP) | fetching Mails and attachments, sending Mails and keeping a copy in "Sent", carrying out your changes (read, starred, moved, deleted), telling you about new Mail at once | your login details (the user name can differ from your address), your Mails. Every Mail you send includes your sender name and address. For known recipient addresses, the app may add saved Contact names. Always encrypted (TLS, with a check of the certificate) |
| Servers under the domain of your address (`autoconfig.` with your domain, and the domain itself) and the configuration database of Mozilla (`autoconfig.thunderbird.net`), over HTTPS | finding the server settings for your address when you add an Account | the **domain** of your address (the part after the @) and the IP address of your device |
| Google Public DNS (`dns.google`) over HTTPS | if nothing was found there: looking up the mail server of the domain (MX) | the domain and the IP address of your device |
| Servers under the name of the mail servers that were found (three at most, also under their parent domains) and the database of Mozilla once more, over HTTPS | asking there for the server settings | the name of the mail server or of its domain, and the IP address of your device |
| Servers that hold the images of a Mail (the sender of the Mail chooses them), and servers they redirect the request to, over HTTPS | showing images in a Mail, **only for senders you have allowed, and in a Mail from your own address only while it is open after "Load for this mail"** | the address of the image, the IP address of your device and what Android's browser component sends with every request: its identifier (it names the Android version and can name the device model), the languages of your device and, depending on its version, the name of the app; no cookies |
| The DNS server of your network | before every connection: looking up the address of the server, as with every app | the name of the server (for example `autoconfig.` with your domain) and the IP address of your device; not encrypted unless Android encrypts DNS ("Private DNS"). The name of the server also stands unencrypted in the setup of the TLS connection |

**Signing in with Microsoft.** For a personal Microsoft account you sign in on Microsoft's page, in your browser.
**WhyMail never sees your Microsoft password.** The app opens `login.microsoftonline.com` with your address as the
suggestion for the sign-in field; after you agree, Microsoft hands the app a code, which it sends back to Microsoft
over HTTPS and exchanges for the tokens. After that the app fetches your Mails from `outlook.office365.com` and
logs in there with the access token. Microsoft sees the IP address of your device and that WhyMail has access to your
account. Whether and how long Microsoft stores data about it is set by its privacy policy. Mails you send from such
an account go over HTTPS to Microsoft Graph (`graph.microsoft.com`) instead of an SMTP server; Microsoft sends them
and keeps the copy in Sent. You can take the access back at any time at `https://account.live.com/consent/Manage`;
the app then says that you need to sign in again.

Never sent when looking for the server settings: the part of your address before the @, the whole address and the
password. For recognized personal Microsoft addresses, gmail.com and googlemail.com, the app already knows the settings
and skips the configuration servers. If a configuration server redirects, the app follows at most three redirects, over
HTTPS only; each server it is redirected to then sees the IP address of your device too.

**Formatted Mails and images.** WhyMail shows such a Mail in a protected view: program code from the Mail does not run
(no JavaScript), embedded pages and input fields are removed, cookies are off, and the view loads nothing from the
internet but images. Images that are part of the Mail itself show directly. **Images from the internet are blocked**
until you tap "Always load for this sender" in the note above the Mail or turn on "Load images from the internet" in the
Contact of the sender. From then on the app loads the images in Mails that carry the address of that sender, later ones
too, over HTTPS from the servers the Mail names; in Mails in Spam they stay blocked even then. For a Mail from your own
address the note offers "Load for this mail" instead: the app then loads the images in that Mail only, and only while
you have it open; in Spam the button is missing. Your own Contact has no switch for images. When images load, these
servers see your IP address and can tell that and when you opened the Mail; the address of an image can hold an
identifier that the sender made for you. If an image server redirects the request, the next server also sees your IP
address and the requested image address. The same switch in the Contact takes the permission back. When you forward a
Mail, the addresses of its images can stay in it, even if you have blocked the images. If the recipient loads them, the
original sender can see when the forwarded Mail was opened. The view caches loaded images; "Sign out" deletes them. The
view is a component of Android (WebView): WhyMail has turned off its usage reports to Google and its checks of addresses
with Google (Safe Browsing).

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
  "read" or "deleted", and the server's short code without its text; for a Mail the server refused for good, the kind of
  error and the server's reply code, without its text and without any address) and stays on your device after sending.
  It also holds, at most once an hour, how many syncs ran since the last such entry and how long that period was, what
  started them, how many Mails and texts they loaded, how many attachments the app could not load by itself, by the kind
  of reason, and how much data had already arrived for those, and how much data and how many data packets the app sent
  and received; and, once per start of the app and Account (a second time if the number for the Inbox is known only
  later), how many Mails are in the Inbox and Sent folders (rounded from 100 on, such as 48,000 instead of 48,123) and
  which of three technical features the mail server offers. It can also note when and why "Instant Mail" was asked to
  start (such as by opening the app, a restart of the device or the regular check) and how that went, and why the app
  stopped waiting for new Mail for an Account or why the service ended. It uses fixed words for that, and for an error
  also its technical name. If the connection that waits for new Mail breaks, the log can name the kind of break and two
  times in seconds: since the server's last answer and since the app tried to stop waiting. It is at most 64 KB. When it
  is full, the oldest entries drop out. You can remove the attachment before you send. Crash reports never include this
  log.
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
  newsletter, whether its sender is a no-reply address (such as noreply@), and whether the app left out the first line
  of the Bubble because it held only the sender's name. You can tap the attachment to preview its beginning and remove
  it before sending.
- WhyMail does not detect screenshots. You can choose images for feedback or a bug report with the system photo picker.
  A screenshot can show Mails. The picker gives WhyMail access only to the images you choose, with no storage
  permission. WhyMail sends an image as it is, with its file name and the details stored in the file (for photos, for
  example, the time and place they were taken).
- Before you send, you see the whole text of the report and which files are attached. You can view the beginning of the
  structure of the Mail (up to 4,000 characters); the diagnostics log cannot be opened before sending. You can write a
  message, remove attachments, or discard the whole report. The technical part is read-only. Nothing in a report leaves
  the device until you send it.
- The report goes as a normal Mail **from your Account** to `whymail.app@gmail.com`. The team sees your sender name and
  email address in the From field of the Mail. The mailbox is at Google (Gmail). The team deletes reports once the error
  is fixed, after 12 months at the latest. As with every Mail you send, a copy is in your "Sent" folder, at your email
  provider and in the app; you delete that one yourself.

## 6. Permissions

- **Internet and network state:** to fetch and send Mails and to know whether you are online.
- **Foreground service ("special use") and notifications:** WhyMail keeps a connection to your Inbox open so that new
  Mail arrives at once. Android shows a permanent notification for it. You can hide it in Android. There is no push
  server of ours. In the settings you can turn off "Instant Mail"; the app then checks about every 15 minutes. What a
  notification shows of a Mail on the lock screen follows your device's setting for sensitive content.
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
- The app loads images from the internet only with your consent, which you give for each sender and can take back for
  the future in the sender's Contact. For a Mail from your own address it lasts only while you have that Mail open (Art.
  6(1)(a) GDPR).
- When the app looks for the server settings or loads images, your IP address can reach servers outside the EU
  (Mozilla, Google Public DNS for the MX lookup, the servers of the images). We have no influence on how they process
  it.
- Your Mails, your email address and your IP address go to your email provider. Depending on the provider, for example
  Microsoft or Google, they can also be processed on servers outside the EU. We have no influence on that; your
  provider's privacy policy applies.
- Reports that you send to the team are in our mailbox at Google (Gmail), with your sender name, your address and
  everything you send along. Google can also process them on servers outside the EU. For the USA there is an adequacy
  decision of the EU Commission (EU-US Data Privacy Framework); Google is certified under it. Section 5 says when we
  delete them.

## 9. Your rights

You have the right of access (Art. 15 GDPR), rectification (Art. 16), erasure (Art. 17), restriction of processing
(Art. 18), data portability (Art. 20) and objection (Art. 21), and you can withdraw a consent at any time. Since the
Mails are only on your device and with your email provider, you can see and delete them there yourself. For data that we
received (reports) write to whymail.app@gmail.com. You can also complain to a data protection supervisory authority, for
example [SUPERVISORY AUTHORITY].

## 10. Changes

If the app changes so that it sends or stores other data, we change this policy and the date above.
