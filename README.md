# Rechenjogging

Kopfrechen-Päckchen für die Klasse. Die Kinder rechnen auf dem Tablet oder Handy, die Lehrkraft sieht auf einem anderen Gerät sofort, wer was wie gerechnet hat.

Die App besteht aus einer einzigen Webseite (`index.html`) und läuft **nur über GitHub Pages**. Die Daten liegen in einem kostenlosen Supabase-Projekt in Frankfurt. (Die App hieß früher „Rechenrunde“. Das Supabase-Projekt und dein GitHub-Repository dürfen weiter so heißen, das ändert nichts. Wichtig: Benennst du das Repository um, ändert sich die Adresse und damit der QR-Code.)

## So sieht die App aus

Das Aussehen ist an die **Mathestraße** angelehnt: helle Farben, runde Formen, die Mathehäuser mit ihren Nummern im Hintergrund, kein Gittermuster. Die App ist immer hell, es gibt keinen Dunkelmodus.

- **Sonnenblumenfeld bei der Namenswahl:** Hinter der Namensliste liegt ein Feld mit Sonnenblumen, im Hintergrund die Mathestraße mit ihren Häusern. **Jeder Versuch aller Kinder dieses Päckchens ist eine Sonnenblume.** Je mehr Versuche, desto voller das Feld. Je mehr davon richtig sind, desto weiter blühen die Blumen (von der Knospe bis zur vollen Blüte). Neue Blumen wachsen sichtbar nach, sobald ein Kind einen Versuch beendet hat. Das Feld kommt nur aus den Anzahlen richtig und gesamt, es werden keine Namen geladen. Ein neues Päckchen (neuer QR-Code) beginnt mit einem leeren Feld.
- **Jogger als Fortschrittsanzeige:** Während des Rechnens läuft im Hintergrund ein Jogger die Straße entlang auf ein Zielfähnchen zu. Mit jeder beantworteten Aufgabe läuft er ein Stück weiter, nach der letzten steht er im Ziel. Auf sehr kleinen Bildschirmen, auf denen die Aufgabenkarte die Straße verdeckt, läuft er stattdessen über dem Fortschrittsbalken. Bei „Bewegung reduzieren“ in den Systemeinstellungen bewegt er sich nicht, springt aber an die richtige Stelle.
- **Stoppuhr als Zeitanzeige:** Die Zeit steht groß neben einer Stoppuhr, deren Zeiger mitläuft. Hat das Päckchen eine Zeitgrenze, ist ein Umlauf des Zeigers die ganze Zeit und der verstrichene Teil färbt sich. Ohne Zeitgrenze dreht der Zeiger eine Runde pro Minute.
- **Stoppuhr zum Starten:** Im Fenster „Bist du das?“ tippen die Kinder auf die große Stoppuhr. Das bestätigt den Namen und startet sofort die Aufgaben. Gibt es etwas zu entscheiden (ein unterbrochener Versuch zum Weiterrechnen, das Tageslimit ist erreicht oder der Verlauf ließ sich nicht laden), öffnet sich stattdessen wie gewohnt die Startseite mit den Hinweisen. „Erst mein Beet ansehen“ führt immer dorthin.

## Was die App kann

- **Päckchen anlegen:** Rechenart (Addition, Subtraktion, Multiplikation, Division, Mischung), Anzahl der Aufgaben und eine automatische Zeitgrenze in Minuten. Die Aufgaben legst du auf eine von zwei Arten fest:
  - **Nach Zahlenraum:** bis 10, 20, 100, 1000, 10 000, 100 000 oder 1 000 000.
  - **Genau einstellen:** Für jede Zahl der Aufgabe (z. B. 1. und 2. Summand) wählst du, wie viele Stellen sie hat (nur Einer, bis Zehner, bis Hunderter … bis Hunderttausender) und welche Ziffern an jeder Stelle vorkommen dürfen. Beispiele: Zehnerzahlen wie 20 + 70 = „bis Zehner“, Einer „immer 0“. Hunderter plus Einer = erste Zahl „bis Hunderter“ mit Zehnern und Einern „immer 0“, zweite Zahl „nur Einer“. Zusätzlich wählst du den Zahlenraum (oder „ohne Begrenzung“): Alle Zahlen der Aufgabe und das Ergebnis bleiben darunter, und es gibt nur Stellen, die in den Zahlenraum passen. Unter der Einstellung siehst du sofort Beispielaufgaben. In der Mischung kannst du die Rechenarten einzeln ein- und ausschalten und für jede eigene Regeln setzen.
- **Versuche pro Tag:** Beim Anlegen oder später an jedem Päckchen stellst du ein, wie oft ein Kind es pro Tag rechnen darf (1, 2, 3, 4, 5, 10 Versuche oder unbegrenzt). Die Kinder sehen, wie viele Versuche heute noch übrig sind. Ist das Limit erreicht, gibt es keinen Start-Knopf mehr, sondern den Hinweis „Morgen geht es weiter“.
  - **Ändern löscht nichts.** Das Limit lässt sich jederzeit erhöhen, senken oder entfernen. Bereits gemachte Versuche bleiben immer gespeichert und zählen für heute mit. Beispiel: Ein Kind hat heute schon 2 Versuche gemacht. Stellst du auf 3, hat es noch einen übrig. Stellst du auf 1, darf es heute nicht mehr, seine 2 Versuche bleiben aber erhalten.
  - **Zählweise:** Pro Kind und Päckchen. Ein Versuch zählt ab der ersten beantworteten Aufgabe (ein sofort abgebrochener Versuch ohne Antwort verbraucht nichts). Ein Versuch, der gerade läuft, wird immer zu Ende gerechnet. Ein neuer Tag beginnt um Mitternacht deutscher Zeit. Die Datenbank prüft das Limit beim Speichern. Es hilft also nicht, die Seite neu zu laden oder ein anderes Gerät zu nehmen.
- **Antwort in der Aufgabenzeile:** Die Kinder tragen das Ergebnis direkt hinter dem Gleichheitszeichen ein, in Rechenkästchen. Nur bei sehr langen Aufgaben bricht die Zeile um.
- **QR-Code pro Päckchen:** Die Kinder scannen den Code und rechnen genau dieses Päckchen. In der nächsten Woche legst du ein neues Päckchen mit neuem QR-Code an.
- **Üben über mehrere Tage:** Dieselben Aufgaben können beliebig oft gerechnet werden. Die Kinder bekommen einen Hinweis bei einem neuen Bestwert.
- **Das Beet:** Jeder Versuch ist eine Sonnenblume. Je größer der Anteil richtiger Antworten, desto weiter ist sie gewachsen: Keimling (unter 20 %), Spross (ab 20 %), Pflänzchen (ab 40 %), Knospe (ab 60 %), halb aufgeblüht (ab 80 %) und volle Blüte (alles richtig). Nach einem Versuch wächst die neue Pflanze vor den Augen des Kindes bis zu ihrer Stufe. Alle früheren Versuche stehen als Pflanzen daneben, nach Tagen geordnet („Heute“, „Gestern“, dann mit Wochentag). Der beste Versuch (die meisten richtig, bei Gleichstand der schnellste) hebt sich ab: Die Pflanze bekommt eine goldene Plakette mit Band, einen goldenen Rahmen und die Beschriftung „Bestwert“. Schafft ein Kind einen neuen Bestwert, erscheint die Plakette an der neuen Pflanze, sobald sie fertig gewachsen ist. Die Plakette gibt es erst ab dem zweiten Versuch und nur, wenn mindestens eine Aufgabe richtig war. Auch auf dem Startbildschirm sehen die Kinder ihr Beet.
  - **Nichts vertrocknet und nichts geht verloren.** Ein schwacher Versuch ergibt einen kleinen Keimling neben den größeren Pflanzen der früheren Versuche, er löscht nichts und lässt keine Pflanze eingehen. So bleibt der Fortschritt über die Wochen sichtbar, und das Beet motiviert auch Kinder, denen das Rechnen schwerfällt.
  - **Alte Versuche sind automatisch dabei.** Das Beet wird bei jedem Öffnen aus den gespeicherten Versuchen berechnet. Dafür ist keine Änderung an der Datenbank nötig.
  - Wer in den Systemeinstellungen „Bewegung reduzieren“ eingeschaltet hat, sieht die Pflanze sofort fertig, ohne Wachstum. Screenreader bekommen zu jeder Pflanze einen Text („Versuch 3: 8 von 10 richtig. Sonnenblume: Knospe“).
- **„Bist du das?“ vor jedem Start:** Tippt ein Kind seinen Namen an, kommt zuerst die Rückfrage mit großem Namen: „Ja, das bin ich“ (die große Stoppuhr, siehe oben), „Erst mein Beet ansehen“ oder „Nein, zurück“. Das fängt Vertipper ab (zum Beispiel zwei Kinder mit ähnlichem Namen) und lässt Kinder kurz innehalten, bevor sie unter dem Namen eines anderen rechnen. Es gibt bewusst kein Passwort und keine PIN. Erst nach der Bestätigung wird das Beet des Kindes geladen, andere Kinder sehen also nichts davon, wenn sie nur kurz antippen.
- **Schutz beim Rechnen:** Mitten im Versuch fragt „Spieler wechseln“ nach („Aufhören? Dein Versuch ist schon gespeichert und zählt für heute“), sobald mindestens eine Aufgabe beantwortet ist. Davor geht es ohne Rückfrage, denn dann zählt nichts. Auch ein versehentliches Neuladen oder Schließen des Tabs wird vom Browser abgefragt, und das Nach-unten-Wischen lädt die Seite nicht mehr neu.
- **Unterbrochenen Versuch weiterrechnen:** Wer einen Versuch abgebrochen hat (Tab geschlossen, Akku leer, Gerät gewechselt), sieht beim nächsten Öffnen „Du hast schon angefangen. 3 von 8 Aufgaben hast du schon gerechnet“ und kann mit „Weiterrechnen“ an der Stelle fortfahren. Ein weitergerechneter Versuch zählt nur einmal für das Tageslimit und wird auch dann nicht abgelehnt, wenn das Limit inzwischen erreicht ist. Er wird nur angeboten, solange er nicht beendet ist, höchstens 30 Minuten zurückliegt und die Zeitgrenze noch nicht abgelaufen ist (die Zeit läuft in der Pause weiter). Läuft der Versuch gerade auf einem anderen Gerät (in den letzten 10 Sekunden gespeichert), wird er nicht angeboten.
- **Versuch zurückgeben (für dich):** In der Liste „Versuche“ hat jeder Versuch den Knopf „Versuch zurückgeben“, zum Beispiel wenn ein Kind unter falschem Namen gerechnet oder nur durchgeklickt hat. Der Versuch zählt dann nicht mehr für das Tageslimit, nicht im Beet und Verlauf des Kindes und nicht in deiner Auswertung. Er wird **nicht gelöscht**, ist gestrichelt als „zurückgegeben“ markiert und lässt sich mit „Rückgabe zurücknehmen“ wieder in die Wertung holen. Das Kind hat dadurch heute wieder einen Versuch frei.
- **Aufgabenliste nach jedem Versuch:** Am Ende jedes Versuchs steht direkt unter Ergebnis und Zeit die Liste **aller Aufgaben mit richtig und falsch**. Bei falschen Aufgaben stehen die richtige Lösung und „Deine Antwort“ dabei, falsche sind gelb statt rot markiert, damit man mit den Kindern ins Gespräch kommt. Die Liste erscheint immer: auch bei abgelaufener Zeit (nicht geschaffte Aufgaben sind mit „?“ markiert) und auch dann, wenn man nach der letzten Aufgabe gleich „Spieler wechseln“ antippt. Später lässt sich der letzte Versuch auf der Startseite des Kindes mit „Letzten Versuch ansehen“ noch einmal aufklappen. Wurde ein Versuch abgelehnt, weil das Tageslimit auf einem anderen Gerät schon erreicht war, bleibt das gerade Gerechnete dort sichtbar („wurde nicht gezählt“).
- **Zeit wird gestoppt:** pro Aufgabe und insgesamt. Die Kinder sehen die vergangene Zeit groß, die Restzeit klein daneben. Läuft die Zeitgrenze ab, bricht die App ab und speichert, was bis dahin gerechnet wurde.
- **Live-Ansicht für dich:** Jede Antwort erscheint sofort auf deinem Gerät, mit Zeit, Fehlern und Auswertung nach Kind und Päckchen.
- **Aufgeräumte Lehrer-Ansicht in drei Reitern:** Oben stehen die Reiter **Auswertung**, **Päckchen** und **Kinder**. Die Leiste bleibt beim Scrollen sichtbar und merkt sich den zuletzt gewählten Reiter (auch nach dem Neuladen). Ohne Päckchen öffnet sich automatisch „Päckchen“.
  - **Auswertung:** Oben die Auswahl (Päckchen, Kind, Zeitraum), darunter die vier wichtigsten Zahlen, dann die Klassenübersicht mit allen Kindern. Alles Weitere liegt in zwei Unterreitern: „Knifflige Aufgaben“ (mit Rechenarten und Einmaleins-Karte) und „Einzelne Versuche“ (mit der Anzahl am Reiter). Auf dem Handy wird die Klassenübersicht zur Kartenliste, sodass nichts seitlich weggescrollt werden muss. **Wählst du ein Kind** (oben im Feld „Kind“ oder durch Antippen in der Klassenübersicht), siehst du nur noch dieses Kind: Kopfzeile mit Name und Kurzstand (Anzahl, letzter Versuch, beste Quote), die vier Zahlen, den Verlauf als Diagramm und die Versuche. Die Klassenübersicht und andere Namen sind dann ausgeblendet. „Alle Kinder anzeigen“ führt zurück.
  - **Päckchen:** Das neueste steht oben. Jede Karte zeigt nur das Wichtige: Titel, Einstellung, Stand, „Versuche pro Tag“ und die Knöpfe „QR-Code zeigen“ und „Auswerten“ (springt in die Auswertung). „Beenden“ und „Löschen“ stecken hinter „Mehr“. Beim Anlegen eines neuen Päckchens verschwindet die Liste, bis du speicherst oder abbrichst.
  - **Kinder:** Kinder hinzufügen und löschen. Die Zahl am Reiter zeigt, wie viele es sind.
  - Die Reiter lassen sich auch mit der Tastatur bedienen (Pfeiltasten, Pos1, Ende).

## Einmalig einrichten

Die Datenbank ist schon angelegt und abgesichert (Supabase-Projekt `rechenrunde`, Region Frankfurt). Es fehlen nur diese Schritte:

### 1. Dein Lehrer-Konto anlegen

1. Supabase-Dashboard öffnen → Projekt **rechenrunde**.
2. **Authentication → Users → Add user → Create new user.**
3. E-Mail und ein langes Passwort eintragen und **„Auto Confirm User“ anhaken**.

Das erste bestätigte Konto wird automatisch zum Lehrer-Konto. Alle späteren Konten bekommen keinen Zugriff auf Kinder und Ergebnisse.

### 2. Neue Registrierungen abschalten

**Authentication → Sign In / Providers →** die Option **„Allow new users to sign up“** ausschalten. Dann kann sich niemand sonst ein Konto anlegen.

### 3. Auf GitHub hochladen

1. Auf github.com ein neues Repository anlegen, z. B. `rechenrunde`.
2. **Add file → Upload files** und den **gesamten Inhalt dieses Ordners** hineinziehen, also `index.html`, `config.js`, `manifest.webmanifest`, `README.md` sowie die Ordner `vendor/`, `fonts/`, `icons/` und `supabase/`. Wichtig: Die Ordner müssen mit hoch, sonst fehlen Schrift, QR-Code, App-Symbol und Datenbank-Anbindung.
3. **Commit changes** klicken.

### 4. GitHub Pages einschalten

**Settings → Pages → Source: „Deploy from a branch“ → Branch `main`, Ordner `/ (root)` → Save.**

Nach ein bis zwei Minuten steht oben die Adresse deiner App, etwa `https://DEINNAME.github.io/rechenrunde/`. Öffne sie, tippe auf **Lehrer-Ansicht**, melde dich an und lege dein erstes Päckchen an.

Der QR-Code wird aus der Adresse gebaut, unter der du die App gerade geöffnet hast. Öffne die Lehrer-Ansicht deshalb immer über die GitHub-Pages-Adresse und nicht aus einer lokalen Datei.

## Was die Kinder brauchen

Nichts außer dem QR-Code. Kein Konto, kein Passwort. Du trägst die Vornamen unter **Kinder verwalten** ein, die Kinder tippen auf ihren Namen und rechnen.

Kinder können sich nicht selbst anlegen. So entstehen keine doppelten oder falsch geschriebenen Namen.

## Datenschutz

- Nur Vornamen oder Kürzel verwenden, keine Nachnamen.
- Die Daten liegen bei Supabase in Frankfurt (EU). Frag bei Bedarf kurz bei der Schulleitung nach, ob der Einsatz freigegeben ist. Je nach Bundesland braucht es dafür eine Freigabe oder einen Auftragsverarbeitungsvertrag mit Supabase.
- Die App lädt keine Schriften und keine Skripte von fremden Servern. Alles liegt im Repository.
- Über **Kind und alle Versuche löschen** entfernst du ein Kind samt Ergebnissen endgültig.

## Wie die Absicherung funktioniert

Der Schlüssel in `config.js` (`sb_publishable_…`) ist **öffentlich gedacht**. Er steht in jeder Webseite, die Supabase benutzt. Geschützt sind die Daten durch Zugriffsregeln in der Datenbank (`supabase/schema.sql`):

| Wer | Darf |
|---|---|
| Kinder (nicht angemeldet) | Namen und Päckchen lesen, einen eigenen Versuch speichern, den eigenen Verlauf abrufen, einen unterbrochenen Versuch weiterrechnen, für das Sonnenblumenfeld die Zahlen „richtig von gesamt“ je Versuch des Päckchens (ohne Namen). Mehr nicht. |
| Du (angemeldet) | Alles lesen, anlegen, ändern und löschen. |
| Alle anderen | Nichts. |

Ergebnisse anderer Kinder können Kinder **nicht** auslesen. Der Supabase-Sicherheitscheck zeigt Hinweise zu `save_session`, `kid_history`, `kid_today`, `kid_resume` und `class_field`. Das ist gewollt, denn genau diese Funktionen dürfen die Kinder aufrufen. Sie geben nur Daten zu dem einen Kind zurück, dessen Kennung mitgeschickt wird, und nur das eigene Ergebnis dieses Kindes.

Das **Passwort** und der **secret key** gehören nie in eine Datei im Repository.

## Gut zu wissen

- **Kostenloses Supabase pausiert nach 7 Tagen ohne Aktivität**, zum Beispiel in den Ferien. Die Daten bleiben erhalten. Im Dashboard auf **Resume project** klicken (bis 90 Tage nach der Pause möglich), dann läuft alles wieder. Vor einem Einsatz nach den Ferien einmal die App öffnen.
- **Passwort vergessen:** Im Supabase-Dashboard unter Authentication → Users beim Konto ein neues Passwort setzen.
- **Sicherung:** Für eine Sicherung aller Daten im Dashboard unter Table Editor die Tabellen als CSV exportieren.
- **Neues Supabase-Projekt?** `supabase/schema.sql` im SQL Editor ausführen (das Skript lässt sich gefahrlos wiederholen), danach Project URL und Publishable key in `config.js` ersetzen.
- **Altes Datenbank-Skript eingespielt?** Dann einmal die aktuelle `supabase/schema.sql` ausführen. Sie ergänzt die Spalte `spec` (für „Genau einstellen“) sowie `max_per_day` und die Funktion `kid_today` (für „Versuche pro Tag“). Für „Versuch zurückgeben“ und „Weiterrechnen“ kommen die Spalte `refunded` und die Funktion `kid_resume` dazu. Für das Sonnenblumenfeld kommt die Funktion `class_field` dazu. In deinem Projekt „rechenrunde“ ist alles schon angelegt. Ohne diese Ergänzungen funktionieren Limit, Zurückgeben, Weiterrechnen und das Sonnenblumenfeld nicht (das Feld bleibt dann einfach leer, alles andere läuft).

## Dateien

| Datei | Zweck |
|---|---|
| `index.html` | die ganze App |
| `config.js` | Adresse und öffentlicher Schlüssel deines Supabase-Projekts |
| `supabase/schema.sql` | Tabellen, Zugriffsregeln, Funktionen |
| `vendor/supabase.js` | supabase-js 2.119.2 (MIT) |
| `vendor/qrcode.js` | qrcode-generator (MIT) |
| `icons/` und `manifest.webmanifest` | App-Symbol (eine Stoppuhr auf Blau) für Browser-Tab, Startbildschirm von iPhone/iPad und Android. Browser und Handys merken sich das alte Symbol oft ein paar Tage: Ein bereits angelegtes Symbol auf dem Startbildschirm am besten entfernen und neu hinzufügen |
| `fonts/` | Baloo 2 (Überschriften), Andika (Text, alle Ziffern und die Aufgaben). Beide unter SIL Open Font License, Texte in `fonts/LIZENZEN.txt` |
