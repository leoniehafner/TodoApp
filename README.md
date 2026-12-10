# TodoApp

Eine einfache Aufgabenverwaltung als Uebungsprojekt fuer Git.

## Szenario 1: Ein neues Projekt erstellen

### Was ist der Unterschied zwischen Working Directory, Staging Area und Repository?

- **Working Directory (Arbeitsverzeichnis):** Der Ordner mit den Dateien, die man gerade
  sieht und bearbeitet. Änderungen hier sind Git zwar bekannt, aber noch nicht gesichert.
- **Staging Area (Index):** Ein Zwischenbereich. Hier merkt man mit `git add` vor,
  welche Änderungen in den nächsten Commit sollen.
- **Repository (`.git`-Ordner):** Hier speichert Git alle Commits, also die gesamte
  Versionsgeschichte. Mit `git commit` kommen die vorgemerkten Änderungen aus der
  Staging Area dauerhaft ins Repository.

Ablauf: Working Directory → `git add` → Staging Area → `git commit` → Repository

### Warum müssen Dateien vor einem Commit mit `git add` vorgemerkt werden?

So kann man genau steuern, was in einen Commit kommt. Nicht jede Änderung im
Arbeitsverzeichnis gehört automatisch dazu. Man kann z. B. nur bestimmte Dateien oder
Teile davon committen und unfertige oder unpassende Änderungen (Testdateien, temporäre
Dateien) weglassen. Dadurch entstehen kleine, thematisch zusammenhängende Commits.
Außerdem kann man vor dem Commit noch prüfen, was genau gespeichert wird
(`git status`, `git diff --staged`).

### Welche Informationen werden in einem Commit gespeichert?

- ein **Snapshot** des Projektstands (alle vorgemerkten Dateien zu diesem Zeitpunkt)
- **Autor:in** (Name und E-Mail) und **Committer**
- **Zeitstempel** (Datum und Uhrzeit)
- die **Commit-Nachricht**
- ein Verweis auf den/die **Eltern-Commit(s)**, wodurch die Versionsgeschichte entsteht
- eine eindeutige **Commit-ID (SHA-Hash)**, die aus diesen Inhalten berechnet wird

## Szenario 2: Änderungen nachvollziehen

### Was zeigt `git diff` an?

`git diff` zeigt die Unterschiede zwischen dem **Working Directory** und der
**Staging Area**. Man sieht also alle Änderungen, die man an Dateien gemacht, aber noch
nicht mit `git add` vorgemerkt hat. Hinzugefügte Zeilen sind mit `+` markiert,
gelöschte mit `-`. Die Zeile `@@ -1,3 +1,5 @@` gibt an, welcher Zeilenbereich betroffen
ist: vorher 3 Zeilen ab Zeile 1, nachher 5 Zeilen ab Zeile 1.

### Worin unterscheiden sich `git diff` und `git diff --staged`?

- **`git diff`** vergleicht das Working Directory mit der Staging Area. Es zeigt also
  Änderungen, die **noch nicht vorgemerkt** sind.
- **`git diff --staged`** (gleichbedeutend mit `--cached`) vergleicht die Staging Area
  mit dem letzten Commit. Es zeigt Änderungen, die **vorgemerkt, aber noch nicht
  committet** sind, also genau das, was der nächste Commit enthalten würde.

In der Übung hat `git diff` vor `git add todo.txt` die zwei neuen Aufgaben angezeigt,
danach nichts mehr. Ab diesem Zeitpunkt hat sie nur noch `git diff --staged` gezeigt.

### Warum sind aussagekräftige Commit-Nachrichten wichtig?

- Man kann die **Historie nachvollziehen**: Mit `git log` sieht man schnell, was wann
  und warum geändert wurde, ohne jeden Commit im Detail ansehen zu müssen.
- Sie helfen bei der **Zusammenarbeit**, weil Teammitglieder Änderungen verstehen,
  ohne nachfragen zu müssen.
- Man **findet Fehler leichter**: Wenn ein Problem auftaucht, sieht man, welcher Commit
  dafür verantwortlich sein könnte, und kann ihn gezielt rückgängig machen
  (z. B. mit `git revert`).
- Es ist **Dokumentation**: Die Nachrichten erklären das „Warum“ hinter einer Änderung,
  das man aus dem Code allein oft nicht erkennt.

Beispiel: `"Zwei neue Aufgaben zu todo.txt hinzugefügt"` statt `"update"` oder `"fix"`.

## Szenario 3: Einen Fehler rückgängig machen

### Was ist der Unterschied zwischen `git restore` und `git restore --staged`?

- **`git restore <datei>`** setzt die Datei im **Working Directory** auf den Stand der
  Staging Area zurück. Wenn nichts vorgemerkt ist, entspricht das dem Stand des letzten
  Commits. Die nicht vorgemerkten Änderungen an der Datei werden **verworfen**.
  In der Übung wurden so die gelöschten Zeilen in `todo.txt` wiederhergestellt.
- **`git restore --staged <datei>`** nimmt die Datei nur **aus der Staging Area**
  heraus (unstage). Die Staging Area wird wieder auf den Stand des letzten Commits
  gesetzt. Die Änderungen im Working Directory **bleiben erhalten**. Sie sind danach
  nur nicht mehr für den nächsten Commit vorgemerkt.
  Das ist also das Gegenstück zu `git add`.

Kurz gesagt: `git restore` wirkt auf das Working Directory, `git restore --staged`
wirkt auf die Staging Area.

### Welche Änderungen gehen beim Wiederherstellen einer Datei verloren?

Bei `git restore <datei>` gehen **alle Änderungen im Working Directory verloren, die
noch nicht vorgemerkt (gestaged) oder committet wurden**. Sie werden ohne Nachfrage
überschrieben und lassen sich mit Git nicht wiederherstellen, weil Git sie nie
gespeichert hat.

Nicht betroffen sind:
- Änderungen, die bereits in der **Staging Area** liegen (die Datei wird auf genau diesen
  Stand zurückgesetzt),
- alle **committeten** Stände, die im Repository bleiben,
- andere Dateien, die nicht angegeben wurden.

Bei `git restore --staged` geht **nichts** verloren, weil nur die Vormerkung aufgehoben
wird.

## Szenario 4: Ein neues Feature entwickeln (Branching)

### Warum verwendet man Branches?

Ein Branch ist ein eigener Entwicklungszweig, technisch gesehen ein beweglicher Zeiger
auf einen Commit. Mit Branches kann man **parallel und voneinander getrennt** an
verschiedenen Dingen arbeiten (neue Features, Bugfixes, Experimente), ohne den
Hauptstand (`main`) zu verändern. Erst wenn die Arbeit fertig und getestet ist, wird
sie zusammengeführt (Merge). In der Übung wurden die Prioritäten im Branch
`feature-priorities` entwickelt, während `main` unverändert blieb.

### Was passiert mit den Dateien beim Wechsel zwischen Branches?

Bei `git switch <branch>` passt Git das **Working Directory** an den Stand des letzten
Commits auf dem Ziel-Branch an:
- Dateien werden auf den Stand des anderen Branches geändert,
- Dateien, die es nur im anderen Branch gibt, werden angelegt,
- Dateien, die es dort nicht gibt, werden entfernt.

In der Übung enthielt `todo.txt` auf `feature-priorities` die Prioritäten. Nach
`git switch main` waren sie im Arbeitsverzeichnis wieder weg. Sie sind aber nicht
gelöscht, sondern weiter im Feature-Branch gespeichert.

Noch nicht committete Änderungen werden mitgenommen, solange sie nicht mit dem
Ziel-Branch kollidieren. Sonst verweigert Git den Wechsel. Dann muss man vorher
committen oder die Änderungen mit `git stash` zwischenspeichern.

### Welche Vorteile bietet die Entwicklung neuer Funktionen in eigenen Branches?

- **Stabiler Hauptbranch:** `main` bleibt lauffähig, auch wenn das Feature noch
  unfertig oder fehlerhaft ist.
- **Isolation:** Änderungen verschiedener Features beeinflussen sich nicht gegenseitig.
- **Paralleles Arbeiten im Team:** Mehrere Personen können gleichzeitig an
  unterschiedlichen Features arbeiten.
- **Einfaches Verwerfen:** Wenn sich eine Idee nicht bewährt, löscht man einfach den
  Branch, ohne dass `main` betroffen ist.
- **Übersichtliche Historie und Review:** Die Commits eines Features sind
  zusammengefasst und lassen sich vor dem Merge gezielt prüfen (z. B. per Pull Request).