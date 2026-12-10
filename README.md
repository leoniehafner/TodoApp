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
