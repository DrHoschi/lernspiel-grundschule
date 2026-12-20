# AUD-04A-I1 – Abschlussprüfung und Repository-Abgleich

**20. Dezember 2026 · Entscheidung HOLD · I1 bleibt offen**

Die Anmelde- und Routentests bestehen. Im Arbeitsbranch fehlen jedoch der Trainingssticker, die Cache-Aktualisierung für Bilder und Schriften sowie Teile der ursprünglichen Prüfungen. Deshalb bleiben die Abnahme von I1, der Freeze und die Zusammenführung mit `main` ausgesetzt. Die Produktversion ist weiter `0.1.0-pre`.

**Für Tests nur fiktive Familien verwenden.** Auf demselben Gerät zeigt das zweite Elternkonto Lernergebnisse des ersten Kontos an. Das betrifft auch beide CSV-Exporte. Die Umstellung der Lerndaten auf Kinder-IDs gehört zu I2 und bleibt offen.

## Prüfgrundlage

| Stand | Geprüfte Kennung |
| --- | --- |
| [Arbeitsbranch zum Prüfzeitpunkt](https://github.com/DrHoschi/lernspiel-grundschule/tree/a1f4c9151a23c22ef0fe4f1e50407526ba9478f6) | `audit/chat-02-repository-backfill` · `a1f4c9151a23c22ef0fe4f1e50407526ba9478f6` |
| [Gemeinsame Basis mit main](https://github.com/DrHoschi/lernspiel-grundschule/commit/592d04d3614d7614b90735cecc9d3429f1c17035) | `592d04d3614d7614b90735cecc9d3429f1c17035` · vor der Dokumentation 23 Commits voraus, 0 zurück |
| `CODES_Lernspiel-AUD-03-FROZEN.zip` | SHA-256 `f34c361b85bc5c9fc92af6d0ac415b62b243c1de08414ae83384eea40ef0bdd0` stimmt mit dem [Freeze-Protokoll](AUD-03_COMPLETION_REGRESSION_FREEZE_GATE.md) überein |
| `CODES_Lernspiel-AUD-04A-I1-IMPLEMENTED.zip` | SHA-256 `e0ac58c412dae20b7e71cdb032faeda961b214fd9f91991b6dc53baced8778d6` beim Abgleich ermittelt |

Maßgeblich sind [Lastenheft](Lastenheft_Lernspiel.md), [Vertrag](AUD-04A_PARENT_CHILD_IDENTITY_OWNERSHIP_CONTRACT.md), [Umfang](AUD-04A_IMPLEMENTATION_SCOPE_RECONCILIATION.md), [Freigabe](AUD-04A_IMPLEMENTATION_AUTHORIZATION.md), [I1-Umsetzung](AUD-04A-I1_AUTHORITY_SESSION_CORE_IMPLEMENTATION.md) und [CHAT-02](CHAT-02_REPOSITORY_COMPLETENESS_BACKFILL.md). Für den Vergleich lagen auch die ausführlichen Originaltexte aus dem I1-Archiv vor. Das Lastenheft stimmt mit der Projektdatei überein.

## 1. Was im Arbeitsbranch angekommen ist

Der [Dateiabgleich](AUD-04A-I1_DATEIABGLEICH.csv) enthält die SHA-256-Werte aller 48 I1-Dateien und zwei zusätzliche Auditdokumente aus dem Branch. Alle 23 Änderungen seit `main` sind dem jeweiligen Commit zugeordnet. Leere Felder kennzeichnen fehlende Archivpfade oder unveränderte Pfade gegenüber `main`.

- Zwischen AUD-03 und dem I1-Archiv änderten sich genau vier Produktdateien. Hinzu kamen der Anmeldetest und sechs Dokumente. Die vier AUD-03-Tests blieben bytegleich.
- Im Branch sind **alle 48 I1-Pfade vorhanden**. 20 Dateien sind bytegleich, 28 weichen ab. Darunter sind die vier I1-Module, fünf Tests, zwei Trainingsmodule, neun Dateien für Start und PWA sowie acht Dokumentationsdateien. Eine abweichende Prüfsumme allein belegt keinen Funktionsverlust.
- Unverändert sind unter anderem `ExercisePlay.js`, die drei Datenmodule, der Router, der Speicherzugriff und die Statistikansichten. Alle elf Routen sind je einmal registriert. Die vier bearbeiteten I1-Module sind [Anmeldung und Sitzungen](../src/auth/auth.js), [API](../src/lib/api.js), [Anmeldeformular](../src/ui/LoginForm.js) und [Seitenzugriff](../src/app.js). `src/app.js` wurde über die neun ursprünglichen Zugriffsprüfungen hinaus umformatiert und vereinfacht.
- Manifest, fünf Icons und `tests/README.md` wichen bereits auf `main` vom Archiv ab. Die Bildgrößen stimmen. App-Name, Kurzname, Beschreibung und Sprachangabe unterscheiden sich. Die sechs AUD-04-Dokumente im Branch sind Kurzfassungen. Insbesondere fehlen im Vertrag die zwölf ursprünglichen Abnahmekriterien als vollständige Liste. Diese Kriterien bei der Wiederherstellung der Testdokumentation mit übernehmen.

## 2. Testnachweise

Getestet mit Node.js 24.24.0 und Chromium 138.0.7204.0 über einen lokalen HTTP-Server. Die Browserläufe verwendeten isolierte Profile und synthetische Daten. Die mobile Ansicht hatte 402 × 874 CSS-Pixel. Ein physisches Gerät, Safari und ein produktives Backend waren nicht Bestandteil der Prüfung.

| Prüfung | Ergebnis | Aussage |
| --- | --- | --- |
| JavaScript-Syntax einschließlich Service Worker und Tests | PASS | Branch 29/29, I1-Archiv 29/29, AUD-03 28/28 |
| Eigene Tests der drei Stände | PASS | Branch 5/5, I1-Archiv 5/5, AUD-03 4/4 |
| Ungekürzte I1-Tests mit Branch-Quellcode in separater Kopie | PASS 5/5 | Identische Testausgabe zum I1-Archiv. Enthält die vier unveränderten AUD-03-Tests |
| Lernkern | PASS | 25.000 Standardaufgaben und 2.000 Aufgaben mit `range=100` im ausführlichen Test. Statistik, Rundenabschluss, Ereignisse, Tagesziele und reguläre Belohnungen bestanden |
| Eltern- und Kindanmeldung | PASS im lokalen Test | Getrennte Rollen und IDs, falsche PIN abgewiesen, unbekannte Profile nicht erzeugt. Normale Addition im Browser mit 10/10 und Gold abgeschlossen |
| Familienwechsel A → B → A | PASS für die Profilauswahl | Zwei gleichnamige Kinder mit gleicher Symbolfolge blieben anhand ihrer IDs unterscheidbar. Fremde Profilzuordnung abgewiesen. Fünf vorbereitete alte Datenspeicher blieben beim Anmeldewechsel unverändert |
| API mit simulierten Antworten | PASS für die geprüften Abläufe | Elternanmeldung, Profilliste, Anlage, Kindanmeldung und leere aktualisierte Liste. Bei HTTP 503 während der Elternanmeldung entstand keine lokale Ersatzsitzung |
| Unveränderte Testabdeckung und Funktionsumfang | FAIL | Siehe Befunde 1 bis 3 |
| Vollständige Freigabe der Benutzerverwaltung | OFFEN | Die Sichtbarkeit der Lerndaten, die Oberfläche zur Profilanlage und die serverseitige Prüfung bleiben offen |

### Zugriff auf geschützte Seiten

In Chromium bestanden im Branch und im I1-Archiv jeweils **36 von 36** Kombinationen. Geprüft wurden Zieladresse und sichtbare Seitenüberschrift.

| Sitzung | Zwei Elternseiten | Sieben Kinderseiten |
| --- | --- | --- |
| Abgemeldet | Anmeldung | Anmeldung |
| Eltern angemeldet, PIN noch gesperrt | Anmeldung | Anmeldung |
| Elternbereich entsperrt | Zugriff | Anmeldung |
| Kind angemeldet | Anmeldung | Zugriff |

Elternseiten sind `/parent` und `/stats`. Kinderseiten sind `/child`, `/exercises`, `/exercise`, `/train-hard`, `/superrun`, `/kidbook` und `/poster`. Die Seitenprüfung beantwortet, wer eine Seite aufrufen darf. Die Zuordnung der dort angezeigten Daten wurde separat geprüft.

## 3. Was die Freigabe verhindert

### 1 · TrainHard verliert die Belohnung

Im Browser eine zuvor falsch beantwortete Addition `2+3` als einzige Trainingsaufgabe vorbereiten und mit `5` abschließen. Alle drei Stände zeigen 100 Prozent. Beide Archive speichern genau einen Sticker „Training geschafft“. Der Branch speichert keinen und liefert `reward: null` in [TrainHard.js](../src/ui/TrainHard.js#L5), übertragen mit [ed02f234](https://github.com/DrHoschi/lernspiel-grundschule/commit/ed02f2345a7ce4181c8fb138a3a332116c7defe9).

In beiden Archiven scheitert anschließend die Rückkehr zur Kinderübersicht. Dem Sondersticker fehlt das dort erwartete Feld `tier`. [DashboardChild.js](../src/ui/DashboardChild.js#L72-L85) ruft darauf `toUpperCase()` auf. Die frühere Implementierung lässt sich daher nicht unverändert übernehmen.

**Abnahmekriterium** ist genau ein gespeicherter, angezeigter Trainingssticker pro Abschluss. Die Kinderübersicht muss anschließend mit alten, neuen und gemischten Stickern öffnen. Die regulären Belohnungsschwellen bleiben erhalten.

### 2 · Offline-Start und Cache weichen ab

Alle 30 eingetragenen Cache-Ziele existieren. AUD-03 deckt 20 von 20 statisch importierten Startmodulen ab. Seit I1 lädt [auth.js](../src/auth/auth.js#L18-L19) zusätzlich `src/config.js` und `src/lib/api.js`. Beide fehlen in der Installationsliste. Damit sind im I1-Archiv und im Branch jeweils 20 von 22 Startmodulen vorab gespeichert.

Der [Service Worker](../service-worker.js#L5-L9) im Branch hat außerdem die Hintergrundaktualisierung und das Speichern von Bildern und Schriften aus der Referenz verloren. Die Änderung stammt aus [5de59070](https://github.com/DrHoschi/lernspiel-grundschule/commit/5de59070319b360e70a9a396afe2b9c60a4042aa).

Der Browsertest begann in allen drei Ständen mit jeweils frischem Profil und aktiviertem Service Worker.

| Ablauf | Beobachtung |
| --- | --- |
| Einmal online öffnen, aktive Steuerung abwarten, offline neu laden | Nur die Offline-Hinweisseite erscheint |
| Vor dem Offline-Wechsel einmal zusätzlich online neu laden | Anmeldung erscheint offline. Beide I1-Stände haben dann 32 Einträge im Startcache |

Die erste Beobachtung bestand schon vor I1. Der Navigationspfad verwendet den Laufzeitcache und bei einem Fehltreffer die Hinweisseite. Die zwei fehlenden Module sind ein zusätzlicher Befund.

**Abnahmekriterium** ist ein separat geprüfter Abgleich der Cache-Strategie mit AUD-03 einschließlich aller Startmodule. Erstinstallation und späteren Offline-Start getrennt nachtesten. Keine pauschale Übernahme der Archiv-Icons.

### 3 · Der Branch prüft weniger als die Referenz

Die fünf Testdateien umfassen im Branch zusammen 8.054 Byte gegenüber 26.910 Byte im I1-Archiv. Beim Vergleich fehlen unter anderem die Prüfung von `range=100`, Median und Problemrangfolge, der vollständige Datenvergleich zwischen Ereignis und Abschlussfunktion, wiederholte Belohnungsereignisse sowie explizite Rollenprüfungen. [tests/README.md](../tests/README.md) enthält nur einen Platzhalter.

**Abnahmekriterium** ist ein aus dem Repository reproduzierbarer Lauf der vollständigen AUD-03A–D- und I1-Prüfungen. Die ausführlichen Originaltests bestanden bereits gegen den untersuchten Branch-Code. Die beiden neuen Befunde zu Training und Cache brauchen eigene Wiederholungstests.

### 4 · PIN bei der Profilanlage

[Die Elternrouten](../src/app.js#L20-L42) verlangen eine entsperrte Sitzung. [Die Profilanlage](../src/auth/auth.js#L151-L168) akzeptiert im lokalen Modultest auch eine angemeldete Elternsitzung vor der PIN-Freigabe. Dieses Verhalten besteht bereits im I1-Archiv. Der derzeitige Elternbereich bietet noch keine Schaltfläche für die Anlage.

**Vor der Freigabe** sollte der PIN-Schutz für diese Verwaltungsaktion ausdrücklich festgelegt und in beiden Zuständen getestet werden. Empfohlen ist dieselbe Freigabe wie für den Elternbereich.

## 4. Getrennt weiterzuverfolgen

- **I2 und Freigabe für echte Familien.** Testkonto A anlegen, ein Kind über die vorhandene Modulfunktion vorbereiten und eine Additionsrunde spielen. Dann abmelden und Testkonto B ohne Kinder im selben Browserprofil öffnen. B hat null eigene Profile. Trotzdem erscheinen Kind und Runde von A in [Übersicht und beiden CSV-Dateien](../src/ui/DashboardParent.js#L16-L75) sowie in den [Details](../src/ui/StatsDetail.js#L59-L66). [Der Speicher](../src/data/exercises.js#L52-L55) verwendet Namen und [die Statistik](../src/data/exercises.js#L103-L108) summiert alle lokalen Einträge. Nach I2 müssen alle vier Ausgaben für B leer bleiben. Gleichnamige Kinder gesondert testen.
- **Bestehende Bedienprobleme.** Nach Neuladen der Elternseite fehlt „Abmelden“ in der Navigation. Im Speedrun erscheinen nach einer richtigen Antwort und 60 simulierten Sekunden Gesamtzahl und Rekord als `undefined`. [SuperRun.js](../src/ui/SuperRun.js#L3) und [app.js](../src/app.js#L69-L74) verwenden unterschiedliche Ergebnisfelder. Der Speedrun-Befund trat in allen drei Ständen auf.
- **Weitere Abnahme.** Die echte Kinderverwaltung, die serverseitige Zuordnung, eine vollständige Offline-Geräteprüfung und die gesonderte Vorbereitung der Altdatenübernahme stehen aus. Während dieser Prüfung wurden keine Nutzerbestände migriert.

## 5. Wiederholung und Entscheidung

Im unveränderten Checkout von `a1f4c915` lassen sich die Branch-Tests und der Kreuzvergleich mit dem entpackten I1-Archiv ausführen. Für den zweiten Lauf zeigt `I1_DIR` auf dessen Stammordner.

```bash
set -eu
find src tests -type f \( -name '*.js' -o -name '*.mjs' \) -print0 | xargs -0 -n 1 node --check
node --check service-worker.js
for test in tests/*.mjs; do node "$test"; done

work=$(mktemp -d)
cp -R src "$work/src"
cp -R "$I1_DIR/tests" "$work/tests"
(cd "$work" && for test in tests/*.mjs; do node "$test"; done)
```

**Nächster Schritt** ist eine gezielte Korrektur der Befunde aus Abschnitt 3 im Arbeitsbranch mit anschließender Wiederholungsprüfung. Der vorliegende Dokumentationsstand ändert weder Produktcode noch Tests. Er erteilt keine Freigabe für I2, Migration, Freeze oder Merge.
